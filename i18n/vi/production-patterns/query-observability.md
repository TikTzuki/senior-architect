---
source_sha256: 8485ab82a7cbf405d5af368f47a33695d1e9f05b30a2936a4a827864389b6874
---

# Quan sát query

**Quy tắc: biết mỗi tín hiệu chứng minh được điều gì trước khi hành động dựa trên nó.** Một snapshot tại
một thời điểm, một bộ đếm cộng dồn và một trace được lấy mẫu trả lời những câu hỏi khác nhau. Telemetry
thiếu nhiều nhất đúng vào khoảng thời gian bạn đang điều tra. Hãy đo khoảng hổng đó, và gắn nhãn cho mỗi
kết luận theo loại bằng chứng đứng sau nó.

Thuộc nhóm performance: [điều tra hiệu năng](performance-investigation.md) ·
[capacity & saturation](capacity-and-saturation.md) · [load testing](load-testing.md) ·
**quan sát query** (trang này). Liên quan: [lock & transaction dài](lock-contention.md#diagnosing),
[connection pool](connection-pools-and-latency.md).

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Ba loại tín hiệu](#three-kinds-of-signal)
- [Các failure mode](#failure-modes)
- [Bằng chứng mà mỗi thay đổi cần](#evidence-each-change-needs)
- [Checklist review](#review-checklist)

## Anti-pattern

```text
Post-incident note, GET /statements/export slow after Tuesday's release:
  1. top 20 statements by total_exec_time unchanged   → "not a query problem"
  2. pg_stat_activity at 14:05 shows nobody waiting   → "no lock contention"
  3. traces for the window show p99 of 900 ms         → "within SLO, resolved"
```

Mỗi dòng đọc sai loại tín hiệu của nó:
1. Câu lệnh export chạy khoảng 40 lần mỗi ngày, nên dù chậm đến đâu nó cũng không bao giờ lọt vào một
   danh sách top 20 xếp theo tổng thời gian.
2. Một snapshot cho thấy không ai đang chờ lúc 14:05. Nó không nói gì về lúc 14:04.
3. Bộ tail sampler đã vứt bớt span khi collector bị đầy trong lúc tăng đột biến, nên những lần export
   chậm nhất không có mặt trong p99 đó.

Cả ba kết luận đều rút ra từ dữ liệu thật, và cả ba đều không có cơ sở.

## Vì sao môi trường dev che giấu lỗi này

- **Request nào cũng được trace.** Việc lấy mẫu và giới hạn của collector chỉ phát tác ở lưu lượng
  production.
- **Thống kê luôn mới.** Ở máy local, không ai reset hay đẩy bớt `pg_stat_statements` giữa chừng một
  khoảng đo.
- **Mỗi câu lệnh một plan.** Dữ liệu test nhỏ cho mọi tham số cùng một plan, nên một query id trông như
  chỉ có một hành vi.

## Ba loại tín hiệu

| Loại | Ví dụ | Chứng minh được | Không chứng minh được |
|---|---|---|---|
| Snapshot | `pg_stat_activity`, `pg_blocking_pids()`, gauge `pending` của pool | ai đang chờ ai *ngay lúc này* | ai đã chờ bao lâu, hay chuyện gì xảy ra giữa các lần lấy mẫu |
| Bộ đếm cộng dồn | `pg_stat_statements`, `pg_stat_database` | tổng giữa hai lần đọc | percentile, chi phí mỗi request, lịch sử chờ lock |
| Event được lấy mẫu | trace, slow-query log, log chờ lock | đường đi của những request được giữ lại | rằng chúng đại diện cho những request đã bị bỏ |

Một row với `wait_event_type = 'Lock'` cho thấy một backend đang chờ tại đúng khoảnh khắc đó.
`query_start` của nó là lúc câu lệnh bắt đầu, không phải lúc bắt đầu chờ. Muốn đo thời gian chờ thực sự
thì cần thứ được làm ra cho việc đó:
- `log_lock_waits`, ghi log một lần chờ khi nó vượt quá `deadlock_timeout` và ghi tổng thời gian khi lock
  cuối cùng được cấp;
- một bộ lấy mẫu wait event như extension `pg_wait_sampling`, ước lượng tỉ trọng chờ tổng thể chứ không
  phải thời gian của từng request.

Chỉ ghép các tín hiệu trong cùng một khoảng thời gian, cùng database đích và cùng nhóm request. Biểu đồ
của một replica không giải thích được latency ghi của primary. Một gauge của pool đọc tại một khoảnh khắc
không thuộc về cùng các request với một p99 tính trên 15 phút.

## Các failure mode

**1. Mất bằng chứng đúng chỗ xảy ra sự cố.** Head sampling quyết định trước khi request kịp chậm. Tail
sampling giữ span trong bộ đệm của collector và vứt chúng khi collector đầy, mà điều đó lại xảy ra ngay
trong sự cố. Lấy một ngày có 2,000,000 request và thiếu 1,600 trace. Cả ngày trông như được phủ 99.92%.
Nếu cả 1,600 trace đó rơi vào một khoảng sự cố có 40,000 request, khoảng đó mù 4%, và các request bị
thiếu nhiều khả năng là những request chậm nhất. Hãy đếm request ở một tầng độc lập, như access log của
gateway, và tính độ phủ cho từng khoảng thời gian. Theo dõi số bản ghi bị collector từ chối, lỗi queue của
exporter và lỗi gửi. Đánh dấu khoảng nào hổng quá nhiều là đã suy giảm, thay vì lặng lẽ lấy trung bình qua
nó. Độ phủ là lượng dữ liệu đã tới nơi; mẫu có đại diện cho toàn bộ hay không là một câu hỏi khác.

**2. Xếp hạng theo tổng thời gian rồi gọi đó là vấn đề SLA.** `total_exec_time` cộng dồn qua các session;
mười session chạy một phút cộng lại thành mười phút. `mean_exec_time` là giá trị trung bình, không phải
percentile. Từ đó ra hai danh sách khác nhau:
- Một lookup 3 ms chạy 5,000,000 lần mỗi ngày là 15,000 s thời gian database. Tối ưu nó sẽ giảm tải.
- Một câu lệnh 1.5 s chạy 30 lần mỗi ngày là 45 s và không bao giờ xuất hiện trong top 20. Nếu nó nằm
  trên một đường xử lý phải xong trong một giây, chính nó mới là thứ vi phạm SLA.

**3. Trừ các snapshot qua một lần reset hoặc eviction.** Hiệu giữa hai lần đọc chỉ hợp lệ khi không có gì
bị reset ở giữa. Đọc `pg_stat_statements_info` ở cả hai đầu. `stats_reset` thay đổi nghĩa là các bộ đếm
đã bắt đầu lại. `dealloc` tăng nghĩa là có entry bị đẩy ra vì số câu lệnh phân biệt nhiều hơn
`pg_stat_statements.max`. Dù trường hợp nào, phép trừ cũng không đáng tin, và các câu lệnh hiếm có thể
mất hẳn.

**4. Cho rằng một query id nghĩa là một hành vi.** Quá trình chuẩn hóa loại bỏ các giá trị literal như
id của tenant hay tài khoản, nên row của một câu lệnh trộn lẫn các bộ tham số nhỏ và khổng lồ. Chúng có
thể có plan khác nhau và lý do chậm khác nhau. Hãy trace ba danh tính:
- nghiệp vụ, cùng route và kết quả của nó;
- một fingerprint tất định do ứng dụng tính cho câu lệnh;
- id của engine.

Từ PostgreSQL 14 trở đi, một row của `pg_stat_statements` có khóa là `userid`, `dbid`, `queryid` và
`toplevel`, và `queryid` có thể đổi giữa các major version. Hãy coi một ánh xạ fingerprint sang `queryid`
chỉ là ứng viên cho tới khi thấy cùng một lần thực thi ở cả hai phía trong cùng khoảng thời gian.

**5. Đọc bộ đếm buffer như thể là đĩa.** `shared_blks_hit` đếm số page tìm thấy trong shared buffers của
PostgreSQL. `shared_blks_read` đếm số page yêu cầu từ OS, và chúng có thể đến từ page cache của OS mà
không chạm tới đĩa. Muốn khẳng định điều gì về đĩa thì cần metric I/O ở tầng OS.

**6. Thu thập những thứ bạn không được giữ.** Tham số SQL thô mang dữ liệu cá nhân, và id trong label của
metric làm số series tăng vọt. Hãy giữ kết quả của mọi request, giữ số liệu tổng hợp của pool và database
với ít label, và đặt ngân sách cho trace. Chỉ bật việc ghi lại plan và log tham số trong phạm vi hẹp, trong
một khoảng thời gian định trước, và có phê duyệt của bộ phận security.

## Bằng chứng mà mỗi thay đổi cần

Xác định một bản sửa cần gì để được biện minh, rồi kiểm tra xem bằng chứng bạn có có đúng loại đó không:

| Thay đổi đề xuất | Cần | Chưa đủ |
|---|---|---|
| Thêm hoặc sửa index | plan cho nhóm tham số bị ảnh hưởng cho thấy công việc scan chiếm phần lớn thời gian | một dòng slow log; bảng xếp hạng theo tổng thời gian |
| Tăng kích thước pool | thời gian chờ lấy connection chiếm phần lớn, trong khi CPU, I/O và lock của database còn dư | `pending > 0` tại một khoảnh khắc |
| Giới hạn hoặc định hình lại một job | các chuỗi chặn lặp lại qua nhiều lần lấy mẫu, cùng thời gian chờ đã đo | một snapshot chỉ ra một kẻ chặn |
| Tuyên bố đã xử lý xong | SLO đạt trên mọi request trong khoảng thời gian, với độ phủ đã được đo | một p99 tính trên các lần thành công được lấy mẫu |

Viết kết luận kèm mức độ của nó: đo theo từng request, đếm ở dạng tổng hợp, thấy trong một snapshot, hay
suy luận. Liệt kê những gì vẫn chưa biết, kể cả phần không được phủ của khoảng thời gian. Khi không có
điều nào ở cột "Cần" được đáp ứng, kết luận là chưa đủ cơ sở, và bước tiếp theo là bằng chứng tốt hơn chứ
không phải một thay đổi. Một bản sửa giới hạn một workload để cứu workload khác cũng cần kiểm tra deadline
của chính workload bị giới hạn.

## Checklist review

- [ ] Mỗi tín hiệu được dùng đều được gắn nhãn snapshot, bộ đếm cộng dồn hoặc event được lấy mẫu, và được đọc đúng như vậy
- [ ] Thời gian chờ lock lấy từ log chờ hoặc bộ lấy mẫu, không phải từ một row `pg_stat_activity` đơn lẻ
- [ ] Độ phủ của telemetry được tính theo từng khoảng thời gian so với một số đếm request độc lập
- [ ] Việc collector vứt bỏ và từ chối dữ liệu được theo dõi; các khoảng bị hổng được đánh dấu là đã suy giảm
- [ ] Các câu lệnh đứng đầu theo tổng thời gian và các câu lệnh vi phạm SLA được review thành hai danh sách riêng
- [ ] Hiệu của `pg_stat_statements` có kiểm tra `stats_reset` và `dealloc` ở cả hai đầu
- [ ] Nghiệp vụ, fingerprint và id của engine được liên kết; liên kết chưa xác minh vẫn chỉ là ứng viên
- [ ] Số lần đọc buffer không được trình bày như số lần đọc đĩa khi không có bằng chứng I/O từ OS
- [ ] Tham số thô mặc định tắt; label của metric không chứa id
- [ ] Mỗi thay đổi đề xuất đều dẫn ra đúng loại bằng chứng mà thay đổi đó cần

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Database Optimization của TechCraft, các
phần P6 và P7 ([collection](https://www.patreon.com/collection/2555584)). Lấy từ các bài viết: metric hạ
tầng vẫn xanh trong lúc checkout chậm; ranh giới đo lường và việc đếm trùng; một bảng các nguồn bằng chứng
và giới hạn của chúng; ngữ nghĩa snapshot của `pg_stat_activity`; các danh tính nghiệp vụ, fingerprint và
`queryid` cùng khóa của `pg_stat_statements`; tổng so với trung bình so với tác động lên SLA; reset và
dealloc trong `pg_stat_statements_info`; bộ đếm buffer so với đĩa; head sampling và tail sampling làm mất
trace của sự cố; khoảng hổng tính trên cả ngày che đi khoảng hổng trong khoảng sự cố; chính sách thu thập
cho dữ liệu nhạy cảm và có cardinality cao; và tách sự thật quan sát được khỏi giả thuyết (P6). Một sổ ghi
độc lập ở gateway để đếm các request bị thiếu trong trace được lấy mẫu, và các nhóm tham số của cùng một
câu lệnh với plan khác nhau (P7). SQL, sơ đồ trace và bản ghi bằng chứng trong bài viết là hình ảnh hoặc
code block và không được đọc. Phần của repository này: ví dụ export và mọi con số, bảng ba loại tín hiệu,
`log_lock_waits` và việc lấy mẫu wait event như những cách đo thời gian chờ lock, bảng bằng chứng cho từng
thay đổi, và checklist.*
