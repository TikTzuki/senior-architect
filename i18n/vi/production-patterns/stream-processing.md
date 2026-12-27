---
source_sha256: 94e624e16e7ff1a90ddd19125c4098576f350bcee1e57cfc63f0ebcfab75ad7c
---

# Stream processing

**Quy tắc: một streaming job đang chạy không có nghĩa là một streaming job đang cập nhật kịp.** Hãy đo
một stream bằng việc output của nó chậm hơn thời gian thực bao xa, định cỡ nó để hồi phục được sau một
backlog, và gắn nhãn tạm thời hay chốt cho mọi con số nó phát ra.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) ·
[ngữ nghĩa analytics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) · [data contract](data-contracts.md) ·
**stream processing** (trang này) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

Bảo đảm phân phối, handler có idempotency và outbox nằm ở
[ngữ nghĩa phân phối message](message-delivery-semantics.md); bài học này coi như đã có sẵn những thứ đó.

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Stream hỏng thế nào trong khi trông vẫn khỏe](#how-streams-fail-while-looking-healthy)
- [Dư địa hồi phục là một đầu vào khi định cỡ](#recovery-headroom-is-a-sizing-input)
- [Con số tạm thời và con số chốt](#provisional-and-final-figures)
- [Có thật sự cần streaming không](#is-streaming-needed-at-all)
- [Checklist review](#review-checklist)

## Anti-pattern

```yaml
# alerting for the card-risk stream
- alert: RiskJobDown
  expr: up{job="risk-features"} == 0
- alert: RiskJobErrors
  expr: rate(risk_features_errors_total[5m]) > 0
# nothing on how old the features are
```

```java
// features computed per 5-minute window, keyed by card
stream.keyBy(Txn::cardId)
      .window(TumblingProcessingTimeWindows.of(Duration.ofMinutes(5)))   // processing time
      .aggregate(new SpendAggregator());                                // state kept forever
```

Mọi panel đều xanh trong khi model đang chấm điểm một thẻ dựa trên hành vi của hai mươi phút trước.

## Vì sao môi trường dev che giấu lỗi này

- **Input không bao giờ vượt capacity.** Bản replay local chạy ở một tốc độ cố định, thoải mái.
- **Event đến đúng thứ tự và đúng giờ.** Không có điện thoại kết nối lại sau một giờ offline, không có
  retry, không có backfill.
- **Job chỉ chạy vài phút.** Keyed state không bao giờ có thời gian để phình ra, và không checkpoint nào
  lớn.
- **Không có gì khởi động lại.** Việc hồi phục từ một checkpoint, và các side effect bị phát lại sau đó,
  không bao giờ được chạy thử.

## Stream hỏng thế nào trong khi trông vẫn khỏe

**1. Bị tụt lại phía sau không phải là lỗi.** Khi lượng đến vượt throughput, backlog tăng đều đặn. CPU
vẫn nằm dưới ngưỡng, không có exception nào, và liveness check vẫn qua. Một consumer xử lý 5.000 event/s
trong khi có 6.000 đổ đến sẽ tụt lại một phần sáu thời gian thực: sau hai giờ, output của nó mô tả thế
giới của hai mươi phút trước. Hãy alert theo **event-time lag**, tức là thời điểm hiện tại trừ đi event
time của record mới nhất đã xử lý, tính theo từng partition, so với một ngân sách độ tươi được nêu rõ.
Riêng số lượng record thì không cho biết output cũ đến mức nào.

**2. Window chạy theo nhầm đồng hồ.** Một window theo processing time đặt event vào ô thời gian lúc nó
*đến nơi*: một khoản thanh toán thực hiện lúc 10:00 và được giao tới lúc 10:07 sẽ bị tính vào 10:07. Sau
một backlog hoặc một lần replay, cả mấy giờ lịch sử bị dồn vào những phút mà chúng được xử lý lại.
Window nghiệp vụ dùng event time, kèm một watermark nói rõ dữ liệu được phép đến muộn bao lâu.

**3. Dữ liệu muộn sau khi window đóng bị bỏ đi trong im lặng.** Khi watermark đã đi qua, hầu hết các
engine mặc định loại bỏ record đến muộn. Hãy quyết định tường minh một event được phép đến muộn bao lâu
mà vẫn được tính. Đưa mọi thứ muộn hơn mức đó ra một side output, đếm nó, và sửa lại window bị ảnh hưởng,
dưới dạng một bản cập nhật hoặc một bút toán điều chỉnh, đồng thời cho phía hạ nguồn biết là cách nào.

**4. Thứ tự chỉ được bảo đảm trong từng partition.** Một log sắp thứ tự các record bên trong một
partition, không phải trên cả topic. Nếu key là `customer_id` nhưng thứ tự mà logic cần là theo
`payment_id`, các event về một khoản thanh toán vẫn có thể xen lẫn với các event khác; nếu ngược lại,
một khách hàng nóng sẽ ghim chặt một partition. Hãy chọn key theo phạm vi mà thứ tự có ý nghĩa, và xử lý
những trường hợp thứ tự vẫn bị vi phạm.

**5. Keyed state phình ra không giới hạn.** State theo key mà không có hạn hết hiệu lực sẽ giữ lại mọi
thẻ, session hay thiết bị từng thấy. Checkpoint lớn dần, I/O của checkpoint tăng vọt lúc cao điểm, việc
hồi phục chậm lại, và cuối cùng thì hết bộ nhớ. Mọi keyed state đều có TTL gắn với logic đọc nó.

**6. Exactly-once dừng lại ở rìa của engine.** Exactly-once ở mức engine bao gồm state của chính nó và
các sink tham gia vào transaction của nó. Sau khi khôi phục từ checkpoint, các record được xử lý lại, và
mọi lời gọi đã rời khỏi engine, như khóa một thẻ, gửi một thông báo hay ghi vào sổ cái, sẽ xảy ra hai
lần. Hãy cho mỗi tác động ra bên ngoài một key được suy ra từ input
(`decision_id = hash(event_id, rule_version)`) và một bản ghi tác động được kiểm tra trước khi hành động;
xem [ngữ nghĩa phân phối message](message-delivery-semantics.md#why-exactly-once-is-a-myth).

## Dư địa hồi phục là một đầu vào khi định cỡ

Một stream không được định cỡ cho tải bình thường; nó được định cỡ để bắt kịp sau sự cố tệ nhất dự kiến.

```
backlog          = (arrival − degraded throughput) × incident duration
catch-up time    = backlog ÷ (recovered throughput − arrival)
```

Với 6.000 event/s đổ đến và throughput giảm còn 4.500 trong một giờ, backlog là 5,4 triệu event. Hồi
phục ở mức 7.500/s thì việc bắt kịp mất thêm một giờ, trong suốt thời gian đó output vẫn cũ. Nếu chỉ cấp
6.600/s, tức dư 10%, thì mất hai tiếng rưỡi. Và nếu lượng đến lại lên đỉnh trước lúc đó, nó sẽ không bao
giờ bắt kịp. Hãy ghi vào thiết kế sự cố mà bạn định cỡ theo, cùng thời gian bắt kịp tương ứng. Hãy điều
tiết tốc độ bắt kịp theo các sink và nguồn mà nó chạm tới; xem
[replay event](event-replay-and-projection-rebuild.md).

## Con số tạm thời và con số chốt

Một đường nhanh và một đường batch đã hiệu chỉnh cùng sinh ra một metric mà không có nhãn thì sẽ cho ra
hai con số mâu thuẫn nhau, và không có cách nào biết nên dùng con số nào. Mọi con số được phát ra đều
mang trạng thái của nó:

| Trạng thái | Ý nghĩa | Ai được phép hành động dựa trên nó |
|---|---|---|
| provisional | tính từ những gì đã đến; dữ liệu muộn vẫn có thể làm nó thay đổi | các hành động tự động có giới hạn, đảo ngược được |
| final | window đã đóng, dữ liệu muộn đã được áp dụng, đã đối soát với nguồn | tài chính, báo cáo, các hành động không thể đảo ngược |
| stale | event-time lag vượt ngân sách độ tươi | không ai được tự động hành động: chuyển về một quy tắc thận trọng hoặc review thủ công |

Consumer đọc trạng thái, không đọc timestamp, và những luồng code cần con số chốt sẽ từ chối mọi thứ
khác. Một rule rủi ro thấy `stale` nên nghiêng về phía thận trọng, chứ không tiếp tục dùng feature cũ
như thể chúng vẫn là hiện tại.

## Có thật sự cần streaming không

Streaming giữ cho việc tính toán, state và sự cố chạy liên tục không ngừng. Batch trên một input có giới
hạn cho bạn khả năng kiểm tra tính đầy đủ, xử lý lại đơn giản, chi phí dự đoán được, và sự cố gói gọn
trong một lần chạy. Lý do để dùng streaming là có một quyết định thực sự được đưa ra trong khung latency
của dữ liệu, thường là một quyết định tự động. Một báo cáo được đọc mỗi sáng một lần chẳng được lợi gì
từ latency tính bằng giây. Hãy hỏi đâu là latency chậm nhất mà vẫn đáp ứng được khung thời gian của
quyết định, và chỉ trả tiền cho streaming khi cần nhanh hơn mức đó.

## Checklist review

- [ ] Event-time lag theo từng partition có alert so với một ngân sách độ tươi được nêu rõ
- [ ] Window nghiệp vụ dùng event time với watermark và mức trễ cho phép tường minh
- [ ] Record muộn quá watermark đi vào một side output có đếm, kèm đường sửa lại
- [ ] Partition key khớp với phạm vi mà thứ tự có ý nghĩa
- [ ] Mọi keyed state đều có TTL
- [ ] Side effect ra bên ngoài mang một key tất định và được ghi lại trước hoặc cùng lúc với hành động
- [ ] Capacity đủ để bắt kịp sau một sự cố được nêu rõ trong một khoảng thời gian được nêu rõ
- [ ] Con số được phát ra mang trạng thái provisional / final / stale; tài chính chỉ đọc final
- [ ] Một input stale khiến các quyết định tự động thận trọng hơn
- [ ] Khung thời gian quyết định biện minh cho việc dùng streaming được ghi lại

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, phần P13
([collection](https://www.patreon.com/collection/2451327)). Từ bài viết đó: latency của dữ liệu so với
latency của quyết định và latency của hành động, stream lặng lẽ tụt lại phía sau trong một đợt cao điểm
khuyến mãi, event time so với processing time và những quyết định mà dữ liệu muộn buộc phải đưa ra, thứ
tự theo từng partition, giới hạn của exactly-once ở mức engine đối với tác động ra bên ngoài cùng với sổ
ghi tác động, sự phình to của state store và áp lực lên checkpoint, mô hình lai nhanh/đúng với các trạng
thái dữ liệu được gắn nhãn, ý tưởng ngân sách hồi phục, và việc chọn latency chậm nhất mà vẫn đáp ứng khung
thời gian của quyết định. Của repository này: anti-pattern về alerting và windowing, các con số và phép
tính lag, TTL cho state, key quyết định tất định, bảng trạng thái và ai được hành động theo từng trạng
thái, và checklist. Công thức hồi phục của bài viết nằm trong một hình ảnh chưa được đọc.*
