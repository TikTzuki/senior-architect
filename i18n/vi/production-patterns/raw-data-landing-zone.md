---
source_sha256: b0c5ca4dfd8610c5893ed50c022ebe9fe7f5c63cb3a9f65e775b0a88923672ee
---

# Vùng landing dữ liệu thô

**Quy tắc: quyết định theo từng field xem cái gì được phép đi qua ranh giới analytics, và giữ cho những
gì đã đi qua có thể replay được.** Đổ hết mọi thứ vào sẽ phát tán secret và dữ liệu cá nhân tới mọi
analyst và mọi bản backup; chỉ đổ vào dữ liệu đã tổng hợp thì vứt bỏ chính bằng chứng bạn cần khi một
định nghĩa thay đổi.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) ·
[ngữ nghĩa analytics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · **vùng landing dữ liệu thô** (trang này) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Hai kiểu hỏng ngược chiều nhau](#two-opposite-failures)
- [Đặt từng phép biến đổi vào đúng chỗ](#placing-each-transformation)
- [Điều gì làm cho dữ liệu đã landing có thể replay](#what-makes-landed-data-replayable)
- [Checklist review](#review-checklist)

## Anti-pattern

```python
# "ELT: load everything, model later"
for event in source.read_changes():
    raw_bucket.put(f"payments/{event.id}.json", json.dumps(event.payload))  # whole payload
# granted: role analytics_read → raw_bucket/*   (40 people, 3 BI tools, 1 notebook cluster)
```

Payload chứa bất cứ thứ gì service tạo ra nó đã nhét vào: email khách hàng, địa chỉ IP, fingerprint của
thẻ, và rồi một ngày nào đó là API secret của nhà cung cấp mà một developer đã lỡ log vào một field
metadata. Giờ thì tất cả đều đọc được bởi bất kỳ ai có quyền analytics, bị sao chép vào backup, vào cache
kết quả query và vào các bản extract.

Phiên bản ngược lại cũng phổ biến không kém: biến đổi ngay trên đường truyền thành số liệu tổng hợp theo
ngày, chỉ load phần tổng hợp đó, rồi xóa các row gốc cho đỡ tốn dung lượng.

## Vì sao môi trường dev che giấu lỗi này

- **Fixture không chứa secret hay dữ liệu cá nhân thật**, nên không thấy thứ gì nhạy cảm đang chảy qua.
- **Chỉ một kỹ sư có quyền truy cập**, nên câu hỏi "ai đọc được vùng raw" chưa bao giờ được đặt ra.
- **Định nghĩa chưa thay đổi lần nào.** Chưa ai yêu cầu tính lại số liệu năm ngoái theo quy tắc mới, nên
  chẳng ai thấy thiếu lịch sử ở mức từng dòng.
- **Không có gì bị sai định dạng.** Event nào trong test cũng parse được, nên không ai quyết định số phận
  của cái event không parse được.

## Hai kiểu hỏng ngược chiều nhau

**Landing quá nhiều.** Mọi thứ đi qua ranh giới đều thừa hưởng mô hình phân quyền của nền tảng
analytics, vốn được thiết kế để rộng rãi, và số lượng bản sao của nó, vốn tăng lên lặng lẽ. Một secret bị
lộ ở đó không thể "xóa ngược lại": nó đã bị đọc, bị cache và bị backup, và cách sửa duy nhất là rotate
nó. Dữ liệu cá nhân được landing nguyên dạng mở rộng phạm vi của mọi yêu cầu xóa dữ liệu ra cả data lake,
các bản backup của nó và mọi bản extract tạo ra từ nó; xem
[data-retention-and-history](data-retention-and-history.md).

**Landing quá ít.** Chỉ giữ kết quả đã tổng hợp sẵn khiến định nghĩa đầu tiên trở thành vĩnh viễn. Khi
bộ phận tài chính thay đổi cách tính refund, khi một metric mới cần một field đã bị bỏ đi, hay khi kiểm
toán viên hỏi những giao dịch nằm sau một con số tổng, thì chẳng còn gì để tính lại. Khoản tiết kiệm dung
lượng hôm nay sẽ phải trả về sau bằng những con số không giải thích được và cũng không sửa được.

## Đặt từng phép biến đổi vào đúng chỗ

Với mỗi phép biến đổi, hãy hỏi: tác hại nằm ở việc dữ liệu *tồn tại* ở downstream, hay ở việc dữ liệu bị
*diễn giải* sai ở downstream?

- **Tác hại do tồn tại: biến đổi trước ranh giới.** Secret và thông tin đăng nhập bị loại bỏ. Định danh
  cá nhân mà analyst chỉ cần để join thì được thay bằng token. Payload quá lớn tới mức không đáng chuyển
  đi thì được cắt gọn. Việc này chạy trong vùng tin cậy của source, trước khi bất cứ thứ gì được ghi ra
  bên ngoài.
- **Tác hại do diễn giải: biến đổi sau khi landing.** Khử trùng lặp, join giữa các source, quy đổi tiền
  tệ và business metric đều thay đổi khi hiểu biết thay đổi. Chúng thuộc về nơi có thể chạy lại từ dữ
  liệu đã landing.
- **Công việc nặng có thể làm warehouse cạn tài nguyên** thì có thể chạy trên một engine riêng trước
  khi load; đó là quyết định về chi phí và cô lập, không phải về tính đúng đắn.

Hai chi tiết quyết định ranh giới có thực sự giữ được hay không:

- **Allowlist, không phải denylist.** Trích xuất một danh sách field tường minh. Một bộ lọc loại bỏ các
  key nhạy cảm đã biết sẽ để lọt field nhạy cảm tiếp theo mà ai đó thêm vào payload.
- **Token hóa bằng hàm có khóa.** Hash trơn của một email có thể bị đảo ngược bằng cách hash thử các
  email ứng viên. Hãy dùng HMAC có khóa (hoặc một token vault) để token join được nhất quán nhưng không
  thể đảo ngược nếu không có khóa, và khóa thì nằm lại trong vùng của source.

## Điều gì làm cho dữ liệu đã landing có thể replay

Dữ liệu thô chỉ xứng đáng với chỗ lưu trữ của nó khi một pipeline có thể dựng lại output từ nó và chứng
minh được kết quả. Điều đó đòi hỏi, với mỗi batch đã landing:

- **Vị trí trong source và thời điểm load của nó**, để lần dựng lại biết chính xác nó bao phủ những gì
- **Tính bất biến hoặc version tường minh**, để lần dựng lại đọc đúng những gì lần chạy gốc đã đọc
- **Schema đúng như lúc landing**, vì schema của source chắc chắn sẽ đổi khác về sau
- **Số đếm và checksum**, để phát hiện được một batch mới ghi được một phần
- **Một owner, một mục đích và một thời hạn lưu giữ**, hết hạn thì xóa, không giữ lại theo thói quen
- **Quyền truy cập có hạn dùng.** Quyền tạm thời vào các vùng nhạy cảm, cấp cho một cuộc điều tra hay cho
  một nhà thầu, phải có ngày kết thúc và được thu hồi tự động; một role dùng chung không có hạn chính là
  cách quyền đọc dữ liệu cá nhân tồn tại lâu hơn cả lý do nó được cấp

**Cách ly mà không mất số đếm.** Bản ghi sai định dạng không nên làm sập pipeline mà cũng không được biến
mất. Hãy chuyển chúng vào vùng quarantine kèm lý do, và bắt buộc phép cân bằng
`input = accepted + quarantined` trên từng batch. Một batch mà các con số đó không khớp là đã mất dữ
liệu, bất kể trạng thái của nó báo gì. Hãy alert theo *tỉ lệ* quarantine, vì một thay đổi schema ở
upstream sẽ hiện ra dưới dạng một bước nhảy đột ngột.

**Replay với input được ghim cố định.** Một lần tính lại chỉ so sánh được với lần gốc khi nó dùng cùng
input: các partition đã landing, version của code biến đổi, và version của mọi dữ liệu tham chiếu như tỉ
giá hay bảng thuế, những thứ vẫn thay đổi sau sự việc. Hãy ghi kết quả bên cạnh dữ liệu đang chạy, đối
soát, rồi chuyển consumer sang một cách nguyên tử, như mô tả trong
[event-replay-and-projection-rebuild](event-replay-and-projection-rebuild.md). Replay đè trực tiếp lên
các bảng đang chạy sẽ cho người đọc thấy một mớ trộn lẫn logic cũ và mới, và nhân đôi row nếu nó thất bại
giữa chừng.

## Checklist review

- [ ] Luồng trích xuất chọn ra một allowlist field tường minh; không có gì được landing dạng "nguyên payload"
- [ ] Secret và thông tin đăng nhập bị loại bỏ trước khi dữ liệu rời vùng tin cậy của source
- [ ] Định danh cá nhân cần cho join được token hóa bằng hàm có khóa hoặc vault
- [ ] Dữ liệu mức từng dòng được giữ lại (có quản trị) thay vì chỉ có số liệu tổng hợp, khi định nghĩa có thể thay đổi
- [ ] Batch đã landing ghi lại vị trí trong source, thời điểm load, version schema, số đếm và checksum
- [ ] Vùng raw có owner, mục đích, quyền truy cập tối thiểu và thời hạn lưu giữ được thực thi
- [ ] Mọi quyền tạm thời vào dữ liệu nhạy cảm đều có ngày hết hạn và bị thu hồi tự động
- [ ] Bản ghi sai định dạng vào quarantine kèm lý do; `input = accepted + quarantined` được kiểm tra
- [ ] Replay ghim cố định partition dữ liệu, version code và version dữ liệu tham chiếu
- [ ] Replay ghi bên cạnh dữ liệu đang chạy và chuyển đổi nguyên tử sau khi đối soát

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, các phần
P5 và P10 ([collection](https://www.patreon.com/collection/2451327)). Lấy từ các bài viết: secret của nhà
cung cấp bị lộ trong một vùng raw kiểu "load hết mọi thứ", sự mất tín hiệu theo chiều ngược lại khi tổng
hợp rồi xóa dữ liệu thô, việc quyết định chỗ đặt theo từng phép biến đổi, loại bỏ secret và token hóa PII
trước khi load, quarantine với phép cân bằng số đếm, các thuộc tính của dữ liệu thô có quản trị, và
replay từ input được ghim vào một shadow partition rồi chuyển đổi nguyên tử (P5), cùng quyền truy cập tạm
thời tồn tại lâu hơn mục đích của nó (P10). Của repository này: phép thử tồn tại hay diễn giải, trích
xuất theo allowlist, token hóa có khóa, version của dữ liệu tham chiếu như một input của replay, và
checklist.*
