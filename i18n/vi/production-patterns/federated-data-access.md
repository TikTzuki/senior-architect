---
source_sha256: 0a73cbdf2966e86a285c9f565d34e9fff18ada6fe5d4bee2f6808e8132edc074
---

# Truy cập dữ liệu liên kết

**Quy tắc: một lớp query hợp nhất chỉ hợp nhất cú pháp, không hợp nhất capacity.** Mỗi query liên kết
chạy live vẫn đổ xuống connection, rate limit, latency và sự cố của từng nguồn. Và một nguồn không trả
lời thì tuyệt đối không được hiểu thành một nguồn đã trả lời "không".

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) ·
[ngữ nghĩa analytics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) · **truy cập dữ liệu liên kết** (trang này) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Federation live hỏng như thế nào](#how-live-federation-fails)
- [Chọn nơi đặt dữ liệu cho từng nguồn](#choose-placement-per-source)
- [Làm cho sự vắng mặt trở nên tường minh](#make-absence-explicit)
- [Checklist review](#review-checklist)

## Anti-pattern

```sql
-- one federated query per screen load, joining four live systems
SELECT c.customer_id, k.kyc_status, p.segment, t.spend_90d,
       COALESCE(s.is_listed, false) AS sanctioned          -- the bug is here
FROM   core.customers c
JOIN   core.kyc k            ON k.customer_id = c.customer_id   -- OLTP primary
JOIN   crm.profiles p        ON p.customer_id = c.customer_id   -- SaaS API connector
JOIN   lake.payments_90d t   ON t.customer_id = c.customer_id   -- lakehouse scan
LEFT JOIN screening.api s    ON s.customer_id = c.customer_id   -- partner API, 50 req/s
WHERE  c.customer_id IN (:candidates);
```

Nhìn qua thì tưởng là một database. Thật ra đó là bốn hệ thống với bốn giới hạn capacity, bốn kiểu
hỏng, và một `COALESCE` biến "dịch vụ sàng lọc bị timeout" thành "khách hàng này sạch".

## Vì sao môi trường dev che giấu lỗi này

- **Một người dùng, vài row.** Với tần suất một lần tải màn hình mỗi phút, chẳng ai thấy được fan-out.
- **Các nguồn chạy local hoặc được mock**, không có giới hạn connection, rate limit hay quota.
- **Nguồn nào cũng đang chạy.** Không có gì đi qua nhánh mà một trong bốn câu trả lời bị thiếu.
- **Lớp query giấu mất plan.** Một filter được chạy ngay tại nguồn hay chạy sau khi đã kéo cả bảng qua
  mạng — điều đó không ai thấy, trừ khi có người đọc plan của query liên kết.

## Federation live hỏng như thế nào

**1. Fan-out nhân tải lên mọi nguồn.** Tải trên một nguồn xấp xỉ bằng
*số người dùng đồng thời × số thực thể trên mỗi view × tần suất refresh*. Hai trăm analyst, mỗi người
refresh một view gồm 25 ứng viên mỗi giây một lần, là 5.000 lượt tra cứu mỗi giây, trong khi đối tác
chỉ cho 50 và core database chỉ cấp cho analytics 30 connection. Lớp query không sinh ra capacity; nó
chỉ khiến việc tiêu capacity của người khác trở nên dễ dàng.

**2. Pushdown không được bảo đảm.** Một engine liên kết chỉ đẩy filter và phép tổng hợp xuống nguồn khi
connector của nguồn đó hỗ trợ. Ở chỗ không đẩy được, nó kéo nguyên bảng, hoặc nguyên các trang API, qua
mạng rồi lọc tại chỗ. Một query rẻ với nguồn này có thể là một lần trích xuất toàn bộ với nguồn kia.
Hãy đọc plan liên kết cho từng nguồn, đừng chỉ nhìn kết quả.

**3. Latency luôn là latency của nguồn chậm nhất.** Query chỉ trả về khi nguồn cuối cùng trả lời, nên
latency của nó là mức tệ nhất trong các nguồn, và p99 của nó tệ hơn p99 của bất kỳ nguồn đơn lẻ nào.
Xem [mạng & độ trễ](network-and-latency.md).

**4. Câu trả lời bị thiếu trở thành giá trị mặc định.** Một engine SQL phân tán như Trino thường làm
hỏng cả query khi một connector báo lỗi; đó là trường hợp an toàn. Sự vắng mặt âm thầm đến từ các lớp
bao quanh nó: một connector hoặc wrapper bọc HTTP API ánh xạ timeout hay 404 thành kết quả rỗng, một
thiết lập cho phép kết quả từng phần, một view được cache lặng lẽ không trả ra gì, hoặc một ứng dụng
tự fan-out lời gọi rồi gộp bất cứ thứ gì về kịp. Khi đó `LEFT JOIN` cho ra những `NULL` trông y hệt
"không có bản ghi nào", và một `COALESCE(flag, false)` hay một quy ước "thiếu thì coi là không" biến sự
cố thành một quyết định: không bị cấm vận, không có nợ tồn đọng, KYC ổn. Hãy test xem mỗi đường đi
tới nguồn trả về gì khi nguồn đó sập. Đây là dạng dữ liệu của fail open; xem
[thiết kế cho sự cố](designing-for-failure.md).

**5. Retry dội vào một nguồn đang hồi phục.** Mọi query liên kết đã thất bại đều bị người dùng và
scheduler retry cùng lúc, ngay khoảnh khắc nguồn sống lại. Không có breaker và một tốc độ bắt kịp có
giới hạn, quá trình hồi phục trở thành sự cố kế tiếp; xem
[circuit breaker & bulkhead](circuit-breakers-and-bulkheads.md).

**6. Tự động hóa dựa trên metadata có phạm vi ảnh hưởng rộng.** Những catalog hành động theo metadata
(cấp hoặc thu hồi quyền truy cập theo phân loại, định tuyến pipeline, đánh dấu dữ liệu đã được chứng
nhận) biến một tag lỗi thời hay một cạnh lineage sai thành tác động trên toàn tổ chức. Metadata điều
khiển tự động hóa là dữ liệu production: thay đổi trên nó cần review, rollout theo từng giai đoạn và
audit trail giống như code.

## Chọn nơi đặt dữ liệu cho từng nguồn

"Ảo hóa tất cả" và "sao chép tất cả" đều sai nếu dùng làm chính sách. Hãy quyết định cho từng nguồn,
dựa trên bốn dữ kiện về nó:

- **Capacity của nó:** connection, tốc độ request, quota, và những gì khác đang phụ thuộc vào nó
- **Độ tươi mà bên tiêu thụ thực sự cần**, nói bằng phút, không phải "real time"
- **Khối lượng và tốc độ thay đổi** của phần dữ liệu mà view đọc
- **Ngữ nghĩa khi hỏng mà quyết định đòi hỏi** lúc nguồn này không sẵn sàng

Từ đó, những lựa chọn điển hình là:

| Tình huống của nguồn                                              | Nơi đặt dữ liệu                                         |
|-------------------------------------------------------------------|---------------------------------------------------------|
| Lịch sử lớn, join nặng, chấp nhận trễ vài phút                    | Materialize vào một bảng phục vụ, refresh tăng dần |
| Nhỏ, ít thay đổi, nằm sau một giới hạn API chặt                   | Replicate theo lịch hoặc qua CDC; không bao giờ gọi theo từng view |
| Tra cứu theo điểm cần dữ liệu tươi, từ một nguồn còn dư capacity  | Gọi live với timeout ngắn và một cache last-known-good có TTL |
| Một phép kiểm tra mà nếu thiếu thì phải chặn quyết định           | Cache kết quả theo một chính sách hiệu lực tường minh; thiếu hoặc hết hạn nghĩa là "unknown" |

## Làm cho sự vắng mặt trở nên tường minh

Cách sửa cho failure mode 4 nằm ở mô hình dữ liệu, không nằm ở query:

- **Ba trạng thái, không phải hai.** Một phép kiểm tra trả về `yes`, `no` hoặc `unknown`. `unknown`
  không bao giờ bị coalesce thành `no`, và kiểu dữ liệu nên khiến việc đó không thể vô tình xảy ra.
- **Mọi response đều cho biết nó được ghép lại thế nào.** Với từng nguồn: nó trả lời live, từ cache hay
  hoàn toàn không trả lời, và thời điểm as-of của dữ liệu đã dùng.

```json
{ "decision": "REVIEW_REQUIRED",
  "sources": {
    "kyc":       { "status": "live",    "as_of": "2026-12-27T09:14:02Z" },
    "screening": { "status": "missing", "reason": "timeout" },
    "spend_90d": { "status": "materialized", "as_of": "2026-12-27T09:05:00Z" } } }
```

- **Quyết định ánh xạ các input bị thiếu một cách tường minh.** Thiếu một nguồn bổ trợ có thể hạ xuống
  thành cảnh báo. Thiếu một nguồn mang tính chốt chặn thì đưa trường hợp đó sang review thủ công hoặc
  chặn lại. Hãy ghi rõ phép ánh xạ đó cho từng nguồn; đừng để giá trị mặc định của query engine quyết
  định.

## Checklist review

- [ ] Mỗi nguồn liên kết có một ngân sách capacity được nêu rõ, và fan-out lúc cao điểm nằm gọn trong đó
- [ ] Plan liên kết đã được kiểm tra pushdown cho từng nguồn; không có lần trích xuất toàn bộ âm thầm nào
- [ ] Nguồn bị rate limit chặt hoặc nguồn OLTP được replicate hay materialize, không bị query theo từng view
- [ ] Lời gọi live có timeout ngắn, một breaker, và tốc độ bắt kịp có giới hạn sau khi hồi phục
- [ ] Không có `COALESCE`/giá trị mặc định nào biến một nguồn bị thiếu thành câu trả lời phủ định
- [ ] Các phép kiểm tra có ba trạng thái (`yes`/`no`/`unknown`), và `unknown` được xử lý tường minh
- [ ] Response mang trạng thái và thời điểm as-of của từng nguồn
- [ ] Nguồn chốt chặn fail closed (review hoặc chặn); nguồn bổ trợ suy giảm một cách nhìn thấy được
- [ ] Metadata điều khiển quyền truy cập hoặc định tuyến được review và audit như code

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, phần P9
([collection](https://www.patreon.com/collection/2451327)). Từ bài viết đó: ý "hợp nhất về logic không
có nghĩa là hợp nhất về vật lý", ví dụ view rủi ro liên kết với giới hạn connection và rate limit của
từng nguồn, phép tính fan-out, kết quả từng phần khiến một phép kiểm tra cấm vận mặc định thành an
toàn, việc chọn nơi đặt dữ liệu cho từng nguồn, phong bì nguồn gốc dữ liệu cùng các trạng thái quyết
định, breaker và tốc độ bắt kịp có giới hạn trong lúc sự cố, và tự động hóa metadata như dữ liệu
production. Của repository này: cơ chế `LEFT JOIN`/`COALESCE`, pushdown như một thuộc tính của từng
connector, latency của nguồn chậm nhất, phép kiểm tra ba trạng thái, và checklist.*
