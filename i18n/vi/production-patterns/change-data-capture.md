---
source_sha256: 18b8f88bdf726fa7c15f7882938eb7a553751441792c97a2d0078e1616a6e80f
---

# Change Data Capture

**Quy tắc: change capture cho bạn biết *rằng* một row đã đổi và theo thứ tự commit nào, nhưng không
bao giờ cho biết *vì sao*, và chỉ trong khoảng thời gian source còn giữ log của nó.** Polling theo
timestamp thậm chí không bảo đảm được vế đầu; capture dựa trên log bảo đảm được, với cái giá là một
log mà phải có người liên tục đọc cho cạn.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) ·
[ngữ nghĩa analytics](analytics-semantics.md) ·
**change data capture** (trang này) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Polling theo timestamp làm mất row ở đâu](#where-timestamp-polling-loses-rows)
- [Capture dựa trên log và các failure mode riêng của nó](#log-based-capture-and-its-own-failure-modes)
- [Một thay đổi trên row không phải là một business event](#a-row-change-is-not-a-business-event)
- ["Connector đang chạy" không có nghĩa là khỏe](#connector-running-is-not-health)
- [Checklist review](#review-checklist)

## Anti-pattern

```sql
-- every minute
SELECT * FROM orders
WHERE updated_at > :cursor
ORDER BY updated_at
LIMIT 10000;
-- cursor := max(updated_at) in batch; save cursor; then write batch to the warehouse
```

Trông nó có vẻ tăng dần, rẻ và đầy đủ. Nó chẳng đạt được điều nào trong ba điều đó khi bảng đã lớn,
có nhiều writer chạy đồng thời, và thỉnh thoảng đích ghi bị lỗi.

## Vì sao môi trường dev che giấu lỗi này

- **Chỉ một writer, transaction ngắn.** Ở máy local, `updated_at` của một row và lúc nó commit chỉ cách
  nhau vài micro giây, nên cursor đặt trên timestamp không bao giờ vượt qua một row chưa commit.
- **Fixture không có hard delete nào**, nên chẳng ai để ý rằng một câu `SELECT` không thể trả về row
  đã không còn tồn tại.
- **Consumer không bao giờ ngừng lâu.** Retention của log, độ trễ của slot và việc phải snapshot lại chỉ
  lộ ra khi một consumer dừng hàng giờ trên một primary đang bận.
- **Mọi thay đổi đều do ứng dụng tạo ra.** Câu `UPDATE` thủ công mà một operator chạy trong lúc xử lý
  sự cố, và những gì downstream làm với nó, không bao giờ có trong test.

## Polling theo timestamp làm mất row ở đâu

**1. Transaction commit sau lưng cursor.** Trong PostgreSQL, `now()` và `DEFAULT now()` trả về thời điểm
*bắt đầu transaction*, không phải thời điểm commit. Một transaction bắt đầu lúc 09:59:58 và commit lúc
10:00:05 sẽ ghi các row mang dấu 09:59:58. Lần poll lúc 10:00:00 chưa thể thấy chúng, dời cursor lên
10:00:00, và mọi lần poll sau đó đều lọc bỏ chúng. Các row này mất vĩnh viễn mà không có dấu hiệu gì.
Transaction ghi dài nhất của bạn càng dài thì khoảng hở càng rộng. Nếu buộc phải poll, hãy để cursor đi
chậm hơn thời gian hiện tại một khoảng lớn hơn transaction dài nhất mà bạn cho phép, và khử trùng lặp
phần chồng lấn bị đọc lại.

**2. Giá trị bằng nhau ở ranh giới batch.** Một lệnh update hàng loạt gắn cùng một timestamp cho hàng
nghìn row. Với `LIMIT`, một batch có thể kết thúc giữa chừng một nhóm giá trị bằng nhau, và `> :cursor`
khi đó bỏ qua phần còn lại. Hãy phân trang trên key ghép, `(updated_at, id) > (:ts, :id)`, đừng bao giờ
chỉ dựa vào timestamp.

**3. Lưu cursor trước khi ghi.** Lưu cursor rồi mới ghi batch nghĩa là một lần ghi thất bại sẽ bỏ qua
batch đó mãi mãi. Chỉ dời cursor sau khi lần ghi vào đích đã commit, tốt nhất là trong cùng transaction
với lần ghi, và làm cho lần ghi idempotent để việc đọc lại không gây hại.

**4. Delete thì không nhìn thấy được.** Một row bị hard delete đơn giản là vắng mặt trong lần poll kế
tiếp, nên bản sao giữ nó mãi mãi. Polling buộc phải dùng soft delete ở source hoặc đối soát toàn bộ ở
đích; xem [analytics-pipeline-correctness](analytics-pipeline-correctness.md).

**5. Việc poll là tải đè lên primary.** Một chu kỳ ngắn trên bảng lớn nghĩa là mỗi phút một lần index
scan tranh tài nguyên với các transaction; xem
[analytics-on-production-database](analytics-on-production-database.md).

## Capture dựa trên log và các failure mode riêng của nó

CDC dựa trên log (logical decoding của PostgreSQL, binlog dạng row của MySQL, change log của SQL Server
và Oracle, thường được đọc bởi một connector như Debezium) đọc write-ahead log thay vì query các bảng.
Mỗi thay đổi mang theo một vị trí trong source (LSN, hoặc file binlog và offset), đến theo thứ tự
commit, và có cả delete. Để phát ra giá trị *trước đó* của các cột không phải key, PostgreSQL cần
`REPLICA IDENTITY FULL` trên bảng và MySQL cần `binlog_row_image = FULL`; thiếu chúng thì ảnh "before"
chỉ có một phần.

Cách này giải quyết các vấn đề về tính đúng đắn của polling, và mang tới những vấn đề mới:

**1. Mối nối giữa snapshot và stream.** Một pipeline mới trước hết sao chép các row hiện có, rồi theo
dõi log từ vị trí mà lần sao chép bắt đầu. Những row thay đổi trong lúc một snapshot kéo dài nhiều giờ
đang chạy sẽ đến hai lần, mỗi phía một lần, và có thể sai thứ tự. Đích phải áp dụng theo key và vị trí
trong source, để một row từ snapshot không bao giờ ghi đè lên một thay đổi mới hơn đến từ stream.

**2. Consumer dừng làm đầy đĩa của primary.** Một replication slot của PostgreSQL giữ lại mọi segment
WAL mà consumer của nó chưa xác nhận. Một consumer ngừng suốt cuối tuần trên một database bận rộn khiến
WAL cứ phình ra cho tới khi primary hết đĩa, và cách chữa cháy thường gặp, drop slot, sẽ vứt bỏ vị trí
và buộc phải snapshot lại toàn bộ. Hãy đặt trần bằng `max_slot_wal_keep_size` (PostgreSQL 13+), thứ sẽ
vô hiệu hóa slot thay vì làm sập database, và alert theo độ trễ của slot tính bằng byte từ rất lâu trước
khi chạm trần. MySQL hỏng theo hướng ngược lại: việc hết hạn binlog xóa mất những thay đổi mà connector
chưa đọc, và connector phải snapshot lại.

**3. Gửi lại sau khi khởi động lại.** Connector xác nhận vị trí của mình theo chu kỳ, không phải theo
từng event, nên một lần restart sẽ phát lại mọi thứ kể từ lần xác nhận gần nhất. Mọi consumer phải
idempotent theo vị trí trong source hoặc theo business key; xem
[message-delivery-semantics](message-delivery-semantics.md).

**4. Failover làm mất slot.** Trước PostgreSQL 17, logical slot chỉ tồn tại trên primary. Sau một lần
failover, primary mới không có slot, và những thay đổi được ghi giữa vị trí xác nhận cuối cùng và lúc
promote sẽ không được capture. Hãy lên kế hoạch cho việc này một cách tường minh: dùng failover slot được
đồng bộ ở nơi có hỗ trợ, hoặc một quy trình snapshot lại có tài liệu sau khi promote.

**5. DDL ở source tới tay consumer mà không báo trước.** Một cột bị đổi tên hay một giá trị enum mới đi
qua log y như mọi thay đổi khác. Consumer hoặc vỡ, hoặc tệ hơn, âm thầm bỏ mất cột đó. Hãy coi các bảng
được capture là một contract đã công bố; xem [api-contracts](api-contracts.md).

## Một thay đổi trên row không phải là một business event

Một thay đổi được capture cho biết `status` đã chuyển từ `PENDING` sang `COMPLETED` trên order 1001. Nó
không thể cho biết đó là một khoản thanh toán đã được capture hay một operator đã sửa tay một bản ghi bị
kẹt. Một consumer phía downstream gửi biên nhận cho mỗi row `COMPLETED` sẽ email cho khách về số tiền họ
chưa từng trả, vì CDC không phân biệt được ý định với việc sửa dữ liệu.

- **Dùng CDC để cấp dữ liệu cho analytics và search thì ổn.** Những consumer đó cần trạng thái, không cần
  ý định.
- **Kích hoạt workflow từ thay đổi trên bảng thì không ổn.** Hãy phát ý định ra một cách tường minh, dưới
  dạng domain event do ứng dụng ghi, thường là qua một bảng outbox trong cùng transaction.
- **Hai cách này kết hợp rất tốt.** CDC trên bảng *outbox* chuyển đi các event do ứng dụng tạo ra, với
  thứ tự dựa trên log và không cần polling; xem [message-delivery-semantics](message-delivery-semantics.md)
  và [event-sourcing-and-cqrs](event-sourcing-and-cqrs.md).

## "Connector đang chạy" không có nghĩa là khỏe

Một connector có thể báo `RUNNING` trong khi slot của nó đã chậm hàng giờ và đĩa của primary đang đầy
dần. Hãy đo pipeline, đừng đo process:

```sql
-- PostgreSQL: bytes of WAL each slot is holding back
SELECT slot_name, active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS retained
FROM pg_replication_slots;
```

- **Lượng log bị giữ lại trên mỗi slot**, tính bằng byte, so với dung lượng đĩa còn trống và trần
  retention
- **Độ trễ end-to-end** tính theo thời gian, từ lúc commit ở source tới lúc được áp dụng ở đích
- **Vị trí đã áp dụng ở đích**, để consumer biết dữ liệu phản ánh vị trí nào trong source
- **Đối soát tại một vị trí**: số row và tổng tiền ở đích khớp với source tính tại cùng một vị trí, đó
  là bằng chứng duy nhất cho thấy không có gì bị mất hay bị nhân đôi

## Checklist review

- [ ] Không có luồng trích xuất tăng dần nào phân trang chỉ theo timestamp; giá trị bằng nhau được phân định bằng một unique key
- [ ] Mọi cursor theo timestamp đều đi chậm hơn "now" một khoảng lớn hơn transaction ghi dài nhất, có khử trùng lặp
- [ ] Cursor hoặc offset chỉ được dời sau khi lần ghi vào đích đã commit
- [ ] Delete được capture (dựa trên log, tombstone hoặc soft delete), không bị bỏ sót âm thầm
- [ ] Snapshot kết hợp stream áp dụng theo key và vị trí trong source; bản cũ không bao giờ ghi đè bản mới
- [ ] Replication slot có trần WAL và alert về độ trễ; retention của binlog MySQL dài hơn thời gian
      consumer ngừng lâu nhất có thể chấp nhận
- [ ] Consumer idempotent theo vị trí trong source hoặc theo business key
- [ ] Hành vi của logical slot khi failover được thiết kế trước, không phải đến lúc xảy ra mới phát hiện
- [ ] Workflow được kích hoạt bởi event do ứng dụng tạo ra (outbox), không phải bởi thay đổi thô trên row
- [ ] Giám sát bao gồm số byte log bị giữ lại, độ trễ, vị trí đã áp dụng và đối soát, chứ không chỉ
      trạng thái connector

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, phần P3
([collection](https://www.patreon.com/collection/2451327)). Lấy từ bài viết: khoảng hở do ghi chưa
commit khi polling theo `updated_at`, cursor ghép, lỗi lưu cursor trước khi ghi và lỗi hard delete, phần
chồng lấn giữa snapshot và stream, replication slot làm đầy đĩa của primary và việc buộc phải snapshot
lại, gửi lại sau restart, ví dụ sửa tay cho thấy thay đổi trên row không mang ý định, và việc giám sát
vị trí, độ trễ cùng dung lượng còn lại cho log. Của repository này: nguyên nhân gốc là timestamp lúc bắt
đầu transaction và cursor đi chậm, các thiết lập cho ảnh before, trường hợp ngược lại khi binlog MySQL
hết hạn, mất slot khi failover, DDL ở source như một contract, CDC trên outbox, câu query cho slot, và
checklist.*
