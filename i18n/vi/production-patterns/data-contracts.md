---
source_sha256: f60f1223b5adc334ba18bc9d89c9f3b044603a0ec91bd0d0387b620f7c3a0568
---

# Data contract

**Quy tắc: một bước kiểm tra schema chứng minh payload vẫn parse được. Nó không chứng minh được rằng
consumer nào vẫn còn tính ra kết quả đúng.** Một dataset hay topic mà các team khác đọc cần một
contract bao quát ý nghĩa, chất lượng, độ tươi và quyền sở hữu, chứ không chỉ hình dạng. Mọi thay đổi
đều phải được đối chiếu với cách consumer thực sự dùng dữ liệu.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) ·
[ngữ nghĩa analytics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) · **data contract** (trang này) ·
[stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

Liên quan: [tiến hóa schema event](event-schema-evolution.md) nói về việc giữ cho lịch sử event đã lưu
vẫn đọc được; [hợp đồng API & versioning](api-contracts.md) nói về các thay đổi làm vỡ request/response.
Bài học này nói về dataset và stream được chia sẻ vượt qua ranh giới giữa các team.

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Những thay đổi lọt qua registry mà vẫn làm vỡ](#changes-that-pass-the-registry-and-still-break)
- [Contract phải nói những gì](#what-the-contract-has-to-say)
- [Cho một version nghỉ hưu](#retiring-a-version)
- [Checklist review](#review-checklist)

## Anti-pattern

```diff
 // shipment event, producer side
 enum DeliveryState {
   IN_TRANSIT = 1;
   DELIVERED  = 2;
   RETURNED   = 3;
+  HANDED_TO_LOCKER = 4;   // parcel in a pickup locker, customer not yet collected
 }
```

Schema registry chấp nhận nó: thay đổi này chỉ thêm vào và tương thích ngược. Ở phía hạ nguồn, không
có gì crash, nhưng consumer nào cũng cho ra một con số sai:

```sql
-- on-time delivery report
SELECT carrier, AVG(CASE WHEN state = 'DELIVERED' THEN 1 ELSE 0 END) AS delivered_rate ...
-- courier payout job
... WHERE state IN ('DELIVERED', 'RETURNED')          -- locker drops: courier unpaid
-- cleansing step
CASE WHEN state IN (<known values>) THEN state ELSE 'OTHER' END   -- new value vanishes into OTHER
```

## Vì sao môi trường dev che giấu lỗi này

- **Test của producer dùng code của producer.** Không ai chạy filter, join và các nhánh `CASE` của
  consumer với giá trị mới trước khi release.
- **Công cụ kiểm tra tương thích kiểm tra byte, không kiểm tra nhánh logic.** "Tương thích ngược" nghĩa
  là dữ liệu cũ vẫn decode được dưới schema mới. Nó không nói gì về việc *logic* cũ đọc dữ liệu mới.
- **Consumer là vô hình.** Catalog liệt kê những ai đã đăng ký; còn notebook, file CSV export và dbt
  model của team khác query thẳng vào bảng thì không có trong danh sách.
- **Con số sai trông vẫn hợp lý.** Tỉ lệ giao hàng tụt bốn điểm là một câu chuyện kinh doanh, không phải
  một alert.

## Những thay đổi lọt qua registry mà vẫn làm vỡ

**Một giá trị được thêm vào bị định tuyến sai, chứ không bị từ chối.** Matching đầy đủ mà ném lỗi khi
gặp giá trị lạ là kiểu hỏng ồn ào; xem [hợp đồng API & versioning](api-contracts.md#three-breakages-that-pass-every-schema-check).
Kiểu hỏng im lặng thì phổ biến hơn trong dữ liệu. Filter so sánh bằng loại bỏ giá trị mới, nhánh `ELSE`
nuốt nó, và các job làm sạch ánh xạ lại nó thành `OTHER`. Một nhánh fallback vừa giữ cho pipeline tiếp
tục chạy, vừa giấu giá trị đó trong số tổng hợp. Vì vậy fallback cần có một bộ đếm: số row đã rơi vào
nó, và alert khi con số này lớn hơn không.

**Hành vi của từng format khác nhau, và chẳng cái nào là một quyết định nghiệp vụ.** Một reader Avro
gặp một enum symbol không có trong schema của nó sẽ báo lỗi, trừ khi reader schema khai báo `default`
cho enum, lúc đó nó lặng lẽ thay bằng giá trị mặc định. Enum trong Protobuf proto3 là mở: con số lạ được
giữ lại và hiện ra như một giá trị không nhận diện được. Enum đóng của proto2 chuyển nó sang unknown
fields và đọc field đó bằng giá trị mặc định. Với JSON, ánh xạ thế nào là tùy từng reader. Format làm gì
đi nữa thì đó cũng không phải là "job trả tiền nên làm gì với một đơn bỏ vào tủ khóa".

**Một cột được thêm vào làm vỡ consumer đọc theo vị trí.** `SELECT *` vào một bảng có số cột cố định,
`INSERT` không kèm danh sách cột, và các file CSV export được đọc theo chỉ số cột đều bị lệch hoặc lỗi
khi xuất hiện một cột mới. Consumer phải gọi tên những cột mình dùng.

**Ý nghĩa dịch chuyển dưới một kiểu dữ liệu không đổi.** Một `refund_reason` nullable, nơi null từng có
nghĩa là "không hoàn tiền", bắt đầu mang nghĩa "chưa được phân loại". Một `delivered_at` bắt đầu được
điền ngày hẹn giao lúc đặt hàng rồi bị ghi đè sau đó. Kiểu dữ liệu không đổi và mọi bước kiểm tra đều
qua. Ý nghĩa thay đổi thì phải có field mới; không bao giờ dùng lại field cũ (xem
[tiến hóa schema event](event-schema-evolution.md#shape-changes-and-meaning-changes)).

## Contract phải nói những gì

Hãy giữ nó trong repository của producer, đánh version cùng với đoạn code phát ra dữ liệu, và kiểm tra
trong CI. Ngoài schema, nó nêu rõ:

- **Ý nghĩa của từng field:** đơn vị, tiền tệ, múi giờ, null nghĩa là gì so với số không hoặc rỗng, độ
  hạt (grain) của một row, và sự kiện nghiệp vụ nào tạo ra nó.
- **Tập giá trị đóng hay mở.** Với mỗi enum, consumer có phải xử lý những giá trị chưa được liệt kê hay
  không, và producer cam kết điều gì trước khi thêm một giá trị: báo trước và một mẫu dữ liệu.
- **Quy tắc chất lượng** chạy ở phía producer trước khi công bố: tính duy nhất ở mức grain, kiểm tra
  tham chiếu, và đối soát tổng khi có liên quan đến tiền. Đây chính là cổng chặn giống như trong
  [tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md).
- **Độ tươi và cách phân phối:** dữ liệu được phép cũ đến mức nào, bảo đảm về thứ tự, chính sách cho dữ
  liệu đến muộn, thời gian lưu giữ.
- **Owner và consumer:** một team producer chịu trách nhiệm về nó, và các consumer đăng ký những gì họ
  đọc. Việc đăng ký phục vụ phân tích ảnh hưởng; nó không trao quyền phủ quyết. Một contract cho phép
  bất kỳ consumer đơn lẻ nào chặn mọi thay đổi sẽ đóng băng producer.
- **Bề mặt được công bố.** Những field không nằm trong contract là nội bộ và có thể đổi mà không báo
  trước. Consumer chỉ xây dựng trên các field đã được công bố.

Một thay đổi contract được review như một thay đổi API. CI của producer chạy các query mẫu hoặc contract
test của những consumer đã đăng ký trên dữ liệu mẫu có chứa giá trị hoặc field mới.

## Cho một version nghỉ hưu

Khác với event store, một bảng hay topic dùng chung thực sự có thể bỏ version cũ của nó. Bằng chứng cho
thấy việc đó an toàn đến từ quan sát, không đến từ catalog:

1. Tìm ra những ai đang đọc từ **query log và consumer group của topic**, không chỉ từ danh sách đăng
   ký. Lineage được parse tĩnh từ SQL là điểm khởi đầu, không phải một bản kiểm kê. Nó vẽ ra những cạnh
   sai, nối mọi bảng mà một job đọc với mọi bảng mà job đó ghi, và bỏ sót những cạnh đi qua SQL động,
   bảng tạm hoặc code Python và Scala. Hãy so lineage được khai báo với những gì thực sự được đọc trong
   vài tháng gần đây. Có những consumer nằm hoàn toàn ngoài nền tảng: tải CSV thủ công, extract cho BI,
   spreadsheet, các luồng reverse-ETL đồng bộ sang công cụ SaaS. Hãy nói rõ cái nào bạn nhìn thấy được
   và cái nào bạn đang giả định, và đề nghị owner của các consumer quan trọng xác nhận thay đổi một cách
   có ghi nhận.
2. Công bố version mới **song song** với version cũ, thông qua một adapter view hoặc một topic chạy song
   song. Chỉ ghi vào cả hai nếu có một bước đối soát giữa chúng đang chạy và đã lên kế hoạch rollback.
   Nếu không, ghi kép sẽ nhân đôi số chỗ dữ liệu có thể lệch nhau.
3. Chuyển từng consumer một, theo dõi số lần rơi vào fallback, số row bị từ chối và tổng đối soát.
4. Chỉ gỡ version cũ sau khi **số lượt đọc đo được trên nó bằng không** suốt một chu kỳ kinh doanh trọn
   vẹn, kể cả các job cuối tháng chỉ chạy mỗi tháng một lần.

Thiếu bước 4, v1, v2 và v3 sẽ chạy song song mãi mãi, mỗi cái là một thứ riêng cần giữ cho đúng.

## Checklist review

- [ ] Dataset và topic dùng chung có contract trong repo của producer, được kiểm tra trong CI
- [ ] Contract nêu rõ đơn vị, múi giờ, ngữ nghĩa của null, grain và sự kiện tạo ra cho từng field
- [ ] Mỗi enum được khai báo là mở hay đóng; thêm một giá trị thì đi kèm thông báo trước và một mẫu
- [ ] Mọi fallback cho giá trị lạ (`ELSE`, `OTHER`, default) đều tăng một bộ đếm có alert
- [ ] Consumer gọi tên cột của mình; không có `SELECT *` hay đọc theo vị trí trên dữ liệu dùng chung
- [ ] Ý nghĩa thay đổi thì có field mới, không bao giờ dùng field đang có
- [ ] Consumer được tìm từ query log và consumer group, không chỉ từ danh sách đăng ký
- [ ] Lineage tĩnh được đối chiếu với lượt đọc lúc runtime; các export ngoài nền tảng được liệt kê
- [ ] Version cũ chỉ bị gỡ sau khi đo được số lượt đọc bằng không suốt một chu kỳ kinh doanh trọn vẹn
- [ ] Nếu có ghi kép, nó có bước đối soát và kế hoạch rollback

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, các phần
P12 và P17 ([collection](https://www.patreon.com/collection/2451327)). Từ các bài viết đó: schema so với
contract, giá trị enum mới bị định tuyến sai một cách im lặng khiến các consumer cho kết quả lệch nhau,
tính tương thích có chiều và có nhiều tầng (cấu trúc, hành vi, ngữ nghĩa), ý nghĩa thay đổi dưới một kiểu
dữ liệu không đổi, những gì một contract chứa ngoài schema, nghĩa vụ của producer và consumer, rủi ro
consumer có quyền phủ quyết, cho nghỉ hưu dựa trên số lượt đọc đo được bằng không, và chỉ ghi kép khi có
đối soát và rollback (P12), cùng các cạnh lineage sai và bị thiếu do parser tĩnh, lineage khai báo so với
lineage lúc runtime, consumer nằm ngoài warehouse, và sự xác nhận có ghi nhận từ các consumer quan trọng
(P17). Của repository này: ví dụ về lô hàng, bộ đếm fallback, hành vi của Avro và Protobuf như được nêu ở
đây, consumer đọc theo vị trí, quy tắc chu kỳ kinh doanh, và checklist.*
