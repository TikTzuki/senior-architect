---
source_sha256: d0d30bedeab7578468bef3ecefa353e91625d78289cef43586bbab84d2b3e0ac
---

# Deadlock

**Quy tắc: mọi deadlock đều là hai transaction lấy cùng các lock theo thứ tự ngược nhau.** Lấy lock
theo một thứ tự toàn cục để chúng hiếm đi, và retry transaction bị database chọn làm nạn nhân, vì nó
đã được rollback sạch sẽ rồi.

Liên quan: [lock & transaction dài](lock-contention.md) cho tranh chấp nói chung,
[transaction isolation](transaction-isolation.md) cho việc retry lỗi serialization,
[optimistic vs pessimistic locking](optimistic-vs-pessimistic-locking.md).

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Deadlock không phải là bug](#deadlock-is-not-a-bug)
- [Deadlock: lúc nào cũng cùng một nguyên nhân](#deadlock-always-the-same-cause)
- [Nhìn thấy chúng](#seeing-them)
- [Checklist review](#review-checklist)

## Anti-pattern

```python
def transfer(from_id, to_id, amount):
    with db.transaction():
        db.execute("UPDATE accounts SET balance = balance - ? WHERE id = ?", amount, from_id)
        db.execute("UPDATE accounts SET balance = balance + ? WHERE id = ?", amount, to_id)
```

Một lần chuyển tiền từ A sang B lock A rồi tới B. Một lần chuyển từ B sang A chạy cùng lúc lock B rồi
tới A. Mỗi bên giờ chờ bên kia. Database phá vòng chờ bằng cách kill một bên, và đoạn code này báo lần
chuyển bị kill cho người dùng như một lỗi server, dù chạy lại nó sẽ thành công.

## Vì sao môi trường dev che giấu lỗi này

Hai lần chuyển ngược chiều phải chồng lên nhau trong vài mili giây. Test chạy từng request một, và
test tay không bao giờ gửi A→B và B→A cùng lúc, nên hai thứ tự ngược nhau không bao giờ gặp nhau. Với
mức đồng thời của production, chúng gặp nhau hằng ngày, với tần suất tăng theo traffic trên những tài
khoản bận nhất.

## Deadlock không phải là bug

Đáng nói thẳng ra, vì các team hay coi deadlock là một khiếm khuyết phải loại bỏ: **deadlock là cái giá
của việc chạy đồng thời, và việc database tự giải quyết nó là hành vi đúng.** Engine phát hiện vòng chờ
và kill một transaction chính là để transaction kia đi tiếp được — không có việc đó, cả hai sẽ chờ mãi
mãi.

Vậy nên mục tiêu không phải là không có deadlock nào. Mục tiêu là (a) giảm tần suất của chúng bằng cách
sắp thứ tự lấy lock, và (b) **luôn retry transaction bị chọn làm nạn nhân**, vì database đã rollback nó
sạch sẽ rồi. Code đẩy `40P01` lên người dùng như một lỗi là đang coi một sự kiện có thể vượt qua thành
một thất bại.

## Deadlock: lúc nào cũng cùng một nguyên nhân

Hai transaction lấy cùng các lock theo thứ tự ngược nhau:

```
T1: lock account A ──▶ wants B
T2: lock account B ──▶ wants A     both wait forever; the database kills one
```

Mọi deadlock đều là thế này, dù được khoác lên vẻ ngoài nào. Cách sửa vì vậy cũng đơn giản tương ứng:

**Lấy lock theo một thứ tự nhất quán, được định nghĩa toàn cục.** Với một lần chuyển tiền giữa hai tài
khoản, hãy lock ID nhỏ hơn trước bất kể bên nào là người gửi:

```python
first, second = sorted([from_id, to_id])
db.execute("SELECT ... FROM accounts WHERE id IN (?,?) ORDER BY id FOR UPDATE", first, second)
```

Những nguồn vô tình tạo ra thứ tự không nhất quán đáng kiểm tra khi review:

- Một lệnh `UPDATE ... WHERE id IN (...)` nhiều row — thứ tự row đi theo query plan, không theo danh
  sách của bạn. Thêm `ORDER BY` vào một `SELECT ... FOR UPDATE` chạy trước để cố định nó.
- Foreign key lấy lock trên row cha mà bạn không hề nhắc tới.
- Một trigger chạm vào bảng thứ hai mà bạn không biết.
- Hai luồng code cập nhật cùng một cặp bảng theo thứ tự ngược nhau.

Deadlock không thể loại bỏ hoàn toàn, nên **dù thế nào cũng retry khi gặp `40P01`** — database đã
rollback một transaction rồi, và chạy lại nó thường sẽ thành công.

## Nhìn thấy chúng

PostgreSQL ghi log mọi deadlock mà nó giải quyết, kèm cả hai câu lệnh và lock mà mỗi bên đã chờ, thường
là đủ để chỉ thẳng ra hai luồng code. `pg_stat_database.deadlocks` đếm chúng theo từng database; hãy
alert theo tần suất thay vì theo từng sự kiện lẻ. Trên MySQL, `SHOW ENGINE INNODB STATUS` in ra
deadlock gần nhất cùng tập lock của cả hai transaction. Tần suất tăng sau một lần release chỉ ra một
luồng code mới lấy cùng các lock theo thứ tự khác.

## Checklist review

- [ ] Lock trên nhiều row được lấy theo thứ tự xác định (key đã sắp xếp, `ORDER BY` tường minh)
- [ ] `UPDATE` nhiều row có một `SELECT ... FOR UPDATE` có thứ tự chạy trước, ở nơi thứ tự quan trọng
- [ ] Đã biết những foreign key và trigger lấy thêm lock trên các bảng nóng
- [ ] Các luồng code cập nhật cùng các bảng thì cập nhật theo cùng một thứ tự
- [ ] Deadlock (`40P01`) được retry bằng cách chạy lại toàn bộ transaction, với số lần retry có giới hạn
- [ ] Tần suất deadlock được giám sát, và các câu lệnh trong log được xem lại khi nó tăng

---

*Bản dịch tiếng Việt của bài học cùng tên. Ban đầu được viết từ thực tiễn đã được kiểm chứng, sau đó
đối chiếu với series Database Internals của TechCraft
([collection](https://www.patreon.com/collection/2115129)). Cách nhìn "deadlock là cái giá của việc chạy
đồng thời, không phải bug" đến từ series đó. Ví dụ chuyển tiền, phần giám sát và checklist là của
repository này. Được tách ra từ [lock & transaction dài](lock-contention.md).*
