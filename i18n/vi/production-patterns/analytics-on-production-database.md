---
source_sha256: 615d9855c5bb72946306723a83fcf4ba389afcd83f8ec37957e74921e0b0ffbd
---

# Analytics trên production database

**Quy tắc: một lệnh đọc có thể đánh sập luồng ghi.** Một báo cáo chỉ `SELECT`, không giữ lock nào và
trả về đúng con số vẫn có thể đẩy checkout vượt quá timeout, vì nó tranh giành cùng bộ nhớ, đĩa,
connection và vacuum horizon với mọi transaction.

Thuộc nhóm data-architecture: **analytics trên production database** (trang này) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) ·
[ngữ nghĩa analytics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Một lệnh đọc bỏ đói luồng ghi như thế nào](#how-a-read-starves-the-write-path)
- [Replica chỉ dời vấn đề đi chỗ khác, không xóa bỏ nó](#a-replica-moves-the-problem-it-does-not-remove-it)
- [Những rào chắn nên nằm ngay trong diff](#guardrails-that-belong-in-the-diff)
- [Khi nào nên đưa báo cáo ra khỏi schema giao dịch](#when-to-move-reports-off-the-transactional-schema)
- [Checklist review](#review-checklist)

## Anti-pattern

```
            ┌──────────── app role, app pool ────────────┐
checkout ──►│                                            │
transfer ──►│            PRIMARY (OLTP)                  │
dashboard ─►│  SELECT date_trunc('day', created_at), ... │
 (refresh   │  FROM transactions t JOIN refunds r ...    │
  every 60s)│  WHERE created_at > now() - interval '90d' │
            │  GROUP BY 1 ORDER BY 1                     │
            └────────────────────────────────────────────┘
```

Dashboard kết nối tới primary bằng thông tin đăng nhập của ứng dụng, qua chính pool của ứng dụng.
Không có gì giới hạn query của nó được chạy bao lâu, được chiếm bao nhiêu bộ nhớ, hay bao nhiêu bản
sao của nó có thể chạy cùng lúc khi năm người mở trang lúc 11:00.

## Vì sao môi trường dev che giấu lỗi này

- **Mọi thứ đều vừa trong bộ nhớ.** Một database dev hoặc staging với vài trăm nghìn row trả về phép
  tổng hợp 90 ngày từ cache trong vài mili giây. Query plan thực sự quan trọng, cái plan sắp xếp và
  hash hàng chục triệu row rồi tràn xuống đĩa, chỉ xuất hiện ở khối lượng dữ liệu production.
- **Không chạy đồng thời với luồng ghi.** Load test nhắm vào checkout; chẳng ai load test dashboard
  tài chính cùng lúc đó, vào giờ cao điểm, với ba tab tự động refresh.
- **Query đúng.** Review kiểm tra logic của SQL, và logic thì ổn. Lỗi nằm ở chỗ query chạy *ở đâu* và
  *với giới hạn nào*, điều mà không unit test nào assert.
- **Sự cố không có thủ phạm trong deploy log.** Không có gì được ship. Báo cáo chậm dần theo từng tuần
  khi bảng phình ra, cho tới một giờ cao điểm thì nó vượt ngưỡng.

## Một lệnh đọc bỏ đói luồng ghi như thế nào

Mỗi mục dưới đây là một failure mode riêng; trong một sự cố thật chúng chồng lên nhau.

**1. Working set bị đẩy khỏi bộ nhớ.** Latency của OLTP phụ thuộc vào việc các page nóng (tài khoản
hiện hành, order gần đây, các tầng trên của index) nằm lại trong bộ nhớ. Một báo cáo duyệt qua hàng
tháng lịch sử sẽ kéo các page nguội đi qua cache. PostgreSQL bảo vệ `shared_buffers` khỏi một lần quét
tuần tự lớn thông thường bằng một ring buffer nhỏ, nhưng index scan và bitmap scan trên dữ liệu lịch
sử, cùng page cache của OS bên dưới, thì không được bảo vệ. Triệu chứng là các query OLTP có plan không
hề đổi bỗng dưng phải đọc vật lý từ đĩa.

**2. Tràn bộ nhớ tranh chấp với WAL.** Sort và hash join được cấp `work_mem` *cho mỗi node trong plan,
cho mỗi worker*, nên một query có bốn hash node và các parallel worker có thể chiếm gấp nhiều lần con số
đó. Khi không đủ, kết quả trung gian bị tràn ra file tạm. I/O của file tạm dùng chung đĩa với việc ghi
WAL, và mỗi commit đều phải chờ một lần flush WAL, nên phần tràn của một báo cáo hiện ra thành
**latency của commit** ở những transaction chẳng liên quan.

**3. Thời gian giữ connection.** Một báo cáo chạy 40 giây thì giữ connection của nó 40 giây. Nếu nó
dùng chung pool với ứng dụng, chỉ vài lần refresh đồng thời là đủ vét sạch pool và các request checkout
phải xếp hàng chờ connection, chứ không phải chờ database. Việc định cỡ và cô lập pool được trình bày
trong [connection pool](connection-pools-and-latency.md).

**4. Vacuum bị kìm lại.** Một query chạy lâu giữ snapshot của nó mở, và vacuum không thể dọn những
version của row mà snapshot đó có thể vẫn nhìn thấy. Trên một bảng thay đổi liên tục (số dư, job queue,
session), một báo cáo 30 phút nghĩa là 30 phút dead tuple mà index scan phải bước qua. Cái giá đến sau
khi báo cáo kết thúc, dưới dạng bloat. Xem [storage engine](storage-engines.md).

**5. Retry khuếch đại.** Một khi p99 của luồng ghi vượt timeout phía client, client sẽ retry, tải gửi
tới tăng lên gấp bội, và database vẫn bão hòa ngay cả khi bản thân báo cáo đã chạy xong. Xem
[timeout & retry](timeouts-and-retries.md).

## Replica chỉ dời vấn đề đi chỗ khác, không xóa bỏ nó

Đẩy báo cáo sang một streaming replica giúp cô lập CPU, bộ nhớ và đĩa khỏi primary. Đó thường là bước
đi đầu tiên đúng đắn, và
[replication & sharding](replication-and-sharding.md) định tuyến analytics sang đó cũng vì lý do này.
Nó kéo theo một đánh đổi riêng, cần được chọn một cách có chủ đích.

Replica liên tục replay WAL từ primary. Khi primary vacuum đi những version của row mà một báo cáo dài
trên replica vẫn đang đọc, việc replay và query xung đột nhau. PostgreSQL giải quyết theo một trong ba
cách, và bạn chỉ có thể có tối đa hai trong ba kết quả mong muốn:

| Thiết lập                                                    | Báo cáo dài sống sót | Replica luôn mới | Primary luôn gọn |
|--------------------------------------------------------------|:--------------------:|:-------------------:|:------------------:|
| Mặc định (`max_standby_streaming_delay` ~30s)                | không: bị hủy với lỗi *conflict with recovery* | có | có |
| `max_standby_streaming_delay` lớn hoặc `-1`                  | có                   | **không**: replay tạm dừng, độ trễ tăng dần | có |
| `hot_standby_feedback = on`                                  | phần lớn (xung đột lock vẫn có thể hủy query) | có                  | **không**: snapshot trên replica kìm vacuum của primary |

Dòng thứ ba là cái bẫy: trông thì miễn phí, nhưng nó đẩy ngược failure mode 4 về primary. Một báo cáo
trên replica "đã được cô lập" giờ lại làm phình các bảng nóng nhất của primary.

Thêm hai cái giá nữa rất dễ bỏ sót:

- **Dùng chung làm đích failover.** Nếu replica dùng cho báo cáo cũng là ứng viên được promote, thì khi
  failover bạn promote một node có cache ấm với dữ liệu lịch sử chứ không phải với working set của
  OLTP, và có khi lại là replica tụt hậu nhiều nhất bạn có. Hãy để replica báo cáo nằm ngoài tập được
  promote, hoặc chấp nhận rằng RPO và thời gian làm ấm sẽ tệ hơn.
- **Cùng schema, cùng sự ràng buộc.** Replica chính là schema giao dịch, giống đến từng byte. Báo cáo
  join trên nó sẽ gãy sau mỗi lần migration và cứ liên tục đòi các index theo dáng OLTP mà luồng ghi
  sau đó phải trả giá để duy trì.

## Những rào chắn nên nằm ngay trong diff

Cô lập bắt đầu bằng một danh tính riêng cho truy cập phân tích, để các giới hạn có chỗ gắn vào:

```sql
CREATE ROLE reporting LOGIN CONNECTION LIMIT 8;
ALTER ROLE reporting SET default_transaction_read_only = on;
ALTER ROLE reporting SET statement_timeout = '60s';
ALTER ROLE reporting SET idle_in_transaction_session_timeout = '30s';
ALTER ROLE reporting SET work_mem = '64MB';            -- bounded, not the app default
ALTER ROLE reporting SET application_name = 'bi-dashboards';  -- fallback; tools may override
```

- **Giới hạn ở cấp role tốt hơn kỷ luật ở từng query.** Một công cụ BI, một notebook và client của một
  analyst sẽ không phải lúc nào cũng nhớ `SET statement_timeout`; thiết lập của role áp dụng cho tất cả.
- **`CONNECTION LIMIT` là một bulkhead.** Nó giới hạn phần `max_connections` mà analytics được chiếm,
  bất kể pool hay công cụ nào kết nối.
- **`application_name` làm lộ diện thủ phạm** trong `pg_stat_activity` và `pg_stat_statements` khi có
  sự cố, thay vì chỉ thấy "app role đang chậm".
- **Dashboard nên cache hoặc materialize**, chứ không tính lại phép tổng hợp 90 ngày mỗi lần refresh
  trang. Một chu kỳ refresh ngắn hơn thời gian chạy của query chắc chắn sẽ sinh ra các bản sao chồng
  lên nhau.
- **Trên replica, hãy cảnh báo theo độ trễ và theo số lần query bị hủy do xung đột**
  (`pg_stat_database_conflicts`), để đánh đổi nào bạn đã chọn ở trên cũng được quan sát, chứ không chỉ
  được giả định.

## Khi nào nên đưa báo cáo ra khỏi schema giao dịch

Rào chắn và replica bảo vệ luồng ghi. Chúng không giúp gì khi vấn đề nằm ở *hình dạng* của dữ liệu. Hãy
chuyển các lệnh đọc phân tích sang một kho có mô hình riêng (một schema báo cáo được ứng dụng hoặc CDC
cấp dữ liệu, hoặc một warehouse) khi bằng chứng cho thấy cần như vậy:

| Bằng chứng chỉ ra điều gì         | Tín hiệu điển hình                                                                               |
|-----------------------------------|--------------------------------------------------------------------------------------------------|
| **Mô hình sai**                   | Câu hỏi cần lịch sử, hoặc dữ liệu từ nhiều service, mà không schema giao dịch đơn lẻ nào chứa      |
| **Sự ràng buộc sai**              | Các migration feature bình thường làm gãy dashboard; bảng OLTP mang những index chỉ báo cáo dùng  |
| **Đường cong tăng trưởng sai**    | Thời gian chạy báo cáo bám theo kích thước bảng kể cả sau khi đã đánh index, nên mỗi tháng lại gần timeout hơn |
| **Cô lập không giữ được**         | p99 hoặc tỷ lệ lỗi của luồng ghi vẫn dao động theo lịch chạy báo cáo dù đã có giới hạn role và replica |

Nếu các con số còn phải được bộ phận tài chính hay kiểm toán ký duyệt, đó là một yêu cầu riêng: kho mới
cần khớp sổ với nguồn, điều mà một query trên replica không thể cung cấp.

Đừng chuyển sớm hơn bằng chứng cho phép. Một hệ thống nội bộ nhỏ tổng hợp dữ liệu tuần trước theo giờ,
một domain duy nhất, không có yêu cầu kiểm toán, thì một role báo cáo cộng một replica là đủ; một
warehouse cùng pipeline của nó sẽ chỉ thêm bề mặt hỏng hóc mà chẳng có nỗi đau nào để biện minh.

Khi bạn thực sự chuyển một báo cáo sang nguồn mới, hãy chạy song song cũ và mới rồi so sánh trước khi
chuyển hẳn: tổng theo từng ngày nghiệp vụ, số row theo từng partition, và một watermark độ tươi. "Query
mới nhanh hơn" không phải bằng chứng rằng nó đúng. Những gì có thể hỏng trên con đường mới đó là chủ đề
của [tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md).

## Checklist review

- [ ] Query phân tích hoặc dashboard không chạy trên primary bằng thông tin đăng nhập của ứng dụng
- [ ] Analytics kết nối bằng role riêng với `statement_timeout`, giới hạn connection, `work_mem` có
      chặn trên và mặc định chỉ đọc
- [ ] Analytics không dùng chung connection pool với ứng dụng
- [ ] Dashboard cache hoặc materialize kết quả; chu kỳ refresh dài hơn thời gian chạy query
- [ ] Chiến lược xử lý xung đột của replica báo cáo được chọn tường minh; `hot_standby_feedback`
      không được bật khi chưa tính tới bloat trên primary
- [ ] Độ trễ replica và số lần bị hủy do recovery conflict được giám sát và có cảnh báo
- [ ] Replica báo cáo không phải ứng viên được promote khi failover (hoặc đã chấp nhận ảnh hưởng tới RPO)
- [ ] Transaction đọc chạy lâu trên bảng thay đổi liên tục được giới hạn (vacuum horizon)
- [ ] Việc chuyển một báo cáo sang kho mới bị chặn bởi bước so sánh song song về tổng, tính đầy đủ và độ tươi

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, phần P1
([collection](https://www.patreon.com/collection/2451327)). Lấy từ bài viết: cách đặt vấn đề theo kiểu
sự cố về một dashboard chỉ đọc làm giảm latency thanh toán, đánh đổi khi replica xung đột, việc nâng dần
mức cô lập theo bằng chứng, các rào chắn timeout theo role / user báo cáo riêng / giới hạn connection,
phản ví dụ "không phải hệ thống nào cũng cần warehouse", và việc xác minh tổng, tính đầy đủ và độ tươi
trước khi chuyển đổi. Của repository này: phần phân tích về ring buffer, vacuum horizon, tranh chấp WAL
và đích failover, đoạn SQL cho role, bảng bằng chứng, và checklist.*
