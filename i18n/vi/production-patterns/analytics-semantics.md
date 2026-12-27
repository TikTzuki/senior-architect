---
source_sha256: 2ce50c7cae3e4d7b3d0bb994669c61d96424bc54408d08d2f49d5de365007fd9
---

# Ngữ nghĩa analytics

**Quy tắc: một row được nạp đúng vẫn có thể bị tính vào sai chỗ.** Việc quy kết theo lịch sử, nguyên
nhân đằng sau một thay đổi, định nghĩa metric và hình dạng của key đều phải được mô hình hóa tường
minh. Pipeline không thể tự suy ra chúng từ các thay đổi trên row, và không một bước kiểm tra truyền tải
nào nhận ra khi chúng sai.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) · **ngữ nghĩa analytics** (trang này) ·
[change data capture](change-data-capture.md) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Những kiểu nạp đúng nhưng mang nghĩa sai](#ways-a-correct-load-means-the-wrong-thing)
- [Checklist review](#review-checklist)

## Anti-pattern

```sql
-- quarterly revenue by region, re-run for the board pack
SELECT c.region, SUM(p.amount) AS revenue
FROM wh.payments p
JOIN wh.customers c ON c.customer_code = p.customer_ref   -- current row only; codes differ in shape
WHERE p.status <> 'CANCELLED'                             -- every cancellation treated alike
GROUP BY c.region;
```

Quá trình nạp dữ liệu phía sau query này có idempotency, đã khử trùng lặp và khớp sổ tới từng xu. Vậy
mà các con số vẫn xê dịch:
- doanh thu vùng North của quý trước giảm xuống khi khách hàng chuyển đi nơi khác;
- những payment có `customer_ref` được đệm số 0 ở đầu trượt khỏi phép join mà không báo lỗi gì;
- một order trùng đã được gộp vào order khác bị loại ra y hệt như một lần từ chối vì gian lận.

Mọi bước kiểm tra của pipeline đều qua, vì không cái nào trong số này là lỗi truyền tải.

## Vì sao môi trường dev che giấu lỗi này

- **Dimension không đổi trong lúc test.** Chẳng ai chuyển một khách hàng sang vùng khác giữa chừng
  một fixture, nên ghi đè hay đánh version đều cho cùng một đáp án.
- **Chỉ có một hệ thống nguồn.** Key nào cũng cùng kiểu và cùng dạng, nên join không bao giờ rơi mất row.
- **Việc hủy hiếm gặp và giống nhau.** Dữ liệu test chỉ có một lý do hủy, nên một mã trạng thái trông
  có vẻ là đủ.
- **Chỉ có một consumer.** Người viết query cũng là người đọc kết quả, nên không ai tranh cãi
  "doanh thu" nghĩa là gì.

## Những kiểu nạp đúng nhưng mang nghĩa sai

**1. Dimension bị ghi đè tại chỗ.** Fact được quy kết thông qua dimension: vùng của khách hàng, hạng
của merchant, danh mục sản phẩm. Nếu bảng dimension được cập nhật tại chỗ (type 1 theo cách gọi quen
thuộc của slowly-changing dimension), thì chuyển một khách hàng từ vùng North sang South sẽ quy kết lại
toàn bộ doanh thu trong quá khứ của khách hàng đó cho South, và báo cáo theo vùng của năm ngoái thay
đổi dù không một fact nào thay đổi. Dimension dùng để quy kết theo lịch sử phải được đánh version kèm
khoảng thời gian hiệu lực (type 2), và fact phải join với version còn hiệu lực tại thời điểm nghiệp vụ
của fact đó. Ghi đè chỉ đúng với những chỉnh sửa không có lịch sử phân tích, chẳng hạn một cái tên
gõ nhầm.

**2. Ý nghĩa bị mất trong một thay đổi row.** CDC ghi lại rằng `status` đã thành `CANCELLED`, chứ không
ghi *vì sao*: một lần từ chối vì gian lận, một order trùng được gộp vào order khác, và một authorization
hết hạn trước khi capture, mỗi trường hợp tính khác nhau vào doanh thu gộp và doanh thu ròng. Nếu báo
cáo phụ thuộc vào lý do, thì lý do phải là một cột hoặc một domain event do producer sở hữu, chứ không
phải thứ được suy ngược từ chênh lệch giữa các row ở hạ nguồn; xem [change data capture](change-data-capture.md).

**3. Một cái tên, nhiều định nghĩa.** Khi team nào cũng tự tính "doanh thu" từ bảng thô, mỗi team chọn
bộ lọc, mốc thời gian và khung hoàn tiền riêng. Hai dashboard lệch nhau, cả hai query đều "đúng", và
cả tổ chức cãi nhau về con số thay vì hành động. Một metric dùng để ra quyết định cần một định nghĩa
duy nhất có người sở hữu, nêu rõ grain, mốc thời gian và quy tắc bao gồm, và thay đổi nó là một lần
release có version; xem [metric có version](versioned-metrics.md).

**4. Key giống nhau về nghĩa nhưng khác nhau về hình dạng.** Hệ thống này lưu khách hàng dưới dạng chuỗi
UUID, hệ thống kia dạng số nguyên 64-bit, hệ thống thứ ba dạng chuỗi đệm số 0, hoặc cùng một mã nhưng
khác chữ hoa chữ thường. Join giữa chúng không hề báo lỗi: ép kiểu ngầm, số 0 bị cắt và so sánh phân
biệt hoa thường lặng lẽ làm rơi hoặc ghép sai row, và các con số tổng cứ thế lệch đi. Hãy chuẩn hóa key
về một kiểu và một dạng chuẩn ngay tại ranh giới, và assert độ phủ của join (tỷ lệ row tìm được bản
ghép) để khi số bản ghép tụt xuống thì lần chạy thất bại thay vì báo cáo co lại.

## Checklist review

- [ ] Dimension dùng để quy kết theo lịch sử được đánh version (type 2), join theo thời điểm nghiệp vụ
- [ ] Cập nhật dimension tại chỗ chỉ giới hạn ở những chỉnh sửa không có lịch sử phân tích
- [ ] Lý do làm thay đổi cách tính một row là cột hoặc event do producer sở hữu, không suy ra từ diff
- [ ] Metric dùng để ra quyết định có một định nghĩa duy nhất, có người sở hữu, có version (grain, mốc thời gian, quy tắc bao gồm)
- [ ] Join key được chuẩn hóa về một kiểu và một dạng tại ranh giới
- [ ] Độ phủ của join được assert, để khi số bản ghép tụt xuống thì lần chạy thất bại

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, các phần
P2, P4 và P10 ([collection](https://www.patreon.com/collection/2451327)). Lấy từ các bài viết: CDC đánh
mất lý do của một thay đổi và việc các team định nghĩa doanh thu mâu thuẫn nhau (P2), dimension có
version (P4), và sự lệch kiểu định danh giữa các hệ thống (P10). Của repository này: ví dụ doanh thu
theo vùng, phép assert độ phủ, và checklist. Được tách ra từ
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md).*
