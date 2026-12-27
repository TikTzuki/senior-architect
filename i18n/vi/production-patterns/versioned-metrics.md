---
source_sha256: 2f2fd97fba4039ef2823ebca67d027d5e59a5eabce680045b3a802446eb0f698
---

# Metric có version

**Quy tắc: định nghĩa metric dùng chung là một interface có version. Sửa thẳng lên nó là viết lại mọi
báo cáo cũ từng dùng nó.** Mỗi metric cần đúng một chủ sở hữu, grain và mốc thời gian được nêu rõ, và
các bản phát hành ghi lại đã đổi gì và vì sao con số dịch chuyển.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) · [ngữ nghĩa analytics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
**metric có version** (trang này) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Các failure mode](#failure-modes)
- [Phát hành một version mới](#releasing-a-new-version)
- [Checklist review](#review-checklist)

## Anti-pattern

```sql
-- ticket: "revenue includes internal test merchants"
CREATE OR REPLACE VIEW metrics.revenue AS
SELECT date_trunc('day', created_at) AS day, SUM(amount) AS revenue
FROM   payments
WHERE  status = 'SETTLED'
  AND  merchant_type <> 'TEST'          -- the fix
GROUP  BY 1;
```

Con số hôm nay giờ đã đúng, và ticket được đóng. Nhưng mọi biểu đồ, slide trình ban lãnh đạo và phân
tích chiến dịch dựa trên `metrics.revenue` trong ba năm qua cũng đã thay đổi theo. Không ai tái tạo lại
được con số đã báo cáo quý trước, và cũng chẳng ai được báo.

## Vì sao môi trường dev che giấu lỗi này

- **Đổi một metric chỉ là một diff SQL một dòng.** Người review nhìn nó như sửa bug, không phải như
  thay đổi một interface có consumer.
- **Test so với kỳ vọng của hôm nay.** Không có gì kiểm tra rằng kết quả lịch sử được giữ nguyên, hay
  rằng chúng dịch chuyển một lượng có giải thích.
- **Quá khứ không nằm trong dữ liệu test.** Một fixture chỉ phủ một tuần thì không thể cho thấy một quý
  đã công bố bị thay đổi.

## Các failure mode

**1. Sửa tại chỗ là âm thầm công bố lại lịch sử.** Một view hay semantic model bị thay thế sẽ tính lại
mọi kỳ mà nó bao phủ. Đính chính là chính đáng; đính chính lặng lẽ thì không. Những báo cáo đã gửi, chỉ
tiêu đã đặt và đợt audit đã qua giờ vênh với hệ thống gốc.

**2. Một cái tên gánh nhiều đại lượng.** Giá trị đơn hàng lúc checkout, tiền đã settle sau khi trừ
hoàn tiền, và doanh thu ghi nhận theo chính sách kế toán — cả ba đều đúng và đều khác nhau. Gọi chung
tất cả là "revenue" thì chắc chắn một cuộc họp sẽ có ba con số. Đặt cho chúng những tên riêng và ghi lại
chúng liên hệ với nhau ra sao. Mục tiêu là giải thích được chênh lệch, không phải ép chúng khớp nhau.
Xem thêm mode 3 trong [ngữ nghĩa analytics](analytics-semantics.md).

**3. Mốc thời gian không được nói rõ.** "Revenue hôm nay" tính theo `created_at`, `paid_at` và
`recognised_at` là ba con số. Chốt ngày theo UTC và theo giờ địa phương cũng vậy, và số liệu dùng hai
snapshot tỉ giá FX khác nhau cũng vậy. Định nghĩa phải nêu timestamp nó dùng, múi giờ để chốt ngày,
version FX, và một kỳ đang mở hay đã đóng. Nhờ thế một khoản đính chính đến muộn không bị nhầm thành bug;
xem [stream processing](stream-processing.md#provisional-and-final-figures).

**4. Phân bổ giữa các grain là quy tắc nghiệp vụ, không phải một phép join.** Semantic engine có thể từ
chối một join gây fan-out, nhưng nó không thể quyết định phí vận chuyển hay chiết khấu cấp đơn hàng được
chia cho từng item thế nào khi ai đó tách revenue theo danh mục: chia đều, theo giá trị item, hay không
chia. Hãy mã hóa quy tắc đó trong model, và test rằng các phần đã phân bổ cộng lại đúng bằng tổng đơn
hàng.

**5. Tỉ lệ bị lấy trung bình.** Trung bình của các tỉ lệ chuyển đổi theo ngày không phải là tỉ lệ
chuyển đổi của cả kỳ. Một tỉ lệ được gộp bằng tổng tử số chia tổng mẫu số, ở mọi cấp roll-up. Hãy định
nghĩa tử số và mẫu số thành metric riêng, thay vì lấy đầu ra của tỉ lệ.

**6. Khi sự cố thì quay về SQL cũ.** Lúc semantic service ngừng chạy, một dashboard lặng lẽ chạy bản sao
định nghĩa SQL thô vẫn xanh, nhưng hiển thị sai version. Thay vào đó, hãy trả kết quả đã được chứng nhận
gần nhất, kèm nhãn thời điểm as-of của nó.

**7. Một tầng chậm sẽ bị đi đường vòng.** Nếu query metric mất hàng chục giây, analyst sẽ chép SQL được
sinh ra vào notebook riêng, và các định nghĩa bắt đầu lệch nhau. Hãy pre-aggregate những grain phổ biến
và định tuyến query về đó; đo latency như một phần contract của tầng này.

## Phát hành một version mới

Coi việc đổi định nghĩa là một bản phát hành có consumer, không phải một bản sửa lỗi.

```
net_settled_v1 = captures − refunds
net_settled_v2 = captures − refunds − disputes_lost      (effective 2027-01-01)

merchant M, January:  captures 2,400   refunds 300   disputes lost 150
v1 = 2,100   v2 = 1,950   expected delta = −150, all attributed to DISPUTES_LOST
```

- **Chọn chính sách công bố lại trước khi phát hành.** Bạn có thể tính lại lịch sử và công bố các
  khoản chênh. Bạn có thể chỉ áp dụng thay đổi về sau, kể từ một ngày hiệu lực, và đóng băng quá khứ.
  Hoặc bạn có thể chạy song song cả hai version qua một giai đoạn chuyển tiếp, với một bảng cầu nối giải
  thích phần chênh lệch. Không chọn gì thì lịch sử vẫn bị công bố lại, chỉ là do vô tình.
- **Chạy shadow version mới** song song với version cũ trên dữ liệu production ít nhất một chu kỳ báo
  cáo trọn vẹn. Gán mọi chênh lệch cho một mã lý do (thay đổi chính sách, một phân khúc bị loại, một
  khoản đính chính muộn, version FX, một lỗi đã biết). Còn một khoản tiền lệch mà chưa ai lý giải được
  thì việc chuyển đổi phải dừng lại; không được làm tròn cho nó biến mất.
- **Ghim consumer vào một version** (`net_settled@2`) và cho version cũ nghỉ hưu dựa trên mức sử dụng
  đo được, như trong [data contract](data-contracts.md#retiring-a-version).
- **Chủ sở hữu nghiệp vụ duyệt ý nghĩa; CI duyệt phần cơ học.** Một pull request qua hết mọi test nhưng
  chỉ được duyệt bởi người không nắm chính sách kế toán sẽ cho ra một metric sai một cách nhất quán.

## Checklist review

- [ ] Định nghĩa metric dùng chung không bị thay thế tại chỗ; thay đổi là các bản phát hành có version
- [ ] Mỗi thay đổi nêu chính sách công bố lại: công bố lại kèm chênh lệch, chỉ áp dụng về sau, hoặc có bảng cầu nối
- [ ] Version mới chạy shadow một chu kỳ trọn vẹn; khoản tiền lệch chưa lý giải được thì dừng việc chuyển đổi
- [ ] Đại lượng khác nhau có tên khác nhau; không có "revenue" trơn
- [ ] Mỗi metric nêu timestamp, múi giờ chốt ngày, version FX và trạng thái mở/đóng
- [ ] Số tiền cấp đơn hàng chia cho các item dùng một quy tắc phân bổ được khai báo và cộng lại khớp
- [ ] Tỉ lệ được gộp bằng tổng tử số chia tổng mẫu số
- [ ] Khi sự cố, trả kết quả đã chứng nhận gần nhất kèm thời điểm as-of, không bao giờ dùng bản sao SQL cũ
- [ ] Mỗi metric có một chủ sở hữu nghiệp vụ duyệt các thay đổi về ý nghĩa của nó

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, phần P15
([collection](https://www.patreon.com/collection/2451327)). Từ bài viết: ba con số revenue từ cùng một
warehouse, metric như một contract chứ không phải một công cụ, fan-out do grain và quyết định phân bổ mà
semantic engine không tự làm được, nhiều trục thời gian với nhãn tạm tính so với đã chốt, tính nhất quán
so với tính đồng nhất, bản hotfix tài khoản test đã viết lại lịch sử, một bản phát hành có version kèm
khoản chênh kỳ vọng, ba chiến lược công bố lại, chạy shadow với mã lý do và khoản chênh không giải thích
được chặn việc chuyển đổi, latency đẩy người dùng đi vòng qua tầng metric, và trả một snapshot đã chứng
nhận thay vì quay về SQL cũ. Của repository này: ví dụ view, quy tắc gộp tỉ lệ, các con số của bản phát
hành, việc ghim version cho consumer, và checklist.*
