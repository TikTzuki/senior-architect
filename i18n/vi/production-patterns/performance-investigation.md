---
source_sha256: f799d619505bfdd4cde4e1e15bbf0a3a44b81c81fe7d95d41f1892fd102b66e8
---

# Điều tra hiệu năng

**Quy tắc: tối ưu đúng bước thật sự giữ chân response, có bằng chứng trên chính các request bị ảnh
hưởng. Đánh giá thay đổi trên cùng những request đó, tính cả các request thất bại.** Một index làm
query nhanh gấp bốn có thể để endpoint chậm y như cũ. Một bản sửa cải thiện p99 của các request thành
công có thể lại là một sự cố ngừng dịch vụ.

Thuộc nhóm performance: **điều tra hiệu năng** (trang này) ·
[capacity & saturation](capacity-and-saturation.md) · [load testing](load-testing.md) ·
[quan sát query](query-observability.md). Liên quan:
[mạng & độ trễ](network-and-latency.md) cho fan-out và hiện tượng khuếch đại tail,
[round trip của query](query-round-trips.md) cho những gì nằm giữa một query và một
response, [timeout & retry](timeouts-and-retries.md) cho deadline.

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Các cuộc điều tra hỏng ở đâu](#where-investigations-go-wrong)
- [Đánh giá thay đổi](#judging-the-change)
- [Checklist review](#review-checklist)

## Anti-pattern

```text
PR: add index on invoice_lines(invoice_id)
Why: GET /invoices/{id} is slow (p95 1.4 s) and database CPU is high.
Evidence: EXPLAIN ANALYZE on staging, 70 ms → 15 ms.
Result after deploy: p99 of 200 responses down 18%. Closing the incident.
```

Endpoint này gọi một tax service và một document service song song với query. Cả hai đều mất hơn
70 ms, nên query chưa bao giờ là thứ người dùng phải chờ. "p99 của các response 200" giảm là vì lần
deploy kế tiếp hạ timeout phía client, biến những request chậm nhất thành 504, mà 504 thì không có
trong biểu đồ đó.

## Vì sao môi trường dev che giấu lỗi này

- **Mỗi lần chỉ một request.** Ở máy local không có pool nào để chờ, không có lock nào để xếp hàng
  phía sau, và dependency nào cũng trả lời trong vài mili giây, nên database trông như chi phí duy nhất.
- **Chỉ có đúng một trace.** Không có phân bố request nào để so sánh, không có tail, và không có nhóm
  request nào thất bại.
- **Thất bại không nằm trong bức tranh.** Chạy local thì hoặc thành công hoặc crash; không có chuyện
  timeout, bị limiter từ chối hay trả về một kết quả thiếu.

## Các cuộc điều tra hỏng ở đâu

**1. Tăng tốc một bước không nằm trên critical path.** Trong một request tuần tự, mức lợi tối đa của
một bước bị chặn bởi tỉ trọng của nó trong tổng thời gian: bớt 30 ms trên 1,400 ms là khoảng 2%. Với
các nhánh song song, một nhánh xong sớm thì có *slack* và chẳng được lợi gì khi nó nhanh hơn.

```
auth 30 → { db 70 | tax 140 | docs 110 } → render 25        = 30 + 140 + 25 = 195 ms
db 70 → 15                                                  = 195 ms   (no change)
tax 140 → 80                                                = 30 + 110 + 25 = 165 ms
```

Cắt 60 ms ở lời gọi tax chỉ lấy lại được 30. Khi nó xuống dưới 110 ms, lời gọi document trở thành
critical path mới. Hãy vẽ đồ thị phụ thuộc, kể cả các bước tuần tự bị ẩn (một khoản giảm giá tính từ
kết quả database là một chuỗi, không phải một nhánh), trước khi chọn chỗ để tối ưu. Phần việc ở
database vẫn quan trọng đối với tải và thời gian giữ connection; nó không quan trọng đối với latency
của endpoint này. Xem [mạng & độ trễ](network-and-latency.md).

**2. Đọc "thời gian repository" thành thời gian SQL.** Một bộ đếm giờ bọc quanh `repository.find…()`
đo cả việc lấy connection từ pool, round trip mạng, thực thi, lấy row về và dựng object. Hãy tách
chúng ra: metric thời gian acquire của pool, thời gian thực thi phía server từ `pg_stat_statements`
hoặc slow log, phần còn lại là truyền dữ liệu và hydrate. Bảng phân rã nằm ở
[round trip của query](query-round-trips.md#where-the-other-290-ms-went).

**3. Kết luận từ một mẫu.** Một trace chậm, hay một gauge của pool hiện `pending = 0` vào đúng lúc ai
đó nhìn, nói lên rất ít về sự cố. Hãy dùng chuỗi thời gian phủ cửa sổ sự cố, lọc theo pool và endpoint
bị ảnh hưởng, và phân bố latency trên nhóm request bị ảnh hưởng. Đếm luôn các request bị timeout và
thất bại trong nhóm đó.

**4. Đọc counter tích lũy như thể nó là sự cố.** `pg_stat_statements` cộng dồn kể từ lần reset gần
nhất, có thể là từ vài tuần trước. Hãy chụp hai snapshot kẹp hai đầu cửa sổ rồi trừ cho nhau:

```sql
-- snapshot at t1 and t2 into a table, then
SELECT s2.queryid, s2.calls - s1.calls AS calls,
       s2.total_exec_time - s1.total_exec_time AS total_ms,
       (s2.total_exec_time - s1.total_exec_time) / NULLIF(s2.calls - s1.calls, 0) AS mean_ms
FROM   stmt_t2 s2 JOIN stmt_t1 s1 USING (queryid, dbid, userid)
ORDER  BY total_ms DESC;
```

Một `queryid` chỉ định danh một câu lệnh đã chuẩn hóa khi đi cùng `dbid` và `userid` của nó. Sau đó
xếp hạng theo mục tiêu. Sắp theo tổng thời gian để giảm tải database: một lookup 3 ms được gọi 80,000
lần nặng hơn một report 600 ms được gọi 90 lần. Để làm một endpoint nhanh hơn, hãy tìm những câu lệnh
nằm trên critical path *của nó*, bất kể thứ hạng của chúng.

**5. Chỉ đo các request thành công.** p99 của các response thành công sẽ đẹp lên khi những request
chậm nhất biến thành timeout, thành 503 từ limiter, hay thành fallback. Hãy tính đến mọi request đã
tới trong cửa sổ:

```
arrived = good (correct and within target) + slow + errors + timeouts + rejected
SLI     = good / arrived
```

Nếu 80,000 request tới và 78,900 là good, SLI là 98.6% dù 78,900 request đó có nhanh đến đâu.

**6. Chẩn đoán làm thay đổi chính hệ thống.** `EXPLAIN ANALYZE` thực thi câu lệnh. Với `UPDATE` hay
`DELETE`, hãy bọc nó trong `BEGIN … ROLLBACK`, và nhớ rằng nó vẫn lấy lock và vẫn tạo tải. Bộ đếm giờ
không đặt trong khối `finally` sẽ bỏ sót đúng những lời gọi đã ném lỗi hoặc timeout. Label của metric
dựng từ id (`product_id`, `user_id`) tạo ra một chuỗi thời gian cho mỗi giá trị và có thể làm sập
chính hệ thống giám sát mà bạn đang dựa vào.

**7. Mô tả workload bằng số request.** "90% là đọc" là đếm HTTP request theo verb. Nó không nói gì về
chi phí của từng request, nên là một cơ sở tồi để chọn cache hay replica. Đơn vị đổi ở mỗi tầng. Một
order là một thao tác nghiệp vụ, là vài lần thử HTTP khi có retry, là cả chục câu lệnh SQL, một số row,
rất nhiều buffer page và một ít WAL. Một tỉ lệ chỉ có nghĩa khi nêu rõ đơn vị, ranh giới và cửa sổ
thời gian của nó. Chi phí thì lệch: một export chiếm 5% số lời gọi có thể chiếm phần lớn số row được
đọc, và checkout có thể nghẽn trên một row tồn kho dù gần như chẳng chạm vào gì khác. Hai kiểu lệch cần
hai cách sửa ngược nhau:
- **Một tenant nóng** quét những dải dữ liệu lớn sẽ đẩy cache của mọi người ra ngoài và làm bão hòa
  I/O đọc. Nó cần quota, cách ly hoặc chuyển phần việc đó sang chỗ khác.
- **Một row nóng** mà request nào cũng update sẽ bị tuần tự hóa trên lock của nó. Không cache hay
  replica nào giúp được; cách sửa phải rút ngắn hoặc cấu trúc lại critical section mà không phá vỡ tính
  đúng đắn. Xem [lock & transaction dài](lock-contention.md).

Hãy dùng cửa sổ cao điểm, không dùng trung bình 24 giờ, và tính cả các background job không bao giờ đi
qua gateway. Biết thống kê của PostgreSQL dừng ở đâu:
- `blks_hit` đếm số lần hit shared buffer, không tính OS page cache;
- `rows` đếm số row được trả về hoặc bị tác động, không phải số row được quét;
- `pg_stat_statements` chuẩn hóa mất các giá trị literal như tenant id, và loại bỏ những câu lệnh hiếm
  gặp khi vượt quá `pg_stat_statements.max`, nên hãy dùng kèm với trace; xem
  [quan sát query](query-observability.md).

Gom các điểm nóng theo những nhóm có giới hạn hoặc danh sách top-K, đừng bao giờ dùng label metric theo
từng tenant. Và nhớ rằng bản sửa cũng có giá: một covering index cho export làm chậm mọi lần ghi và
thêm WAL mà các replica phải replay.

## Đánh giá thay đổi

So sánh trước và sau trên cùng endpoint, cùng tỉ lệ traffic và cùng thời điểm trong ngày, rồi đưa ra
một trong ba kết luận:

- **Tốt hơn:** tail latency của nhóm bị ảnh hưởng giảm, và lỗi, timeout và các lần bị từ chối không
  tăng. Kết quả vẫn đúng, và tải không dồn sang một hệ thống downstream hay một tenant khác.
- **Tệ hơn:** bất kỳ điều nào ở trên xấu đi, kể cả "nhanh hơn, nhưng sai khi chạy đồng thời" hay
  "nhanh hơn, nhưng replica giờ bị trễ".
- **Chưa kết luận được:** mẫu quá nhỏ, tỉ lệ traffic đã thay đổi, hoặc thiếu telemetry. Đó là một kết
  quả. Nó không phải là đạt.

## Checklist review

- [ ] Đồ thị phụ thuộc của request chậm đã được vẽ; thay đổi nhắm vào critical path của nó
- [ ] Thời gian đo ở repository hay client được tách thành chờ pool, thực thi và truyền dữ liệu trước khi đổ lỗi cho SQL
- [ ] Bằng chứng phủ cửa sổ sự cố và nhóm bị ảnh hưởng, không phải một trace hay một snapshot
- [ ] Bằng chứng từ `pg_stat_statements` là hiệu giữa hai snapshot, theo khóa queryid, dbid và userid
- [ ] Câu lệnh được xếp hạng theo tổng thời gian khi xét tải, và theo việc có nằm trên critical path hay không khi xét latency
- [ ] So sánh trước/sau gồm cả lỗi, timeout, các lần bị từ chối và fallback, không chỉ các request thành công
- [ ] `EXPLAIN ANALYZE` trên lệnh ghi chạy trong một transaction được rollback, ngoài giờ cao điểm
- [ ] Bộ đếm giờ nằm trong `finally`; label của metric không bao giờ chứa id
- [ ] Nhận định về workload nêu rõ đơn vị, ranh giới và cửa sổ, và tách chi phí theo thao tác và tenant
- [ ] Một row nóng không được "sửa" bằng cache hay replica; một tenant nóng được cách ly hoặc áp quota
- [ ] Kết luận là tốt hơn, tệ hơn hoặc chưa kết luận được; chưa kết luận được thì không được merge như một chiến thắng

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Database Optimization của TechCraft, các
phần P1, P2 và P4 ([collection](https://www.patreon.com/collection/2555584)). Lấy từ các bài viết:
endpoint chậm mà thời gian nằm ở một lời gọi downstream, thời gian repository so với thời gian SQL,
đọc gauge của pool theo thời gian, idle-in-transaction và chờ lock như những bằng chứng, hiệu giữa các
snapshot `pg_stat_statements` và phạm vi của queryid, xếp hạng theo tổng thời gian hay theo thời gian
mỗi lời gọi tùy mục tiêu, đo giờ trong try-finally và tránh label metric chứa id, `EXPLAIN ANALYZE`
thực thi cả lệnh ghi, đếm mọi request thay vì chỉ các request thành công, GO / NO-GO / INCONCLUSIVE,
critical path và slack trong fan-out song song cùng việc critical path dịch chuyển, và các phụ thuộc
tuần tự bị ẩn (P1, P2), cùng tỉ lệ đọc/ghi gây hiểu lầm, đơn vị ở mỗi ranh giới đo, một phần nhỏ số lời
gọi tiêu tốn phần lớn số row, tenant nóng so với row nóng, cửa sổ cao điểm và background job, các điểm
mù trong thống kê của PostgreSQL, giám sát điểm nóng có giới hạn, và chi phí ghi cùng WAL của một bản
sửa cho luồng đọc (P4). Các query thống kê và bản ghi workload của bài P4 là code block hoặc hình ảnh
và chưa được đọc. Phần của repository này: ví dụ invoice và các con số của nó, query tính hiệu, công
thức tính các request đã tới như viết ở đây, và checklist.*
