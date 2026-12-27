---
source_sha256: 3f5c16ef2aab8305258449ba70d83ec6b2a46ed1872a5b8d2371733ea5e9a240
---

# Load testing

**Quy tắc: benchmark là một phép so sánh có kiểm soát, và bản ứng viên phải làm đúng lượng việc như
bản gốc.** Nghĩa là cùng mức tải đưa vào, cùng tỉ lệ các loại request, dữ liệu cùng hình dạng và cùng
các bảo đảm. Hãy chấm điểm trên mọi request đã lên lịch, không chỉ những request đã gửi đi và thành công.

Thuộc nhóm performance: [điều tra hiệu năng](performance-investigation.md) ·
[capacity & saturation](capacity-and-saturation.md) · **load testing** (trang này) ·
[quan sát query](query-observability.md)

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Bộ sinh tải cũng là một phần của thí nghiệm](#the-generator-is-part-of-the-experiment)
- [Chấm điểm trên những gì đã lên lịch](#score-over-what-was-scheduled)
- [Nhanh hơn nhờ làm ít đi](#faster-by-doing-less)
- [Cùng dữ liệu, cùng trạng thái](#same-data-same-state)
- [Checklist review](#review-checklist)

## Anti-pattern

```text
Benchmark: POST /transfers, 120 s at 200 req/s, baseline vs candidate
p95 (2xx):   610 ms → 240 ms
Verdict:     ship it
```

Sổ ghi chép của chính lần chạy đó:

```
                       baseline   candidate
scheduled                24,000      24,000
actually sent            24,000      21,100   ← generator out of free virtual users
correct, under 500 ms    22,560      20,400
score (over scheduled)    94.0%       85.0%
```

Bản ứng viên ít bị khựng hơn, nhưng mỗi lần khựng lại nặng hơn. Vài lần khựng kéo dài nhiều giây, mỗi
lần giữ chặt một virtual user trong pool cố định của bộ sinh tải cho tới khi nó timeout. Khi pool cạn,
bộ sinh tải bỏ qua các slot trong lịch. 2,900 lần bỏ qua đó rơi đúng vào những giây server chậm nhất,
nên quãng tệ nhất lại được lấy mẫu ít nhất, và p95 của phần còn lại thì đẹp lên. Bản ứng viên hoàn tất
ít giao dịch chuyển tiền đúng hơn. Kết luận trung thực là chưa đủ cơ sở để kết luận.

## Vì sao môi trường dev che giấu lỗi này

- **Bộ sinh tải được tin tưởng mặc nhiên.** CPU, socket và lượng virtual user còn trống của nó không
  ai theo dõi, nên những lần nó hỏng lại trông như server đang chạy tốt.
- **Dữ liệu giả lập phân bố đều.** Các row trải đều qua các tenant sẽ cho plan, cache và lock khác hẳn
  production, nơi một vài tenant và key chiếm phần lớn.
- **Mỗi bản chạy một lần, nối tiếp nhau.** Lần chạy thứ hai thừa hưởng cache đã ấm của lần đầu.

## Bộ sinh tải cũng là một phần của thí nghiệm

**Vòng lặp đóng che giấu quá tải.** Một client chờ từng response rồi mới gửi request kế tiếp sẽ ngừng
gửi trong lúc server khựng. Những request lẽ ra nó gửi trong một lần khựng 2 s không bao giờ tồn tại,
nên thời gian xếp hàng của chúng không bao giờ được ghi lại. Đây là coordinated omission. Hãy sinh tải
theo kiểu open arrival bám theo lịch (ví dụ `constant-arrival-rate` của k6) và ghi hai khoảng thời gian
cho mỗi request:
- từ thời điểm đã lên lịch tới lúc hoàn tất;
- từ lúc thực sự gửi đi tới lúc hoàn tất.

Chênh lệch giữa hai con số là độ trễ của chính bộ sinh tải.

**Bộ sinh tải mở vẫn có thể bị tụt lại.** Nó tụt lại khi hết virtual user, CPU hoặc connection. Hãy coi
`dropped_iterations` của k6 là dấu hiệu lần chạy thất bại, không phải một chú thích bên lề. pgbench với
`-R` đo latency tính từ thời điểm bắt đầu đã lên lịch của từng transaction. Khi dùng cả `-R` lẫn `-L`,
nó bỏ qua các transaction đã trễ quá giới hạn và báo riêng số lượng đó. Hãy đọc con số ấy.

**Theo dõi cả hai phía trong cùng một khoảng thời gian.** Theo dõi tài nguyên, độ trễ lập lịch và số
request bị bỏ của bộ sinh tải. Theo dõi hệ thống đang được test: thread của ứng dụng, pool, session của
database, lock, tốc độ ghi WAL và bloat. Tốc độ request giảm có thể đến từ bất kỳ phía nào.

## Chấm điểm trên những gì đã lên lịch

Giữ một phễu cho mỗi lần chạy:

```
scheduled → sent → finished (any outcome) → correct → correct and on time
```

Điểm số là số request đúng và kịp thời chia cho số đã lên lịch. Một percentile tính trên các response
2xx sẽ thưởng cho hệ thống hoặc bộ sinh tải nào vứt bỏ các ca khó.

Chọn tầng đo khớp với điều bạn muốn khẳng định:
- `pg_stat_statements` thấy thời gian của câu lệnh trong database;
- pgbench thấy các transaction của database;
- k6 thấy HTTP từ phía client.

Không công cụ nào cho thấy một nghiệp vụ đã hoàn tất đúng, nên hãy kiểm tra điều đó riêng. Lấy thống kê
của database bằng hiệu giữa hai snapshot ở đầu và cuối lần chạy, và xác nhận không có gì reset chúng ở
giữa; xem [quan sát query](query-observability.md).

## Nhanh hơn nhờ làm ít đi

Phần lớn các chiến thắng giả đến từ một trong ba lối tắt:
- **Ít việc hơn:** gửi ít request hơn, hoặc tỉ lệ request lệch về phía những loại rẻ (giỏ hàng nhỏ,
  tenant nhỏ).
- **Việc chưa xong:** một `202 Accepted` được tính là đã xong trong khi thao tác ghi vẫn nằm trong queue,
  hoặc một lần chạy nhanh nhưng để lại WAL, replica lag, dead tuple hay một backlog phải trả sau khi hết
  khung đo.
- **Bảo đảm yếu hơn:** một ràng buộc unique, một kiểm tra số dư hoặc một cơ chế chặn idempotency bị gỡ bỏ
  hay nới lỏng.

Viết mục tiêu ra trước khi chạy để không lối tắt nào lọt qua được:

```
load:        200 scheduled transfers/s, 120 s, open arrival
mix:         production distribution of amounts, accounts and tenants
pass:        ≥ 99.5% of scheduled requests correct within 500 ms
invariants:  ledger balances; no transfer applied twice
after:       replica lag and backlog back to baseline within 5 min
```

## Cùng dữ liệu, cùng trạng thái

| Khác nhau giữa các lần chạy | Làm sai lệch |
|---|---|
| Độ lệch: tenant nóng, key nóng, tỉ lệ tranh chấp | thời gian chờ lock, dữ liệu nằm trong cache |
| Thống kê của planner: độ chọn lọc, số giá trị phân biệt | lựa chọn plan |
| Trạng thái vật lý: bloat, dead tuple, bố cục index | số page phải đọc cho mỗi row |
| Phân bố kích thước: payload, số item mỗi request, độ rộng row | serialization, I/O |
| Tỉ lệ thao tác: đọc, ghi, export, job chạy nền | tài nguyên nào bị bão hòa |
| Phân bố tuổi dữ liệu: dữ liệu nóng so với đã lưu trữ, partition | kích thước working set |

**Trạng thái cache là một phần của thiết lập.** Một bản gốc chạy với cache nguội sau khi restart, tiếp
theo là một bản ứng viên chạy với cache ấm, thì đo cache chứ không đo code. Với câu hỏi về trạng thái ổn
định, hãy làm ấm cả hai theo cùng một cách. Với câu hỏi về khả năng phục hồi, cho cả hai bắt đầu từ trạng
thái nguội. Đảo thứ tự chạy và lặp lại đủ nhiều để thấy độ dao động giữa các lần chạy trước khi coi một
khác biệt là có thật.

## Checklist review

- [ ] Tải là open arrival theo lịch; request bị bỏ hoặc bị bỏ qua làm lần chạy thất bại
- [ ] Latency được ghi tính từ thời điểm đã lên lịch, bên cạnh thời điểm gửi đi
- [ ] Tài nguyên và độ trễ của bộ sinh tải được theo dõi song song với hệ thống đang được test
- [ ] Kết quả cho thấy phễu đã lên lịch → đã gửi → đã kết thúc → đúng → kịp thời
- [ ] Điểm số là số request đúng và kịp thời trên số đã lên lịch, không phải một percentile của 2xx
- [ ] Có mục tiêu viết sẵn bao gồm tải, tỉ lệ request, tiêu chí đạt, các bất biến và khả năng phục hồi
- [ ] Độ lệch, thống kê, trạng thái vật lý, kích thước, tỉ lệ request và tuổi dữ liệu giống nhau giữa các lần chạy
- [ ] Trạng thái cache được kiểm soát; thứ tự chạy được đảo; các lần chạy được lặp lại
- [ ] Món nợ sau lần chạy (WAL, replica lag, backlog, dead tuple) được đo cho tới khi ổn định trở lại

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Database Optimization của TechCraft, các
phần P3 và P5 ([collection](https://www.patreon.com/collection/2555584)). Lấy từ các bài viết: một cải
thiện p99 sinh ra từ những request mà bộ sinh tải chưa từng gửi; slot đã lên lịch so với số lần thử đã
bắt đầu so với số nghiệp vụ hoàn tất kịp thời; một contract benchmark viết sẵn và các kiểu chiến thắng giả
mà nó chặn được; vòng lặp đóng so với vòng lặp mở; ngữ nghĩa của `dropped_iterations` trong k6 và
`-R`/`-L` trong pgbench; coordinated omission và việc tính thời gian từ thời điểm bắt đầu đã lên lịch;
giữ hình dạng dữ liệu như nhau giữa các lần chạy; cache nguội so với cache ấm; mỗi công cụ đo ở tầng
nào; hiệu giữa các snapshot; và theo dõi bộ sinh tải cùng lúc với hệ thống. Các sơ đồ, SQL và bản ghi
quyết định trong bài viết là hình ảnh hoặc code block và không được đọc. Phần của repository này: ví dụ
chuyển tiền và các con số của nó, vòng phản hồi từ việc server khựng tới việc bộ sinh tải bỏ slot khiến
quãng tệ nhất bị lấy mẫu thiếu, cách nhóm các kiểu chiến thắng giả, khối mục tiêu, bảng các yếu tố làm
sai lệch, việc đảo thứ tự chạy, và checklist.*
