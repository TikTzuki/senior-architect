---
source_sha256: e2bb8a873417d515d11a3c2d900f315b9e99ba62af8212a0f4b052129413130b
---

# Table trên object storage

**Quy tắc: object store nhất quán theo từng object; còn một table gồm rất nhiều object.** Không có table
format, người đọc sẽ thấy những batch mới ghi được một nửa và những file bị xóa ngay dưới chân mình. Có
table format, bạn được snapshot nguyên tử nhưng phải gánh thêm xung đột khi commit và việc bảo trì mà
nếu làm sai sẽ làm hỏng chính những người đọc đó.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) ·
[ngữ nghĩa analytics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
**table trên object storage** (trang này) ·
[truy cập dữ liệu liên kết](federated-data-access.md) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Một thư mục chứa file không phải là một table](#a-directory-of-files-is-not-a-table)
- [Table format sửa được gì](#what-a-table-format-fixes)
- [Table format thêm vào gì hoặc bỏ ngỏ gì](#what-a-table-format-adds-or-leaves-open)
- [Checklist review](#review-checklist)

## Anti-pattern

```
writers (every pod, every 30 s)            readers
   │  PUT s3://lake/clicks/user_id=8812/part-<uuid>.json   (40 KB)
   │  PUT ...                                              spark.read.json("s3://lake/clicks/")
   ▼                                                       trino: SELECT ... FROM clicks
 s3://lake/clicks/   ← "the table" is whatever the prefix lists right now
```

Mỗi lệnh `PUT` đều thành công và đọc được ngay lập tức. Tính nhất quán mạnh theo từng object, thứ mà cả
S3 lẫn GCS đều cung cấp, là có thật. Nhưng đó không phải là bảo đảm mà một table cần.

## Vì sao môi trường dev che giấu lỗi này

- **Chỉ vài trăm file.** Việc liệt kê và lập kế hoạch query diễn ra tức thì, nên số lượng file không bao
  giờ trông giống một chi phí.
- **Một writer không bao giờ sập giữa batch**, nên không người đọc nào thấy một lần ghi dở dang.
- **Không có bảo trì chạy đồng thời.** Không có gì compact hay xóa file trong lúc một query test đang
  chạy.
- **Chỉ một version của producer.** File nào cũng cùng schema, nên schema-on-read có vẻ cứ thế mà chạy.

## Một thư mục chứa file không phải là một table

**1. Batch dở dang vẫn hiện ra.** Một job ghi 100 file và chết sau file thứ 73 để lại 73 file mà mọi
người đọc liệt kê prefix đều sẽ tính vào: dataset thiếu 27% và chẳng có gì báo điều đó. Lần retry ghi
lại đủ 100 file, và giờ lượng row của 73 batch bị nhân đôi. Một marker `_SUCCESS` hay file manifest chỉ
giúp được những người đọc có kiểm tra nó; đó là quy ước, không phải cơ chế cưỡng chế.

**2. Người đọc chạy đua với writer và việc dọn dẹp.** Một query liệt kê prefix trong lúc writer đang ghi
dở sẽ đọc một hỗn hợp file cũ và mới. Một lần overwrite hay compaction xóa file cũ trong khi một query
dài vẫn đang đọc chúng sẽ làm query đó thất bại, hoặc khiến nó âm thầm bỏ qua dữ liệu, tùy engine.

**3. File nhỏ biến khâu lập kế hoạch thành nút cổ chai.** Hàng nghìn file mỗi partition nghĩa là hàng
nghìn lời gọi list và metadata tới store và catalog, một driver phải giữ toàn bộ danh sách file trong bộ
nhớ, và mỗi file một lần mở cùng một lần đọc footer, có thể tốn hơn cả bản thân dữ liệu. Engine có thể
thất bại ngay ở bước lập kế hoạch trước khi đọc được row nào. Nguyên nhân thường gặp là partition theo
một key có cardinality cao (`user_id`) và các writer dạng streaming commit vài giây một lần. Kích thước
file vài trăm megabyte sau compaction là mục tiêu điển hình; mỗi lựa chọn chu kỳ commit là một sự đánh
đổi giữa độ tươi của dữ liệu và số lượng file.

**4. Không có gì từ chối một thay đổi schema.** Một producer bắt đầu ghi `amount` dưới dạng
`"120000 VND"` hay chuyển timestamp từ ISO-8601 sang epoch seconds vẫn ghi thành công mọi lần. Sau đó các
file có kiểu khác nhau cho cùng một cột khiến người đọc thất bại, hoặc cast thành `NULL` và đếm thiếu,
tùy engine. Schema-on-read không xóa bỏ contract, nó chỉ dời chỗ vỡ sang từng consumer; xem
[raw-data-landing-zone](raw-data-landing-zone.md).

## Table format sửa được gì

Iceberg, Delta Lake và Hudi định nghĩa lại table là *các file được liệt kê bởi snapshot metadata hiện
tại*, chứ không phải các file nằm dưới một prefix:

- Một lần ghi thêm file vào, rồi commit một snapshot mới bằng cách hoán đổi nguyên tử một con trỏ trong
  catalog hoặc log. File của một lần ghi bị sập không bao giờ được tham chiếu tới, nên chúng vô hình.
- Người đọc xác định snapshot hiện tại một lần và đọc đúng danh sách file đó, bất kể có bao nhiêu lần
  commit xảy ra trong lúc query chạy (snapshot isolation).
- Thay đổi schema là thao tác trên metadata có kiểm tra tương thích, và các snapshot cũ cho phép time
  travel cũng như rollback một lần load hỏng.

Điều đó giải quyết các failure mode 1, 2 và 4 ở mức table. Nó thay đổi phần việc còn lại chứ không chấm
dứt nó.

## Table format thêm vào gì hoặc bỏ ngỏ gì

**1. Các writer đồng thời xung đột với nhau.** Commit mang tính lạc quan. Các lần append vào những file
không giao nhau thường đều thành công, nhưng hai job `MERGE`, `UPDATE`, `DELETE` hay overwrite đụng tới
cùng các file sẽ xung đột, và một job thất bại hoặc phải retry. Một upsert dạng streaming và một backfill
trên cùng các partition có thể retry lẫn nhau tới mức đứng hẳn. Hãy cho mỗi table, hoặc mỗi dải
partition, một writer duy nhất, hoặc dồn mọi lần ghi qua một job.

**2. Bảo trì là một phụ thuộc của production.** Mỗi lần update ghi ra file mới và để lại file cũ vẫn được
các snapshot cũ tham chiếu. Không có compaction, expire snapshot, dọn orphan file và ghi lại manifest
theo lịch, metadata và số file sẽ tăng cho tới khi việc lập kế hoạch chậm lại và chi phí lưu trữ leo
thang. Row đã xóa cũng vẫn tồn tại vật lý trong các snapshot cũ cho tới khi chúng hết hạn, điều này
quan trọng với các yêu cầu xóa dữ liệu; xem [data-retention-and-history](data-retention-and-history.md).

**3. Dọn dẹp quá hăng làm hỏng cả người đọc lẫn writer.** Expire snapshot hay vacuum với thời gian giữ
lại ngắn hơn query dài nhất hoặc cửa sổ rollback của bạn, thì các query đang chạy sẽ thất bại vì thiếu
file và không còn rollback được nữa. Chạy dọn orphan file với tuổi tối thiểu quá ngắn thì nó xóa những
file mà một lần ghi đang diễn ra chưa kịp commit, làm hỏng lần ghi đó. Thời gian giữ lại phải dài hơn
query dài nhất, cửa sổ rollback và lần ghi dài nhất.

**4. ACID chỉ tính trên từng table và không biết gì về ý nghĩa.** Hai table được commit bởi hai job riêng
có thể bị quan sát tại những thời điểm không nhất quán với nhau. Hai bản sao của cùng một khoản thanh
toán với event id khác nhau đều là row hợp lệ trong một snapshot hợp lệ. Khử trùng lặp, đối soát và tính
nhất quán giữa các table vẫn là việc của pipeline; xem
[analytics-pipeline-correctness](analytics-pipeline-correctness.md).

**5. Scan engine không phải là tầng phục vụ.** Query trên object storage lần nào chạy cũng phải trả giá
cho việc đọc metadata từ xa và mở file. Điều đó hợp với batch, ML và công việc ad-hoc; còn dashboard có
nhiều người dùng đồng thời và mục tiêu latency tính bằng giây vẫn cần một serving store hoặc kết quả đã
materialize đứng phía trước.

## Checklist review

- [ ] Người đọc query qua table format hoặc tôn trọng commit marker, không bao giờ đọc "bất cứ thứ gì prefix đang liệt kê"
- [ ] Một lần ghi thất bại không thể để lại dữ liệu hiện ra dở dang, và lần retry của nó không thể nhân đôi row
- [ ] Partition dùng key có cardinality thấp (ngày, giờ, region), không dùng id của user hay entity
- [ ] Chu kỳ commit của streaming và compaction giữ file ở kích thước hợp lý
- [ ] Thay đổi schema của producer được kiểm tra trước khi landing, không phải để người đọc tự phát hiện
- [ ] Mỗi table hoặc dải partition có một writer; các job `MERGE`/overwrite xung đột nhau được chạy
      tuần tự
- [ ] Compaction, expire snapshot, dọn orphan và ghi lại manifest được lên lịch và có người chịu trách nhiệm
- [ ] Thời gian giữ snapshot và vacuum dài hơn query dài nhất, cửa sổ rollback và lần ghi dài nhất
- [ ] Việc xóa dữ liệu tính đến cả dữ liệu còn nằm trong các snapshot chưa hết hạn
- [ ] Dashboard có độ đồng thời cao được phục vụ từ serving store, không phải từ việc scan data lake

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, các phần
P6 và P7 ([collection](https://www.patreon.com/collection/2451327)). Lấy từ các bài viết: tính nhất quán
theo từng object so với ở mức table, batch dở dang 73 trên 100 và các bản trùng do retry, file nhỏ làm hỏng
khâu lập kế hoạch và việc partition theo key cardinality cao, schema-on-read dời chỗ vỡ sang người đọc,
cơ chế snapshot và commit nguyên tử, xung đột commit lạc quan, bốn tác vụ bảo trì và việc dọn dẹp quá
sớm, ACID của table không khử trùng lặp, và việc giữ một tầng phục vụ cho BI có độ đồng thời cao. Của
repository này: lưu ý về commit marker, chu kỳ commit của streaming như một sự đánh đổi về số file, việc
dọn orphan làm hỏng các lần ghi đang diễn ra, thời gian giữ lại bị ràng buộc bởi lần ghi dài nhất, snapshot
chưa hết hạn và việc xóa dữ liệu, và checklist.*
