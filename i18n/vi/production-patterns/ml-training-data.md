---
source_sha256: b97f988c21b541245aa58dcb2064ad593b117cfac491a4a8e0e23bba048bdacc
---

# Dữ liệu huấn luyện ML

**Quy tắc: một row huấn luyện chỉ được chứa những gì hệ thống production đã biết vào lúc ra quyết
định.** Join feature theo thời điểm chúng được biết tới, không phải thời điểm chúng trở thành đúng. Tính
feature theo cùng một cách ở offline và online. Và chỉ gán label cho một row khi kết quả của nó đã có đủ
thời gian để xảy ra.

Thuộc nhóm data-architecture: [analytics trên production database](analytics-on-production-database.md) ·
[tính đúng đắn của analytics pipeline](analytics-pipeline-correctness.md) · [ngữ nghĩa analytics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [vùng landing dữ liệu thô](raw-data-landing-zone.md) ·
[table trên object storage](tables-on-object-storage.md) ·
[truy cập dữ liệu liên kết](federated-data-access.md) ·
[data contract](data-contracts.md) · [stream processing](stream-processing.md) ·
[metric có version](versioned-metrics.md) · [kiểm tra chất lượng dữ liệu](data-quality-checks.md) ·
[xóa dữ liệu trên mọi bản sao](deletion-across-copies.md) · **dữ liệu huấn luyện ML** (trang này)

Hai trục thời gian mà bài học này dựa vào được trình bày trong
[dữ liệu thời gian](temporal-data.md#bitemporal-two-axes).

## Mục lục

- [Anti-pattern](#the-anti-pattern)
- [Vì sao môi trường dev che giấu lỗi này](#why-development-hides-it)
- [Một row được phép biết gì](#what-a-row-may-know)
- [Một label được phép khẳng định gì](#what-a-label-may-claim)
- [Offline phải hành xử như online](#offline-has-to-behave-like-online)
- [Checklist review](#review-checklist)

## Anti-pattern

```sql
-- training set for a merchant-onboarding risk model
SELECT a.application_id, a.decided_at,
       m.chargeback_rate_30d,          -- current value, computed this morning
       m.tier,                         -- current tier, upgraded after approval
       k.review_outcome,               -- set by an analyst after the decision
       (l.first_loss_at IS NOT NULL) AS label
FROM   applications a
JOIN   merchant_stats m  ON m.merchant_id = a.merchant_id
LEFT JOIN kyc_reviews k  ON k.application_id = a.application_id
LEFT JOIN losses l       ON l.merchant_id = a.merchant_id
WHERE  a.decided_at > now() - interval '18 months';
```

Metric offline trông rất đẹp, vì ba trong số các feature mô tả những gì xảy ra *sau* quyết định. Trên
production, vào lúc ra quyết định, chưa cái nào trong số đó tồn tại, và model hoạt động tệ nhất đúng ở
những trường hợp nó đã chấm là an toàn.

## Vì sao môi trường dev che giấu lỗi này

- **Đánh giá offline dùng chính bảng bị rò rỉ đó.** Phần test thừa hưởng leakage, nên nó xác nhận
  luôn leakage.
- **Bảng trạng thái hiện tại là phép join dễ nhất.** Một dimension chỉ giữ giá trị của hôm nay là thứ
  warehouse cung cấp sẵn theo mặc định.
- **Các row gần đây bị gán label âm chỉ vì thiếu dữ liệu.** Một merchant được duyệt tuần trước chưa có
  thời gian để gây ra tổn thất, và query tính đó là "tốt".

## Một row được phép biết gì

**Giá trị hiện tại làm lộ tương lai.** Join fact với một dimension trạng thái hiện tại sẽ gắn tier,
status hay thống kê cuộn của hôm nay vào một quyết định đưa ra từ nhiều tháng trước. Kết quả của các quy
trình cũng rò rỉ theo cách tương tự. Kết quả review thủ công, trạng thái giao hàng cuối cùng hay cách xử
lý ticket được ghi lại sau quyết định thì không thể là đầu vào để dự đoán chính điều mà nó ghi lại.

**Đúng từ trước không có nghĩa là biết từ trước.** Việc nâng hạng của một merchant có hiệu lực từ 10
tháng 3 nhưng được nhập vào ngày 22 tháng 3. Với một hồ sơ được quyết định ngày 16 tháng 3, việc nâng
hạng khi đó đã đúng nhưng chưa được biết, nên row huấn luyện cho quyết định đó phải hiển thị tier cũ.
Điều này đòi hỏi feature được lưu với cả hai trục, như trong
[dữ liệu thời gian](temporal-data.md#bitemporal-two-axes), và một phép join giới hạn cả hai:

```sql
LEFT JOIN merchant_tier t
  ON  t.merchant_id = a.merchant_id
  -- true at the decision
  AND t.valid_from <= a.decided_at AND (t.valid_to IS NULL OR t.valid_to > a.decided_at)
  -- the belief held at the decision: recorded by then, not yet replaced
  AND t.recorded_at <= a.decided_at AND (t.superseded_at IS NULL OR t.superseded_at > a.decided_at)
```

Trên một lịch sử ba row (nhận định ban đầu, bản sửa của nó, và tier mới), phép join này trả về
`standard` cho quyết định ngày 16 tháng 3 và `gold` cho một quyết định ngày 25 tháng 3, mỗi cái đúng một
row. Chỉ lọc theo nhận định hiện tại (`superseded_at IS NULL`) thì trả về `gold` cho cả hai: đó chính là
leakage. Hãy dùng `LEFT JOIN` và đếm các row không khớp được gì, thay vì để một inner join lặng lẽ bỏ đi
những quyết định không có giá trị nào được biết.

**Được biết nghĩa là đường phục vụ đọc được.** `recorded_at` phải là thời điểm mà đường ra quyết định
trên production có thể đọc được giá trị, không phải lúc hệ thống nguồn ghi nó. Nếu warehouse đóng dấu
một thời điểm sớm hơn lúc phía phục vụ thật sự nhìn thấy, mốc cắt phải trừ đi độ trễ ingest thực tế. Nếu
`recorded_at` vốn đã là thời điểm dữ liệu tới nơi, trừ thêm lần nữa sẽ cắt quá tay.

Hãy audit một mẫu row huấn luyện bằng cách liệt kê thời điểm hiệu lực và thời điểm ghi nhận của từng
feature so với thời điểm quyết định. Một feature được ghi nhận sau quyết định là một leakage.

## Một label được phép khẳng định gì

**Kết quả cần thời gian để xảy ra.** Một label chỉ chốt sau cửa sổ quan sát của nó, và thường thêm một
cửa sổ hiệu chỉnh sau đó. Các row còn nằm trong cửa sổ là *pending*. Các row mà việc quan sát dừng sớm,
vì tài khoản bị đóng hoặc khoản vay được trả trước hạn, là *censored*. Hãy giữ cả hai một cách tường
minh. Bỏ các row pending, hoặc tính chúng là âm, sẽ làm việc huấn luyện lệch về phía khách hàng lâu năm,
những người có hành vi khác biệt nhất so với khách hàng mới.

**Label phản ánh chính sách đã tạo ra nó.** Label gian lận chỉ tồn tại cho những giao dịch đã được
review, và "khẩn cấp" chỉ có cho những ticket mà ai đó đã escalate. Một model huấn luyện trên chúng sẽ
học các điểm mù của quy trình cũ rồi áp dụng chúng một cách tự động, từ đó sinh thêm dữ liệu mang cùng
độ lệch. Hãy ghi lại chính sách nào đã tạo ra mỗi label, và giữ một mẫu nhỏ được chọn ngẫu nhiên hoặc
được review nằm ngoài ảnh hưởng của chính sách để làm mốc đo.

## Offline phải hành xử như online

**Hai bản cài đặt sẽ trôi lệch.** Batch SQL tính window 30 ngày theo UTC; service online lại dùng window
theo giờ địa phương, một giá trị mặc định khác cho dữ liệu thiếu, hoặc một version code cũ hơn. Model
được đánh giá trên một feature và được phục vụ bằng một feature khác. Sự tương đương nằm ở hành vi, không
phải ở việc dùng chung hạ tầng. Hãy tính cả hai đường cho cùng một mẫu entity × thời điểm quyết định,
phân loại mọi khác biệt, và coi một khác biệt không giải thích được là yếu tố chặn với model rủi ro cao.
Đây cũng là quy tắc áp dụng cho chênh lệch tiền tệ trong
[metric có version](versioned-metrics.md#releasing-a-new-version). Một feature store phân phối một định
nghĩa một cách nhất quán; nó không biến một định nghĩa sai thành đúng.

**Một model không chỉ là trọng số của nó.** Hành vi của nó phụ thuộc vào dữ liệu nó đã thấy, code đã định
hình dữ liệu đó, và các quy tắc quyết định nó được phép thấy gì. Một bản release ghim cả ba. Một lần
rollback chỉ khôi phục artifact, trong khi feature đã chuyển sang định nghĩa mới, sẽ tự tạo ra một sự
không khớp mới.

## Checklist review

- [ ] Feature huấn luyện được join trên cả hai trục: đúng tại thời điểm quyết định và được tin là đúng tại thời điểm quyết định
- [ ] Phép join là `LEFT JOIN` kèm số đếm các row không khớp, không phải một inner join lặng lẽ bỏ row
- [ ] Không feature nào là kết quả của một quy trình chạy sau quyết định
- [ ] `recorded_at` nghĩa là đường phục vụ đọc được; mọi độ trễ cắt bổ sung đều có lý do
- [ ] Logic feature offline và online được kiểm thử tương đương trên cùng một mẫu entity × thời điểm quyết định
- [ ] Giá trị mặc định cho dữ liệu thiếu, window và múi giờ khớp nhau giữa offline và online
- [ ] Label có cửa sổ quan sát và cửa sổ hiệu chỉnh; row pending và censored được ghi rõ
- [ ] Mỗi label ghi lại chính sách đã tạo ra nó; có giữ một mẫu nằm ngoài chính sách
- [ ] Release ghim dữ liệu, code và quy tắc hiển thị cùng nhau, và rollback cùng nhau

---

*Bản dịch tiếng Việt của bài học cùng tên. Tổng hợp từ series Data Architecture của TechCraft, phần P19
([collection](https://www.patreon.com/collection/2451327)). Từ bài viết: AI-ready như một contract chứ
không phải một định dạng lưu trữ, model vỡ nợ được huấn luyện trên tình trạng quá hạn xảy ra sau quyết
định, tính đúng đắn theo thời điểm và các kiểu leakage thường gặp từ join với trạng thái hiện tại, tách
riêng các thời điểm hiệu lực, được biết, quyết định, quan sát và độ chín của label, một điều kiện
known-at trên các phép join as-of, độ lệch giữa huấn luyện và phục vụ cùng sự tương đương về hành vi,
feature store phân phối các định nghĩa sai một cách nhất quán, các trạng thái label gồm pending và
censored, vòng phản hồi từ một chính sách cũ, một đợt audit tương đương với các khác biệt được phân loại
và các điểm chưa rõ chặn release, và một manifest tái lập kèm một đơn vị rollback chung. Phần của
repository này: ví dụ onboarding và các ngày tháng, phép join bitemporal viết dựa trên
[dữ liệu thời gian](temporal-data.md) và được kiểm thử trên một fixture, `LEFT JOIN` cùng số đếm row
không khớp, lưu ý về mốc cắt, mẫu ngẫu nhiên nằm ngoài chính sách, và checklist. Các điều kiện as-of và
đơn vị rollback của bài viết nằm trong các hình ảnh chưa được đọc.*
