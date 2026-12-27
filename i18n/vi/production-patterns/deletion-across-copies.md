---
source_sha256: eace67aba8d2886e9378c298d8e7e11b941a545e653ba26bcfeab0955cc8fd13
---

# Xóa dữ liệu trên mọi bản sao

**Quy tắc: một yêu cầu xóa chỉ hoàn tất khi mọi bản sao đều không còn truy cập được và không thể quay
lại, chứ không phải khi row gốc biến mất.** Theo dõi yêu cầu xóa tới từng bản sao. Kiểm tra rằng ở mỗi
nơi việc xóa thật sự có hiệu lực. Và giữ một bản ghi chặn (suppression record) để replay, backfill hay
restore không mang dữ liệu trở lại.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) · [ngữ nghĩa analytics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
**xóa dữ liệu trên mọi bản sao** (trang này) · [dữ liệu huấn luyện ML](ml-training-data.md)

Cách ngăn dữ liệu cá nhân lọt vào lịch sử append-only ngay từ đầu (một kho PII riêng,
crypto-shredding) nằm ở [lưu giữ dữ liệu & lịch sử](data-retention-and-history.md#erasure-when-history-is-append-only).

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Các failure mode](#failure-modes)
- [Hai hạn chót, không phải một](#two-deadlines-not-one)
- [Đóng một yêu cầu](#closing-a-request)
- [Checklist review](#review-checklist)

## Anti-pattern

```python
def erase_customer(customer_id):
    db.execute("DELETE FROM customers WHERE id = %s", [customer_id])
    bus.publish("customer.erased", {"id": customer_id})
    requests.mark(customer_id, status="COMPLETED")      # done
    mailer.send_confirmation(customer_id)
```

Row gốc đã mất và một event đã được phát đi. Trong khi đó khách hàng vẫn còn trong cache cho tới khi
TTL hết hạn, trong search index, trong các file thô của data lake, trong lịch sử của warehouse, trong
feature store, trong một CRM được đồng bộ tuần trước, trong một tệp audience marketing xuất hôm qua, và
trong bản backup đêm qua. Một tháng sau, tệp audience marketing được dựng lại, và một email chiến dịch
tới tay họ.

## Vì sao môi trường dev che giấu lỗi này

- **Môi trường dev chỉ có một kho.** Xóa row là xóa sạch mọi thứ đang có.
- **Không ai replay dữ liệu cũ ở máy local.** Đợt backfill hay restore làm khách hàng đã xóa sống lại
  chỉ xảy ra trên production, nhiều tháng sau.
- **"Đã publish" trông giống "đã xong".** Handler xác nhận event không bao giờ được đối chiếu với cái kho
  mà nó đáng lẽ phải dọn.

## Các failure mode

**1. Những bản sao không ai liệt kê.** Dữ liệu rời khỏi nguồn sẽ nhân lên: change stream, file thô,
lịch sử warehouse, bản trích xuất BI, feature store, tập huấn luyện, search index, cache, công cụ SaaS,
log có ghi lại payload, và những file analyst đã tải về. Một quy trình xóa chỉ biết một phần trong số đó
thì hoàn tất trên giấy. Danh mục bản sao phải lấy từ lineage và các lượt đọc lúc runtime, kể cả các
consumer nằm ngoài nền tảng; xem [data contract](data-contracts.md#retiring-a-version).

**2. Dữ liệu đã xóa quay lại.** Một consumer khởi động lại từ một offset cũ, một đợt backfill từ một
snapshot lịch sử, hay một lần restore từ backup sẽ áp lại các bản ghi được ghi trước khi xóa. Những kho
phía sau áp dụng "ghi sau thắng" theo thứ tự tới nơi sẽ làm khách hàng sống lại. Mỗi ranh giới cần một
danh sách chặn bền vững gồm các chủ thể đã bị xóa, kèm thời điểm hoặc version của lần xóa, và được kiểm
tra khi ingest: bản ghi về một chủ thể bị chặn mà cũ hơn lần xóa thì bị loại bỏ. Việc xóa phải đơn điệu,
để không bước xử lý nào về sau có thể đảo ngược nó. Đánh key cho danh sách bằng một token chủ thể không
mang nghĩa hoặc một keyed hash, không bao giờ bằng email hay tên, nếu không danh sách sẽ trở thành một
bản sao của chính thứ nó cần loại bỏ.

**3. Che cột không phải là ẩn danh hóa.** Đặt `email` và `phone` thành null nhưng vẫn giữ một
`customer_id` cố định, timestamp chính xác, mã bưu chính và dấu vân tay thiết bị thì người đó vẫn bị
nhận ra qua một phép join với bất kỳ bảng nào chưa được che. Hãy đánh giá khả năng nhận diện dựa trên tổ
hợp các trường mà một consumer có thể join. Sau đó bỏ hoặc làm thô các quasi-identifier, hoặc thay join
key bằng một token chỉ có phạm vi trong consumer đó.

**4. Một lệnh giữ pháp lý không bao giờ kết thúc.** Một cờ `is_on_hold = true` không có người chịu
trách nhiệm, lý do hay ngày kết thúc sẽ chặn việc xóa mãi mãi. Một lệnh giữ phải ghi lại ai đặt nó, nó
bao trùm dữ liệu nào, vì sao, và khi nào phải xem xét lại.

**5. Bằng chứng mà lại giữ dữ liệu.** Một bản ghi audit về việc xóa mà lưu chính tên hoặc email đang bị
xóa thì tái tạo lại vấn đề. Hãy ghi request id, token chủ thể, version của chính sách và kết quả theo
từng bản sao, và không có dữ liệu cá nhân nào.

## Hai hạn chót, không phải một

Xóa vật lý khỏi kho lưu trữ bất biến cần thời gian: file Parquet phải được ghi lại, log phải được
compact, index phải được dựng lại, backup phải chờ hết hạn. Còn che dữ liệu khỏi việc sử dụng thì làm
được nhanh. Hãy coi đây là hai hạn chót riêng biệt:

- **Không còn truy cập được, trong vòng vài giờ:** bị đẩy khỏi cache, gỡ khỏi search, bị chặn trong các
  API phục vụ, feature lookup và các lượt xuất audience, bị lọc khỏi semantic layer.
- **Đã xóa vật lý, trong vòng vài ngày tới vài tuần:** compaction, ghi lại file (`DELETE` rồi chạy bảo
  trì trong table format, xem [table trên object storage](tables-on-object-storage.md)), dựng lại index,
  và backup hết hạn theo lịch bình thường, trong khi danh sách chặn bao phủ mọi lần restore ở giữa.

## Đóng một yêu cầu

Một yêu cầu là một state machine, không phải một cái cờ, và "xong" mang nghĩa khác nhau với từng loại
bản sao. Chỉ đóng yêu cầu khi mỗi dòng trong danh mục đều có bằng chứng của riêng nó:

| Loại bản sao | Bằng chứng đã xong |
|---|---|
| Kho phục vụ: cache, search, feature lookup, API, audience | truy vấn thăm dò cho chủ thể không trả về gì |
| Dữ liệu dẫn xuất: index, aggregate, segment, tập huấn luyện | được dựng lại hoặc xóa sạch sau yêu cầu |
| Kho bất biến: file thô, bảng lịch sử, log | được xóa trước hạn chót vật lý, hoặc key đã bị hủy |
| Mọi đường ingest: consumer, backfill, restore | chủ thể nằm trong danh sách chặn, và một đợt diễn tập restore cho thấy nó có hiệu lực |
| Công cụ bên ngoài: đồng bộ SaaS, bản sao của đối tác | hệ thống nhận đã xác nhận việc xóa |

Một bản sao chưa rõ trạng thái sẽ giữ yêu cầu ở trạng thái mở. "Lệnh đã được publish" không phải bằng
chứng cho dòng nào cả.

## Checklist review

- [ ] Handler xóa không đánh dấu yêu cầu hoàn tất khi publish; nó theo dõi từng bản sao
- [ ] Danh mục bản sao bao gồm cache, search, feature store, đồng bộ SaaS, bản xuất và log
- [ ] Một danh sách chặn bền vững, đánh key bằng token hoặc keyed hash, được kiểm tra ở mọi đường ingest
- [ ] Các lượt ghi phía sau không thể làm sống lại một chủ thể bị xóa sau khi bản ghi được ghi
- [ ] Đầu ra ẩn danh hóa được đánh giá trên các quasi-identifier có thể join, không chỉ trên các cột đã che
- [ ] "Không còn truy cập được" và "đã xóa vật lý" có hạn chót và cách kiểm tra riêng
- [ ] Lệnh giữ pháp lý có người chịu trách nhiệm, phạm vi, lý do và ngày xem xét lại
- [ ] Bằng chứng xóa không chứa dữ liệu cá nhân

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, phần P18
([collection](https://www.patreon.com/collection/2451327)). Từ bài viết: khách hàng đã bị xóa vẫn nhận
email marketing, danh mục các bản sao phía sau, phân biệt bảo mật với quyền riêng tư với vòng đời dữ
liệu, dữ liệu sống lại qua event đến muộn và backfill cùng quy tắc xóa đơn điệu và một sổ chặn, nhận
diện lại qua các join key chưa được che, phân biệt không thể truy cập về mặt logic với xóa vật lý với
các mục tiêu riêng, các pattern cho kho bất biến, lệnh giữ pháp lý không có hạn kết thúc, và chỉ đóng
một yêu cầu xóa khi có xác nhận, truy vấn thăm dò, dữ liệu dẫn xuất đã dựng lại, cơ chế chặn đang hoạt
động và một đợt diễn tập restore, với việc chặn được áp dụng ở mọi ranh giới xử lý và bằng chứng audit
không chứa dữ liệu cá nhân. Phần của repository này: ví dụ handler, bảng bằng chứng theo từng bản sao,
danh sách chặn có key, token theo phạm vi consumer, và checklist. Quy tắc xóa đơn điệu, state machine và
bản ghi đóng yêu cầu của bài viết nằm trong các hình ảnh chưa được đọc.*
