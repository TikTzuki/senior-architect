---
source_sha256: 614ab0cd982cb74a96b784b822f94ee02a180e830fa975bf012b3c968102cc4f
---

# Capacity & saturation

**Quy tắc: capacity được quyết định bởi thời gian mỗi request chiếm giữ tài nguyên khan hiếm nhất,
không phải bởi tốc độ phản hồi khi hệ thống rảnh.** Gần tới giới hạn đó, thời gian chờ tăng không giới
hạn trong khi số request hoàn thành đứng yên. Hãy nêu capacity dưới dạng goodput tại một mức tải đầu
vào cụ thể, và tìm ra điểm nó ngừng tăng trước khi traffic tìm ra giúp bạn.

Thuộc nhóm performance: [điều tra hiệu năng](performance-investigation.md) ·
**capacity & saturation** (trang này) · [load testing](load-testing.md) ·
[quan sát query](query-observability.md). Liên quan:
[mô hình concurrency của server](server-concurrency-model.md) cho queue có giới hạn,
[rate limiting](rate-limiting.md#rate-limiting-is-not-load-shedding) cho load shedding,
[connection pool](connection-pools-and-latency.md#bigger-pools-make-it-worse).

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Làm việc và chờ đợi](#work-and-waiting)
- [Điều gì quyết định mức trần](#what-sets-the-ceiling)
- [Đường cong thời gian chờ](#the-waiting-curve)
- [Đếm những gì thực sự đi qua](#counting-what-got-through)
- [Tìm điểm gãy](#finding-the-knee)
- [Sau đỉnh tải](#after-the-peak)
- [Checklist review](#review-checklist)

## Anti-pattern

```text
PR: call the three rate providers in GET /quote in parallel instead of in sequence
Latency: 400 ms → 160 ms at baseline.
Capacity note: "2.5× faster, so the same cluster takes 2.5× the traffic."
```

Phần thời gian được bớt đi là thời gian chờ các provider bên ngoài, thứ không tốn gì của hệ thống
này. Mỗi quote vẫn chạy 25 ms SQL tính giá trên một database vốn đã ở mức 70% CPU lúc cao điểm. Với
traffic gấp 2.5 lần, database đó sẽ cần 175% CPU. Mức trần chẳng hề dịch chuyển.

## Vì sao môi trường dev che giấu lỗi này

- **Không có gì tranh chấp.** Một client duy nhất không bao giờ phải xếp hàng sau một lock, một slot
  của pool hay một core, nên toàn bộ thời gian phản hồi của nó trông như là thời gian làm việc.
- **Công cụ sinh tải lùi lại cùng với server.** Một tập virtual user cố định, chờ từng phản hồi rồi mới
  gửi tiếp, sẽ gửi ít đi khi hệ thống chậm lại, nên tình trạng quá tải không bao giờ hình thành; xem
  [load testing](load-testing.md).
- **Lần chạy ngắn kết thúc trước khi backlog kịp hết.** Không ai đo xem các queue mất bao lâu để xả
  hết.

## Làm việc và chờ đợi

Thời gian phản hồi là thời gian làm việc trên tài nguyên sẽ cạn trước cộng với thời gian chờ đến lượt.
Trong một service stack điển hình, một request có thể phải chờ ở nhiều chỗ:
- accept queue của proxy;
- executor của ứng dụng;
- connection pool;
- lock và I/O của database;
- các lời gọi downstream.

Quanh một pool, hãy tách riêng ba khoảng thời gian:
- **chờ executor:** xếp hàng để có thread, trước cả khi `getConnection()` được gọi;
- **chờ acquire:** từ lúc xin connection đến lúc nhận được hoặc bị timeout;
- **giữ (hold):** từ lúc nhận connection đến lúc trả lại, gồm SQL, thời gian của driver và mọi việc khác
  mà code làm trong lúc đó.

Một request mất 1.1 s trong executor, 600 ms để acquire và 35 ms để giữ connection sẽ không được cứu
bằng một query nhanh hơn. PostgreSQL không thấy hai khoảng đầu, vì chúng xảy ra trước khi request tới
được nó. Dời queue của điểm nghẽn đi chỗ khác, chẳng hạn thêm thread cho ứng dụng khi database mới là
giới hạn, không xóa được nó; thời gian chờ chỉ chuyển vào pool và bảng lock.

## Điều gì quyết định mức trần

**Thời gian chiếm giữ trên điểm nghẽn quyết định mức trần.** Bỏ một lần chờ mạng giúp latency nhưng
không giúp capacity. Giảm một nửa thời gian giữ một lock nóng có thể nhân đôi capacity mà gần như không
làm latency lúc rảnh nhúc nhích. Hãy hỏi mỗi request giữ tài nguyên sẽ cạn đầu tiên trong bao lâu.

**Định luật Little biến thời gian chiếm giữ thành một tốc độ.** Ở trạng thái ổn định, lượng việc đang
xử lý = tốc độ hoàn thành × thời gian trung bình trong hệ thống. Với một pool, số lần mượn tối đa mỗi
giây mà nó duy trì được là số slot chia cho thời gian giữ trung bình:

| Số slot | Thời gian giữ trung bình | Trần số lần mượn | So với 400 lần mượn/s |
|---:|---:|---:|---|
| 48 | 160 ms | 300/s | queue tăng không giới hạn |
| 96 | 160 ms | 600/s | vừa, nhưng gấp đôi số connection tới database |
| 48 | 60 ms | 800/s | vừa, trên cùng số connection |

Rút ngắn thời gian giữ thường là cách sửa rẻ hơn; xem
[connection pool](connection-pools-and-latency.md). Một acquire timeout dài hơn không thêm chút
capacity nào; nó chỉ bắt các thread chờ lâu hơn và làm đầy các queue phía trên pool sớm hơn.

Định luật này cũng dùng để kiểm tra dashboard: 800 lần hoàn thành/s với trung bình 250 ms nghĩa là
khoảng 200 request đang xử lý, nên một gauge hiện 12 là đang đo ở một ranh giới khác hoặc đang bỏ sót
các request thất bại. Nó chỉ đúng khi:
- tốc độ và thời gian đếm cùng một đơn vị, như số lần mượn với thời gian giữ hoặc số lần thử với thời
  gian mỗi lần thử;
- chúng dùng chung một ranh giới;
- hệ thống ổn định, không có backlog nào đang tăng.

Hãy dùng giá trị trung bình. "Request/s × p99 latency = kích thước pool" sai hai lần: p99 không phải
giá trị trung bình, và một request chỉ giữ connection trong một phần vòng đời của nó.

## Đường cong thời gian chờ

Với một queue có thời gian phục vụ biến thiên, thời gian trung bình trong hệ thống xấp xỉ thời gian
phục vụ ÷ (1 − mức sử dụng). Với 20 ms việc cho mỗi request (trần là 50/s):

| Số đến/s | Mức sử dụng | Thời gian trung bình trong hệ thống |
|---:|---:|---:|
| 30 | 60% | 50 ms |
| 37.5 | 75% | 80 ms |
| 42.5 | 85% | 133 ms |
| 47.5 | 95% | 400 ms |
| 49 | 98% | 1,000 ms |

Phần việc vẫn là 20 ms; phần còn lại là xếp hàng. Hãy hoạch định mức sử dụng lúc cao điểm của điểm
nghẽn cách xa ngưỡng saturation, vì vài phần trăm cuối cùng là đắt nhất.

## Đếm những gì thực sự đi qua

"RPS" che đi bốn tốc độ:
- **offered:** những gì client cố gửi tới;
- **admitted:** những gì hệ thống đã nhận, kể cả việc còn đang nằm trong queue;
- **completed:** những gì đã xong trong cửa sổ;
- **goodput:** những gì đã xong đúng, đúng một lần, trong mức mục tiêu.

Một endpoint nhận 600/s offered, hoàn thành tốt 380/s, từ chối 140/s và timeout 80/s thì không phải
là chịu được 600 RPS. Hãy đếm riêng số lần thử HTTP và số ý định nghiệp vụ, và gán cho mỗi command một
id để server dedupe. Khi đó một timeout có thể được giải quyết bằng cách tra lại command, không phải
gửi lại. Thiếu điều đó, 150 order mới mỗi giây có thể thành 400 lần thử mỗi giây khi client retry các
timeout, mỗi lần retry lại đổ thêm tải vào chính điểm nghẽn đã gây ra nó. Xem
[timeout & retry](timeouts-and-retries.md) và
[trạng thái thanh toán & idempotency](payment-state-and-idempotency.md).

## Tìm điểm gãy

Tăng dần tải offered theo từng bậc với một công cụ sinh tải kiểu open-arrival, 90 s mỗi bậc, và giữ lại
mọi kết quả:

| Offered/s | Offered | Hoàn thành | Bị từ chối + timeout | Hoàn thành/s | p99, đã hoàn thành |
|---:|---:|---:|---:|---:|---:|
| 150 | 13,500 | 13,480 | 20 | 149.8 | 110 ms |
| 250 | 22,500 | 22,410 | 90 | 249.0 | 140 ms |
| 350 | 31,500 | 29,000 | 2,500 | 322.2 | 410 ms |
| 450 | 40,500 | 29,500 | 11,000 | 327.8 | 1,900 ms |

Số lần hoàn thành chững lại quanh 325/s, và điểm gãy nằm giữa 250 và 350 offered. Qua điểm đó, tải
thêm vào biến thành từ chối, timeout và xếp hàng. p99 của các request đã hoàn thành đánh giá thấp thiệt
hại vì nó bỏ các request thất bại ra ngoài. Điểm vận hành an toàn là mức tải cao nhất vẫn đạt SLO trên
toàn bộ request offered, và nó nằm dưới điểm gãy. Bảng cho thấy có thứ gì đó đang saturation. Muốn chỉ
ra đó là tài nguyên nào thì cần bằng chứng về executor, pool, lock và I/O như mô tả trong
[điều tra hiệu năng](performance-investigation.md).

## Sau đỉnh tải

Một backlog 6,000 với 150/s vẫn đang đổ vào và capacity 350/s thì trên giấy sẽ xả hết trong 30 s.
Trên thực tế, các queue lock được giải phóng từ từ, cache còn lạnh và những lần retry trước đó vẫn tiếp
tục tới, nên việc hồi phục mất lâu hơn nhiều lần. Hãy đo nó trong mọi bài test quá tải. Hãy shed tải
sớm bằng một queue có giới hạn thay vì cứ xếp hàng quá thời điểm bên gọi đã bỏ cuộc, và tính các
request bị shed vào mẫu số của SLO.

## Checklist review

- [ ] Nhận định về capacity nêu tên tài nguyên điểm nghẽn và thời gian mỗi request giữ nó
- [ ] Chờ executor, chờ acquire và thời gian giữ được đo riêng
- [ ] Trần của pool (số slot ÷ thời gian giữ trung bình) đáp ứng được tốc độ mượn lúc cao điểm; không lấy kích thước từ tốc độ × p99
- [ ] Đầu vào của định luật Little dùng chung đơn vị và ranh giới, ở trạng thái ổn định
- [ ] Mức sử dụng lúc cao điểm của điểm nghẽn còn chừa khoảng dư dưới ngưỡng saturation
- [ ] Throughput được báo cáo dưới dạng offered, completed và goodput, kèm số bị từ chối và timeout
- [ ] Command mang theo id để dedupe; một timeout dẫn tới tra cứu, không phải gửi lại
- [ ] Mức tải an toàn là mức cao nhất vẫn đạt SLO trên toàn bộ request offered
- [ ] Test quá tải đo thời gian hồi phục sau khi tải giảm

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Database Optimization của TechCraft, các
phần P3 và P8 ([collection](https://www.patreon.com/collection/2555584)). Lấy từ các bài viết: một mức
cải thiện latency lớn với mức trần không đổi; thời gian trên điểm nghẽn so với thời gian chờ; các tốc
độ offered, admitted và completed cùng goodput; định danh lần thử so với định danh command; các queue
nằm ở đâu trong một application stack; định luật Little với thời gian trung bình và các điều kiện của
nó; đường cong thời gian chờ của một queue đơn; điểm gãy saturation trong một bài test tăng theo bậc;
PostgreSQL không thấy thời gian chờ pool; sự khuếch đại do retry; và hồi phục chậm (P3). Chờ executor,
chờ acquire và thời gian giữ, trần của pool là số slot chia cho thời gian giữ, và việc acquire timeout
dài hơn không thêm capacity (P8). Công thức, sơ đồ, SQL và các bản ghi quyết định của các bài viết là
hình ảnh hoặc code block và chưa được đọc. Phần của repository này: ví dụ quote, mọi con số và bảng ở
đây, cách sắp xếp, và checklist.*
