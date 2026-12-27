---
source_sha256: 04a198cbe7a75a1fb594e08576505c22cce5f01da9f4db757086e343461690e1
---

# Round trip của query

**Quy tắc: một query 10 ms không làm nên một API 10 ms.** Độ trễ là của cả đường ống, và các round trip
tuần tự chiếm phần lớn trong đó. Hãy đếm số round trip mỗi request như cách bạn đếm số query mỗi trang.

Thuộc nhóm storage: [storage engine](storage-engines.md) ·
[index & query plan](indexes-and-query-plans.md) · [replication & sharding](replication-and-sharding.md) · [bố trí replica & quorum](replica-placement-and-quorums.md) ·
[session consistency](session-consistency.md) · [connection pool](connection-pools-and-latency.md) ·
**round trip của query** (trang này). Liên quan: [mạng và độ trễ](network-and-latency.md#latency-adds-up-then-multiplies)
cho cùng phép tính đó giữa các service.

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [290 ms còn lại đã đi đâu](#where-the-other-290-ms-went)
- [Đưa phép tính tới chỗ dữ liệu](#move-the-computation-to-the-data)
- [Checklist review](#review-checklist)

## Anti-pattern

```python
orders = db.query("SELECT * FROM orders WHERE customer_id = ?", customer_id)
for order in orders:                                   # 30 orders
    order.items = db.query("SELECT * FROM order_items WHERE order_id = ?", order.id)
```

Và ngõ cụt khi chẩn đoán luôn đi kèm với nó:

```
Slow query log:  SELECT ... FROM order_items WHERE order_id = ?   →  9.8 ms   ✅
API p99:                                                             310 ms   ❌
```

Query nào cũng nhanh. Endpoint thì chậm. Nhìn chằm chằm vào slow query log sẽ không bao giờ giải thích
được, vì thời gian không nằm trong các query. Nó nằm trong 31 round trip, một cho danh sách order
và một cho mỗi order, mỗi cái khoảng 10 ms khi đã cộng thời gian mạng và driver.

## Vì sao môi trường dev che giấu lỗi này

Trên localhost một round trip mất khoảng 0.05 ms, nên 60 query tuần tự tốn 3 ms và trông như miễn phí. Cũng 60 round trip đó, mỗi cái 1 ms qua mạng, là 60 ms, và 5 ms mỗi cái sang
một AZ khác là 300 ms. **Code không đổi — khoảng cách thì đổi.**

ORM cũng che vòng lặp đi: một quan hệ được lazy load phát query từ một lần truy cập thuộc tính, nên
code không hiện ra query nào cả.

## 290 ms còn lại đã đi đâu

Độ trễ của một request là tổng của mọi bước, và query thường là phần nhỏ nhất:

| Thành phần                            | Chi phí điển hình                                       |
|----------------------------------------|----------------------------------------------------|
| Thực thi query                        | con số trong slow log của bạn                        |
| Round trip mạng, app ↔ database     | 0.5–2 ms cùng AZ; 5–20 ms khác AZ hoặc khác region |
| **× số query tuần tự**     | vấn đề thật sự                                 |
| Lấy connection                 | ~0 khi pool đã ấm, không có giới hạn khi pool cạn |
| Serialize / deserialize kết quả | tăng theo số row và số cột                    |
| ORM hydrate thành object             | thường vượt thời gian query với tập kết quả lớn      |
| TLS, các chặng proxy, service mesh          | mỗi chặng, mỗi lời gọi                                  |

> Thứ người dùng chờ không chỉ là query: đó là thời gian cộng dồn qua từng chặng của cả hệ thống.

Hệ số nhân là **các round trip tuần tự**. 60 query mỗi cái 10 ms là 600 ms chờ đợi dù từng query đều
"nhanh" — và đây chính là hình dạng N+1 trong [indexes-and-query-plans](indexes-and-query-plans.md), nơi
từng query riêng lẻ đều có index đàng hoàng và chính *số lượng* mới là lỗi.

Qua nhiều service còn tệ hơn: một N+1 nằm trong một lời gọi service mà bản thân lời gọi đó lại nằm trong
một vòng lặp sẽ nhân số round trip theo tích, không phải theo tổng. Độ trễ là loại chi phí duy nhất cộng
dồn theo khoảng cách, và khoảng cách là một quyết định deploy được đưa ra sau khi code đã viết xong.

Thêm hai thứ nữa nằm ngay trước mắt mà không ai thấy. **Serialization**: `SELECT *` trả về row rộng hoặc
cột JSON lớn tốn thời gian thật để encode, truyền đi và hydrate dữ liệu mà bên gọi vứt bỏ — thêm một lý
do độ rộng của page quan trọng, xem [storage-engines](storage-engines.md). Và **lấy dữ liệu về để đếm
hay lọc trong code ứng dụng**: kéo 100,000 row về để tính một phép tổng là chuyển cả dataset qua mạng để
làm việc mà database đã có thể làm trong một lượt.

## Đưa phép tính tới chỗ dữ liệu

Cách sửa chung là giảm số round trip và để database làm việc trên tập dữ liệu:

- **Batch.** `WHERE id = ANY(:ids)` thay vì mỗi id một query. Một round trip.
- **Tổng hợp trong SQL.** `COUNT`, `SUM`, `GROUP BY` ở phía server thay vì trong code ứng dụng.
- **Dùng join hoặc CTE** để diễn đạt trong một câu lệnh điều mà một vòng lặp diễn đạt bằng N câu.
- **Phân trang theo keyset**, không dùng `OFFSET` lớn — offset sâu phải đọc rồi bỏ đi mọi thứ bị bỏ qua.
- **Chỉ select các cột bạn cần**, để chi phí serialization và hydration tương xứng với giá trị của dữ
  liệu.
- **Insert và update hàng loạt** thay vì từng row một.
- **Assert số lượng query trong test** cho các endpoint nóng. Đó là cách đáng tin cậy duy nhất để bắt
  các hồi quy về round trip, vì không cái nào trông sai khi code review.

## Checklist review

- [ ] Các endpoint nóng assert số lượng query trong test
- [ ] Vòng lặp không phát query cho từng phần tử; dùng batching hoặc join
- [ ] Phép tổng hợp diễn ra trong SQL, không phải bằng cách kéo row về ứng dụng
- [ ] Bảng lớn phân trang theo keyset
- [ ] `SELECT *` rộng trên đường nóng có lý do chính đáng khi cân với chi phí serialization và hydration
- [ ] Round trip khác AZ hoặc khác region được đếm, không mặc định là không đáng kể

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Database Internals của TechCraft, các phần
P18–P20 ([collection](https://www.patreon.com/collection/2115129)) và Backend Internals phần P5. Ý "độ
trễ là tổng của mọi bước, không phải thời gian query" là của TechCraft; cấu trúc review, ghi chú về ORM
và checklist là của repository này. Được tách ra từ [connection pool](connection-pools-and-latency.md).*
