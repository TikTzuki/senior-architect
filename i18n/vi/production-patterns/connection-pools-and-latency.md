---
source_sha256: ef3f35f7a6f5661e4bdd3e723a7c5c126599ec79060dcb0f0d02f98c15bf3976
---

# Connection pool

**Quy tắc: database không scale theo số connection.** Định cỡ pool theo số việc database có thể chạy
song song, không theo mức đồng thời của request, và chỉ giữ connection cho việc của database.

Thuộc nhóm storage: [storage engine](storage-engines.md) ·
[index & query plan](indexes-and-query-plans.md) · [replication & sharding](replication-and-sharding.md) · [bố trí replica & quorum](replica-placement-and-quorums.md) ·
[session consistency](session-consistency.md) · **connection pool** (trang này) ·
[round trip của query](query-round-trips.md)

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Connection không miễn phí](#connections-are-not-free)
- [Pool càng lớn càng tệ](#bigger-pools-make-it-worse)
- [Định cỡ pool](#sizing-a-pool)
- [Cạn pool là một chuỗi sụp đổ dây chuyền](#pool-exhaustion-is-a-cascade)
- [Checklist review](#review-checklist)

## Anti-pattern

```python
# "Traffic doubled, so double the pool."
POOL_SIZE = 500          # across 20 app instances = 10,000 connections
```

Một database chỉ chạy hữu ích vài chục query cùng lúc. Những connection còn lại không thêm throughput;
chúng chỉ dời hàng đợi từ pool vào trong database, nơi nó tốn bộ nhớ và tranh chấp.

## Vì sao môi trường dev che giấu lỗi này

Một người dùng nghĩa là một connection và không có hàng đợi. Pool không bao giờ bị bão hòa, nên kích
thước của nó không quan trọng và con số nào cũng chạy được.

## Connection không miễn phí

Góc nhìn từ phía thread của cùng ràng buộc này nằm ở
[server-concurrency-model](server-concurrency-model.md): một thread trong pool bị chặn chờ I/O và một
connection trong pool bị giữ mở là cùng một kiểu cạn kiệt tài nguyên.

Một connection tới database không phải là một handle rẻ tiền. Trong PostgreSQL nó là một **process**
của hệ điều hành; trong MySQL là một thread. Mỗi cái mang theo vài megabyte bộ nhớ riêng, và cái nào
cũng tham gia vào việc sổ sách nội bộ — bảng lock, khả năng nhìn thấy của snapshot, và lập lịch.

> Database không scale theo số lượng connection.

Quá một con số vừa phải, throughput *giảm* khi connection tăng: cùng số CPU giờ phải chuyển ngữ cảnh
giữa nhiều worker hơn hẳn, tranh nhau các latch nội bộ, và làm cache rối loạn. Database dành thời gian
để điều phối thay vì để thực thi.

Đó là lý do **pool** tồn tại — mượn rồi trả một tập nhỏ connection sống lâu thay vì tạo rồi hủy chúng.
Thiết lập connection (TCP, TLS, xác thực, trạng thái session) tốn vài mili giây, đáng kể khi bản thân
query chỉ tốn một.

## Pool càng lớn càng tệ

Kết quả ngược trực giác quan trọng nhất khi review: **với database bị giới hạn bởi CPU, pool nhỏ hơn
thường nhanh hơn.**

Với 8 core, 8 query đồng thời đã dùng hết máy. 500 query đồng thời không chạy nhanh hơn 60 lần — chúng
làm cùng tổng khối lượng việc nhưng với lượng chuyển ngữ cảnh, tranh chấp lock và áp lực bộ nhớ gấp 60
lần, và từng query riêng lẻ đều chậm đi. Throughput chững lại rồi giảm, trong khi độ trễ tăng trên toàn
bộ.

Xếp hàng trong pool không phải là kẻ thù. **Một hàng đợi ngắn trước một database khỏe mạnh tốt hơn một
hàng đợi dài bên trong một database đang ốm**, vì một database bão hòa làm chậm mọi query, kể cả những
query đang chạy dở.

## Định cỡ pool

Bắt đầu từ năng lực của database, không phải từ mức đồng thời của ứng dụng:

```
pool_size  ≈  (core_count × 2) + effective_spindle_count
```

Với một server 8 core điển hình chạy SSD, con số rơi vào khoảng 16–20 — thấp hơn nhiều so với mức phần
lớn các team cấu hình. Rồi nhớ rằng pool là **theo từng instance**: 20 instance ứng dụng × 20 connection
= 400 connection tới database, phải nằm dưới `max_connections` và còn dư cho các session quản trị và
replication.

- **Dùng một connection proxy** (PgBouncer, ProxySQL, RDS Proxy) khi nhiều instance hoặc serverless
  function phải dùng chung một pool nhỏ phía server. Pooling ở chế độ transaction ghép được nhiều client
  hơn hẳn lên ít connection — với lưu ý rằng trạng thái session, prepared statement và advisory lock sẽ
  hành xử khác đi.
- **Tách pool theo workload.** Cho báo cáo và background job một pool nhỏ riêng để một query phân tích
  chậm không bỏ đói traffic request — xem
  [circuit-breakers-and-bulkheads](circuit-breakers-and-bulkheads.md).
- **Đặt timeout khi lấy connection.** Thất bại nhanh khi pool cạn tốt hơn để mọi request treo.

## Cạn pool là một chuỗi sụp đổ dây chuyền

Sự cố không bao giờ chỉ gói gọn trong thứ đang chậm:

```
one slow query (or a lock wait, or a transaction holding a connection across an HTTP call)
      ↓ connections held longer than usual
pool exhausted
      ↓ every request waits to acquire, including trivial ones
health check can't get a connection  →  instance marked unhealthy  →  removed
      ↓ its traffic shifts to remaining instances
their pools exhaust  →  full outage from one slow query
```

Hai hệ quả khi review. Thứ nhất, **không bao giờ giữ một connection của pool xuyên qua một lời gọi
mạng** — đây là cùng quy tắc với [lock-contention](lock-contention.md), và cạn pool là cách nó thường lộ
ra. Thứ hai, **health check không nên phụ thuộc vào cùng pool với traffic request**, nếu không một pool
bão hòa sẽ kéo sập cả những instance khỏe mạnh.

Vì sao một query nhanh vẫn có thể làm nên một endpoint chậm nằm ở [round trip của query](query-round-trips.md).

## Checklist review

- [ ] Kích thước pool được tính từ số core của database, không phải từ mức đồng thời của request
- [ ] Tổng số connection trên mọi instance nằm dưới `max_connections` và còn dư
- [ ] Dùng connection proxy ở nơi có nhiều instance hoặc serverless function kết nối
- [ ] Background job và báo cáo dùng pool tách biệt với traffic request
- [ ] Việc lấy connection có timeout; khi cạn pool thì thất bại nhanh thay vì treo
- [ ] Health check không dùng pool của request
- [ ] Không có connection nào của pool bị giữ xuyên qua một lời gọi HTTP, một lần publish lên queue, hay một lệnh sleep

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Database Internals của TechCraft, các phần
P18–P20 ([collection](https://www.patreon.com/collection/2115129)) và Backend Internals phần P5. Cách nhìn
"database không scale theo số connection" và kết quả pool nhỏ hơn thì nhanh hơn là
của TechCraft; cấu trúc review và checklist là của repository
này.*
