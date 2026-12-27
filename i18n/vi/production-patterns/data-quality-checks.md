---
source_sha256: 22af1856d36af735ab835a6cd963bcb0ccb4bb4c16c917bf62857cd497580784
---

# Kiểm tra chất lượng dữ liệu

**Quy tắc: một phép kiểm tra vẫn qua khi dữ liệu sai là đang chứng nhận cho dữ liệu sai, còn một phép
kiểm tra báo động khi dữ liệu đúng thì sẽ bị tắt tiếng.** Cả hai đều tệ hơn không có kiểm tra nào, vì
người ta tin vào nó. Hãy đo độ đầy đủ so với những gì được kỳ vọng, kiểm tra khối lượng và các bất biến
nghiệp vụ bên cạnh quy tắc cấp row, thử từng quy tắc trên dữ liệu đã biết là đúng, và công bố trạng thái
dữ liệu tách biệt khỏi trạng thái của job.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) · [ngữ nghĩa analytics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · **kiểm tra chất lượng dữ liệu** (trang này) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · [dữ liệu huấn luyện ML](ml-training-data.md)

Cổng công bố đặt ở đâu, và phép đối soát mà nó chạy, nằm trong
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md#make-correctness-part-of-success).
Bài này nói về bản thân các phép kiểm tra, và cách chúng hỏng.

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Các phép kiểm tra hỏng như thế nào](#how-checks-fail)
- [Trạng thái dữ liệu, tách khỏi trạng thái lần chạy](#a-data-state-separate-from-the-run-status)
- [Checklist review](#review-checklist)

## Anti-pattern

```python
# daily settlement load
for prefix in list_prefixes("s3://settlements/", known=CONFIG.provider_prefixes):
    load(prefix)

checks = [
    not_null("merchant_id"),
    positive("amount"),
    accepted_values("currency", ["VND", "USD"]),
    unique("payment_id", table="settlement_lines"),   # lines, not payments
]
```

Một nhà cung cấp bắt đầu ghi vào một prefix mới. Prefix đó không bao giờ được liệt kê, nên lần load vẫn
thành công trên tất cả những gì nó được cho biết. Row nào cũng qua `positive` và `not_null`. Còn phép
kiểm tra uniqueness thì đã fail mỗi ngày kể từ lúc ra mắt, vì một payment có nhiều dòng settlement, nên
ngay tuần đầu đã có người tắt tiếng nó.

## Vì sao môi trường dev che giấu lỗi này

- **Fixture chỉ chứa những đầu vào đã lường trước.** Region mới, prefix file mới hay shard nguồn mới
  lúc đó chưa tồn tại.
- **Quy tắc cấp row vẫn qua khi hỏng ở mức tổng thể.** Mất một phần ba số row, hay mọi row bị load hai
  lần, thì từng row riêng lẻ vẫn hợp lệ.
- **Không ai chạy thử quy tắc trên dữ liệu thật trước khi bật nó.** Một quy tắc sai grain được phát hiện
  qua cảnh báo trên production, và cách người ta "xử lý" là tắt tiếng.

## Các phép kiểm tra hỏng như thế nào

**1. Độ đầy đủ đo so với những gì tự tìm thấy.** Một job tự khám phá đầu vào — bằng cách liệt kê
partition, prefix, tenant hay shard từ cấu hình — rồi kiểm tra rằng nó đã load hết, thì chỉ có thể xác
nhận rằng nó đã load những gì nó tìm thấy. Hãy so với một kỳ vọng độc lập: manifest hoặc tổng kiểm soát
của nguồn, một danh mục các partition đang hoạt động, hoặc tập key có mặt vào cùng ngày tuần trước. Một
key ngừng xuất hiện là một phát hiện, không phải một ngày vắng hơn.

**2. Chỉ có quy tắc cấp row.** `amount > 0`, `NOT NULL` và giá trị cho phép bắt được row sai định dạng.
Chúng không bắt được một đợt giảm 40%, một lần load gấp ba hay một join bị hỏng. Hãy thêm hai loại kiểm
tra khác:
- **Khối lượng so với baseline** có tính đến tính mùa vụ: so một thứ Hai với các thứ Hai gần đây, và một
  ngày sale với kỳ vọng riêng của nó, không phải với hôm qua.
- **Bất biến nghiệp vụ** đúng bất kể khối lượng: số tiền hoàn không bao giờ vượt số đã capture trên mỗi
  payment; mọi đơn được đánh dấu đã giao đều có shipment; các biến động số dư cộng lại bằng mức thay đổi
  của số dư; mọi quyền sử dụng đang hiệu lực đều có một subscription đang trả tiền.

**3. Quy tắc đặt sai grain.** Uniqueness của `order_id` trên bảng dòng đơn hàng, hay của `payment_id`
trên các dòng settlement, sẽ fail mỗi ngày. Cảnh báo bị tắt tiếng hoặc quy tắc bị xóa. Vài tháng sau,
một lần replay nhân đôi mọi dòng, và không có gì báo động. Trước khi bật một quy tắc, hãy chạy nó trên
một khoảng thời gian gần đây mà bạn biết là đúng; nó phải qua ở đó. Và tắt tiếng một quy tắc cần có người
chịu trách nhiệm và hạn hết hiệu lực, như mọi ngoại lệ khác.

**4. Chỉ kiểm tra ở một vị trí.** Chỉ kiểm tra lúc ingest thì bỏ sót những gì bước biến đổi làm hỏng.
Chỉ kiểm tra ở bảng cuối thì phát hiện vấn đề khi nó đã lan vào mọi bảng trung gian. Hãy chạy các kiểm
tra cấu trúc rẻ tiền ở nguồn, và các bất biến cùng đối soát trước khi công bố.

**5. Mọi cảnh báo cùng một mức nghiêm trọng.** Một nghìn phép kiểm tra cùng page ở một mức nghĩa là
không cái nào được đọc. Hãy định tuyến theo tác động lên consumer. Phép kiểm tra bảo vệ việc chi trả hoặc
báo cáo tài chính thì chặn công bố và page người trực. Phép kiểm tra cho một báo cáo lãnh đạo thì cảnh báo
vào kênh của team để xử lý trong ngày. Phép kiểm tra trên một bảng khám phá thì mở một ticket.

## Trạng thái dữ liệu, tách khỏi trạng thái lần chạy

Exit code của job cho biết code đã chạy. Consumer cần biết dữ liệu có dùng được hay không, nên dataset
tự công bố trạng thái của nó cho từng partition hoặc từng kỳ:

| Trạng thái | Ý nghĩa |
|---|---|
| passed | độ tươi, độ đầy đủ và các bất biến đều đạt |
| late | kiểm tra nội dung đều qua, nhưng trễ mục tiêu về độ tươi |
| degraded | các kiểm tra không quan trọng bị fail; dùng được kèm cảnh báo hiển thị rõ |
| blocked | một kiểm tra độ đầy đủ hoặc bất biến bị fail; không công bố cho consumer quan trọng |
| recovering | lỗi đã được sửa, nhưng backfill hoặc đối soát chưa xong |
| revoked | đã công bố rồi bị rút lại: một file đến muộn, một đính chính FX, một lần load thay thế |

Mỗi consumer khai báo trạng thái tối thiểu nó chấp nhận, và platform thực thi điều đó. Một dashboard
khám phá có thể đọc `degraded` kèm một banner. Một lần chạy chi trả thì từ chối mọi thứ ngoài `passed`.
Trạng thái `recovering` tồn tại để "bug đã được sửa" không bị hiểu thành "dữ liệu đã đúng trở lại".

Với dữ liệu làm dịch chuyển tiền, một nhãn duy nhất có thể che mất thuộc tính nào đang thiếu. Hãy công bố
riêng từng thuộc tính (sẵn có, tươi, đã đối soát, đã được chủ sở hữu duyệt), và để mỗi consumer nêu tổ
hợp nó cần. Một risk engine có thể chỉ cần tươi. Một lần chạy chi trả cần đã đối soát và đã duyệt cho
đúng chu kỳ của nó. `revoked` phải đến được những consumer đã đọc dữ liệu đó. Một lần chi trả chỉ kiểm
tra trạng thái một lần, lúc lên lịch, thì vẫn sẽ trả tiền từ một kỳ bị rút lại một giờ sau đó, nên hãy
kiểm tra ngay lúc thực thi và dừng các export cũng như lời gọi dựa trên một kỳ đã bị rút lại.

## Checklist review

- [ ] Độ đầy đủ được so với một tập kỳ vọng độc lập, không phải với những gì job tự khám phá
- [ ] Khối lượng được kiểm tra so với baseline có tính đến tính mùa vụ
- [ ] Có khẳng định các bất biến nghiệp vụ, không chỉ quy tắc cấp row
- [ ] Grain của mỗi quy tắc khớp grain của bảng, đã xác minh trước trên một kỳ biết là đúng
- [ ] Quy tắc bị tắt tiếng hoặc vô hiệu hóa có người chịu trách nhiệm và hạn hết hiệu lực
- [ ] Kiểm tra cấu trúc ở nguồn; bất biến và đối soát trước khi công bố
- [ ] Cảnh báo được định tuyến theo tác động lên consumer; kiểm tra quan trọng chặn công bố
- [ ] Dataset công bố trạng thái dữ liệu tách khỏi trạng thái job; consumer khai báo trạng thái tối thiểu
- [ ] Lỗi đã sửa vẫn ở trạng thái `recovering` cho đến khi backfill và đối soát hoàn tất
- [ ] Consumer làm dịch chuyển tiền kiểm tra trạng thái đã đối soát và đã duyệt lúc thực thi, và tôn trọng việc rút lại

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, các phần
P16 và P20 ([collection](https://www.patreon.com/collection/2451327)). Từ các bài viết: job thành công so
với dữ liệu đúng, partition bị thiếu mà quy tắc khám phá không bao giờ liệt kê và bị che đi bởi một đợt
sụt cuối tuần, các tầng observability từ hạ tầng lên đến sự thật nghiệp vụ, quy tắc tĩnh bỏ sót những sự
cố lớn, bất biến nghiệp vụ, quy tắc uniqueness sai grain gây mệt mỏi vì cảnh báo và bị tắt trước một lần
replay nhân đôi dữ liệu, chất lượng phụ thuộc vào consumer, các trạng thái chất lượng dữ liệu được công
bố với consumer bị chặn theo chúng, định tuyến theo mức nghiêm trọng, và các đánh đổi giữa nguồn với
consumer, giữa chặn lại với chạy tiếp (P16), cùng các thuộc tính bảo đảm độc lập với trạng thái revoked
chặn việc thực thi tài chính (P20). Của repository này: ví dụ settlement, tập kỳ vọng độc lập, phép thử
trên kỳ biết là đúng, việc tắt tiếng có hạn, kiểm tra trạng thái lúc thực thi thay vì lúc lên lịch, và
checklist. Công thức cổng cho việc thực thi tài chính của bài viết (P20) nằm trong một hình ảnh chưa được
đọc.*
