---
source_sha256: ccaba89631ea526e8963f444ee3295ad233a0d32b3baeae9ddfc65e1e87f4c88
---

# Tính đúng đắn của analytics pipeline

**Quy tắc: trạng thái thành công của một pipeline chứng nhận việc truyền tải, không chứng nhận sự thật.**
Exit code 0 nghĩa là dữ liệu đã được chuyển đi và không bước nào bị crash. Nó không nói gì về việc row
có bị nhân đôi, bị rơi mất, bị xếp nhầm ngày, hay bị cộng ở sai grain hay không, mà đó lại chính là
những lỗi lọt tới báo cáo tài chính.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
**tính đúng đắn của analytics pipeline** (trang này) · [ngữ nghĩa analytics](analytics-semantics.md) · [change data capture](change-data-capture.md) ·
[vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Những cách một pipeline xanh cho ra con số sai](#ways-a-green-pipeline-produces-a-wrong-number)
- [Đưa tính đúng đắn vào định nghĩa "thành công"](#make-correctness-part-of-success)
- [Checklist review](#review-checklist)

## Anti-pattern

```sql
-- nightly job: append yesterday's changes, then rebuild the revenue table
INSERT INTO wh.orders SELECT * FROM staging.orders_cdc;          -- append, no key

INSERT INTO wh.daily_revenue
SELECT date_trunc('day', o._loaded_at) AS day,                   -- load time
       SUM(o.amount)                                             -- parent measure...
FROM wh.orders o
JOIN wh.order_items i ON i.order_id = o.id                       -- ...after a child join
WHERE o.status <> 'CANCELLED'
GROUP BY 1;
```

Orchestrator hiển thị task nào cũng xanh. Monitoring kiểm tra rằng job đã chạy, xong đúng giờ và đã
ghi ra một số row khác không. Không có gì kiểm tra xem con số nó ghi ra có đúng hay không.

## Vì sao môi trường dev che giấu lỗi này

- **Fixture là quan hệ một-một.** Mỗi order test chỉ có một item, nên phép join cha-con trả về đúng
  một row cho mỗi order và `SUM(amount)` đúng một cách tình cờ.
- **Không có gì được gửi lại.** Ở máy local, một thay đổi tới đúng một lần, theo đúng thứ tự. Trên
  production, CDC connector khởi động lại, job được retry, một đợt backfill chạy lại tuần trước.
- **Mọi thứ diễn ra trong một ngày và một múi giờ.** Không row test nào được tạo lúc 23:58 rồi nạp
  lúc 00:20, nên thời điểm nạp và thời điểm nghiệp vụ không bao giờ vênh nhau.

## Những cách một pipeline xanh cho ra con số sai

**1. Grain bị trôi và join bị nhân bản.** Một đại lượng thuộc về một grain: `amount` tính theo order.
Khi một team phía thượng nguồn thêm một bảng con quan hệ một-nhiều (item, phần chia, lần thử) và
pipeline join nó trước khi tổng hợp, mỗi order bị lặp lại một lần cho mỗi row con và phép cộng bị thổi
phồng. Không có lỗi nào; con số tổng chỉ đơn giản là lớn hơn. Hãy tổng hợp từng phía về grain đích
*trước khi* join, và khai báo grain thành một test uniqueness làm lần chạy thất bại.

Phép nhân y hệt cũng xảy ra giữa hai fact *anh em* cùng một cha. Join capture với refund theo
`order_id` sẽ ghép mọi capture với mọi refund: hai capture và ba refund cho ra sáu row, mỗi capture bị
tính ba lần và mỗi refund bị tính hai lần. Các fact ở grain khác nhau không được join với nhau; chúng
được xếp chồng lên nhau ở grain mà chúng có chung, tức một dòng tiền có dấu:

```sql
SELECT 'capture' AS source, capture_id AS movement_id, order_id, +amount AS signed_amount
FROM captures_deduped
UNION ALL
SELECT 'refund', refund_id, order_id, -amount FROM refunds_deduped
-- unique key (source, movement_id); net per order = SUM(signed_amount)
```

**2. Nạp trùng lặp.** CDC và phần lớn queue đều là at-least-once, và mỗi lần retry, khởi động lại
connector hay backfill đều có thể gửi lại một thay đổi. Một lần nạp chỉ-append biến mỗi lần gửi lại
thành một row thừa, và `SUM`/`COUNT` đều đếm nó. Việc nạp phải có idempotency: `MERGE` theo business
key, hoặc ghi đè nguyên partition để một lần chạy lại thay thế chứ không cộng thêm. Lập luận chung về
khử trùng lặp nằm trong [ngữ nghĩa phân phối message](message-delivery-semantics.md).

**3. Áp dụng update theo thứ tự đến.** Hai update cho cùng một order (`PAID` rồi `REFUNDED`) có thể tới
warehouse sai thứ tự do khác partition hoặc do retry. "Cái đến sau cùng thắng" sẽ để row ở trạng thái
`PAID`. Hãy sắp thứ tự theo vị trí của chính nguồn (log sequence number, version của row, hoặc một
`updated_at` tăng đơn điệu từ nguồn), và bỏ qua một thay đổi đến cũ hơn thứ đang được lưu.

**4. Sai trục thời gian.** Một giao dịch có nhiều mốc thời gian: lúc khách hàng thao tác, lúc row ở
nguồn thay đổi, lúc nó được ghi nhận về mặt kế toán, và lúc pipeline nạp nó. Gom nhóm theo thời điểm
nạp sẽ đẩy các row đến muộn sang ngày hôm sau, hoặc sang năm tài chính sau nếu rơi vào ranh giới cuối
năm. Hãy chia bucket theo thời điểm nghiệp vụ mà báo cáo đề cập, chọn múi giờ cho ranh giới ngày một
cách tường minh, và xử lý lại một cửa sổ nhìn lùi để dữ liệu đến muộn rơi vào đúng kỳ. Lập luận về trục
thời gian được trình bày kỹ trong [dữ liệu thời gian](temporal-data.md).

Dữ liệu đến muộn còn một cái bẫy thứ hai khi một kỳ đã khóa sổ và số liệu đã được báo cáo. Một refund
tới vào tháng Chín cho một order tháng Tám không được lặng lẽ làm thay đổi tổng đã công bố của tháng
Tám. Hãy ghi nhận nó vào kỳ mà nó có hiệu lực, và chỉ thay đổi một kỳ đã khóa thông qua một bút toán
điều chỉnh tường minh, có ghi lại, để báo cáo tháng trước khi chạy lại vẫn cho ra đúng như cũ.

**5. Những lệnh xóa không bao giờ tới.** Một pipeline nạp từ các snapshot định kỳ hoặc từ
`updated_at > :last_run` sẽ không bao giờ thấy một row bị xóa cứng, nên warehouse vẫn tiếp tục đếm nó.
Một cờ xóa mềm mà query hạ nguồn bỏ qua cũng gây ra hậu quả tương tự. Hãy bắt các lệnh xóa từ log hoặc
dưới dạng tombstone, và coi việc xóa và xóa bỏ dữ liệu cá nhân là dữ liệu mà pipeline phải chuyên chở.
Xem [lưu giữ dữ liệu & lịch sử](data-retention-and-history.md).

Việc quy kết thông qua dimension, nguyên nhân đằng sau một thay đổi, định nghĩa metric và hình dạng của
key nằm trong [ngữ nghĩa analytics](analytics-semantics.md): những lỗi mà việc nạp thì đúng còn ý nghĩa
thì sai.

## Đưa tính đúng đắn vào định nghĩa "thành công"

Cách sửa không phải là một orchestrator tốt hơn. Mà là đưa các bước kiểm tra dữ liệu *vào* định nghĩa
hoàn thành:

```
extract ─► load to staging ─► ASSERT ─┬─ pass ─► publish (swap into reporting tables)
                                      └─ fail ─► keep yesterday's tables, alert the owner
```

Hình dạng write-audit-publish này nghĩa là một batch hỏng không bao giờ lộ ra cho consumer. Một lần
chạy trượt các assertion sẽ giữ nguyên dữ liệu tốt gần nhất và gọi người trực, thay vì công bố con số
sai kèm dấu tích xanh. Hãy báo cho cả consumer nữa: một dashboard nói rõ nó đang hiển thị số liệu đã
được chứng nhận của hôm qua vì batch hôm nay không khớp sổ thì tốt hơn nhiều so với một dashboard trông
mới tinh mà lại sai.

Với tiền, cổng kiểm tra không có ngưỡng dung sai tự động. Một chênh lệch tiền không giải thích được
giữa nguồn và đầu ra sẽ fail closed: không job, quy tắc hay ngưỡng nào được miễn cho nó. Một chênh lệch
hợp lệ, chẳng hạn một điều chỉnh thủ công đã biết, chỉ được chấp nhận thông qua một ngoại lệ được một
người sở hữu có danh tính phê duyệt và có thời hạn. Mỗi bước kiểm tra ghi kết quả của nó (số đếm, tổng,
checksum, run id, thời gian) vào một bản ghi bền vững, để câu hỏi "con số này đã được khớp sổ chưa?" có
câu trả lời không phụ thuộc vào trí nhớ của ai.

Các assertion đáng có, xếp theo mức độ thường xuyên bắt được sự cố thật:

- **Uniqueness ở grain đã khai báo:** không có business key trùng lặp trong bảng đầu ra.
- **Khớp sổ với nguồn:** số row và tổng tiền theo từng ngày nghiệp vụ khớp với hệ thống nguồn trong
  một mức dung sai đã nêu rõ. Một chênh lệch làm lần chạy thất bại; nó không phải một cảnh báo.
- **Tính đầy đủ:** mọi partition, nguồn và ngày nghiệp vụ được kỳ vọng đều có mặt.
- **Watermark độ tươi:** timestamp nghiệp vụ mới nhất nằm trong độ trễ đã thỏa thuận, để phân biệt
  được một pipeline bị kẹt với một ngày vắng giao dịch.
- **Kiểm tra contract ở đầu vào:** các cột, kiểu dữ liệu và cardinality phía thượng nguồn mà pipeline
  dựa vào được xác minh trước khi biến đổi, để một thay đổi schema phía thượng nguồn thất bại ồn ào ngay
  tại ranh giới.

Quyền sở hữu suy ra từ đây. Team platform sở hữu việc pipeline chạy và các bước kiểm tra được thực thi.
Team domain sinh ra dữ liệu sở hữu ý nghĩa của các con số và sửa chúng khi khớp sổ thất bại, vì chỉ họ
mới biết một chênh lệch là bug hay là một sự kiện nghiệp vụ.

## Checklist review

- [ ] Mọi bảng đầu ra khai báo grain của nó, và một test uniqueness trên grain đó làm lần chạy thất bại
- [ ] Đại lượng ở cấp cha được tổng hợp trước khi join với bảng con
- [ ] Fact ở grain khác nhau được xếp chồng thành dòng tiền có dấu, không bao giờ join với nhau
- [ ] Việc nạp có idempotency (`MERGE` theo business key hoặc ghi đè partition); chạy lại một ngày
      không làm đổi tổng của ngày đó
- [ ] Thay đổi sai thứ tự được giải quyết theo vị trí hoặc version ở nguồn, không theo thứ tự đến
- [ ] Báo cáo chia bucket theo thời điểm nghiệp vụ, với múi giờ tường minh và cửa sổ xử lý lại nhìn lùi
- [ ] Kỳ đã khóa sổ và công bố chỉ thay đổi qua điều chỉnh tường minh
- [ ] Xóa cứng và cờ xóa mềm được truyền xuống và được tôn trọng ở hạ nguồn
- [ ] Khớp sổ số row và tổng tiền với nguồn là cổng chặn trước khi công bố
- [ ] Chênh lệch tiền không giải thích được sẽ fail closed; ngoại lệ do người sở hữu phê duyệt và có thời hạn
- [ ] Mỗi kết quả khớp sổ được lưu kèm run id làm bằng chứng
- [ ] Một batch thất bại để dữ liệu tốt trước đó tiếp tục hiển thị (write-audit-publish)
- [ ] Độ tươi được đo trên timestamp nghiệp vụ, không phải thời điểm job hoàn thành

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, các phần
P2, P4 và P10 ([collection](https://www.patreon.com/collection/2451327)). Lấy từ các bài viết: cách đặt
vấn đề "pipeline xanh, doanh thu sai", các điểm hỏng về grain, trùng lặp và trục thời gian, việc chặn
hoàn thành bằng uniqueness, row bị thiếu và tổng đã khớp sổ, việc giao quyền sở hữu ý nghĩa dữ liệu cho
domain sinh ra nó (P2), và hiện tượng nhân bản giữa các fact anh em cùng cách sửa bằng dòng tiền có dấu,
việc bảo vệ các kỳ đã khóa khỏi event đến muộn, và việc giữ consumer ở dữ liệu đã chứng nhận gần nhất
(P4), và chênh lệch tiền fail closed với ngoại lệ có thời hạn, cùng bằng chứng khớp sổ được lưu lại
(P10). Của repository này: các failure mode về thứ tự sai và truyền lệnh xóa, write-audit-publish, các
assertion về độ tươi và contract đầu vào, và checklist.*
