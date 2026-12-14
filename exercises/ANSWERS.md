# Bài làm Ngày 27 · FinOps

Họ tên:
Mã sinh viên:

> Câu trả lời dựa trên kết quả chạy bộ dữ liệu mẫu của lab.

## Bài 1 · Unit economics

1. A (Sonnet) tốn `$0.0100/call`, B (Haiku) `$0.0005/call`, nên B rẻ hơn 20 lần mỗi call. Nhưng A tốn `$0.1652/resolved ticket`, còn B `$0.6486`, tức B đắt hơn khoảng 3,93 lần trên mỗi ticket agent giải quyết. Với B, escalation chiếm `$45.00` trong tổng `$45.40` chi phí của 100 ticket, là khoản áp đảo.
2. Gọi chi phí escalation là `x`. A có tổng `$15.20` trên 92 ticket được giải quyết; B có `$0.40 + 30x` trên 70 ticket. Giải `(0.40 + 30x)/70 = 15.20/92` được `x ≈ $0.3722/escalation`.
3. Requests served và token không phản ánh số ticket được giải quyết đúng, số lần retry, tool và chi phí chuyển sang người. Model rẻ trên mỗi call vẫn có thể tốn nhiều hơn cho mỗi kết quả thành công.

## Bài 2 · Visibility & attribution

1. Trong log mẫu prod, `acme` cao nhất với `$0.1320` (40,8%), kế đến `lawfirm` `$0.1160`, `startup_x` `$0.0487`. Nhóm `(untagged)` là `$0.0270` (8,3%); khoản này chưa thể quy chắc cho tenant nên thứ hạng theo tenant có thể thiếu chi phí. Log chỉ phản ánh dữ liệu mẫu ngày 1/12, không đủ để khẳng định tổng cả tháng.
2. Gateway nên tự gắn `user_id` từ danh tính đã xác thực, `feature` từ route/endpoint đã đăng ký, và `model` từ model thực tế được router chọn. Nhờ vậy request hợp lệ luôn có metadata; chỉ báo lỗi nếu context hệ thống bắt buộc bị thiếu, không bắt người dùng tự truyền tag.
3. Nên bắt đầu bằng showback để tenant thấy mức dùng và kiểm tra phân bổ trước khi thu tiền. Rủi ro là số liệu thiếu tag hoặc mapping tenant sai làm báo cáo thiếu/nhầm chi phí; cần xử lý nhóm `(untagged)` trước chargeback.

## Bài 3 · Routing & cascade theo Pareto

1. Gate 90% chọn threshold `0.6`: resolution `90,5%`, `$0.00199/resolved`; Sonnet-only là `$0.00819/resolved`. Mức tiết kiệm theo cost per resolved ticket là khoảng `75,7%`.
2. Khi cộng `$1.50` cho mỗi ticket chưa giải quyết, lựa chọn rẻ nhất trong sweep chuyển sang threshold `1.0` (resolution `98,3%`). Chi phí thất bại trở nên lớn, nên ngưỡng cao hơn chuyển thêm ticket sang Sonnet. Ở threshold này cascade tốn khoảng `$0.03454/resolved`, hơi cao hơn Sonnet-only `$0.03413` vì vẫn trả thêm call Haiku.
3. Threshold `1.0` khiến mọi ticket gọi cả Haiku và Sonnet. Vì thế cost model là tổng hai call, cao hơn gọi Sonnet trực tiếp; ở dữ liệu mặc định `$0.00860` so với `$0.00819` mỗi resolved ticket.
4. Trước production cần đánh giá trên holdout đại diện và có nhãn, kiểm calibration của confidence theo nhóm/tác vụ/ngôn ngữ, xem resolution và latency theo phân khúc, theo dõi chi phí thực tế, rồi rollout có giám sát và khả năng rollback.

## Bài 4 · Prompt caching

1. Sonnet hòa vốn ở `20,8%` hit với TTL 5 phút và `51,3%` với TTL 1 giờ. TTL 1 giờ có write premium cao hơn; chỉ nên dùng khi prefix đủ ổn định và được tái sử dụng thường xuyên để hit rate vượt điểm hòa vốn, đồng thời cần giữ cache lâu hơn 5 phút.
2. Order ID khác nhau ở đầu prompt làm cache key/prefix thay đổi ngay từ segment đầu, nên phần system/policy/tools phía sau không còn thuộc prefix dùng chung. Các miss vẫn phải ghi prefix và chịu write premium; vì vậy cache kém hiệu quả.
3. Với request mẫu sau cache 80%, output tốn `$0.005` trong tổng `$0.01004`, khoảng `49,8%`. Đòn bẩy tiếp theo là giảm độ dài output (giới hạn câu trả lời, bỏ phần dư) hoặc dùng model rẻ hơn nếu chất lượng vẫn đạt yêu cầu.
4. (Tuỳ chọn) Không chạy thí nghiệm llama.cpp trong lab này.

## Bài 5 · Semantic-cache trap

1. Ở threshold `0.85`, có 8 hit, gồm 7 false hit: false-hit rate `87,5%`. Một false hit có thể trả trạng thái đơn, thông tin giao hàng, số điện thoại hoặc hiệu lực mã giảm giá của khách khác.
2. Với embedding trigram offline trong bài, threshold `0.95` cho 0 hit: giảm false hit bằng cách loại luôn cả hit đúng trên tập này. Threshold cao cũng không bảo đảm phân biệt các câu gần như giống nhau nhưng khác entity.
3. Entity guard không phát hiện khác biệt ngữ nghĩa không biểu diễn bằng entity chứa chữ số, như phủ định (`có`/`không`), điều kiện, hoặc ngày tháng viết bằng chữ. Cần guard theo intent/slot hay kiểm tra an toàn bổ sung.
4. Không gọi embedding API thật trong lần chạy này. Embedding ngữ nghĩa có thể tăng điểm paraphrase, nhưng near-miss vẫn rất giống về nghĩa và khác entity; do đó vùng điểm chồng lấn có thể làm bẫy nặng hơn nếu chỉ dựa vào similarity. Cần đo trên dữ liệu thật và giữ guard theo entity.

## Bài 6 · Log sampling

1. Với seed mặc định giữ `8.538/50.000` log, giảm `5,9×`. Mức này thấp hơn `10–100×` vì toàn bộ log của trace có WARN/ERROR, latency trên 10 giây hoặc cost trên `$1` được giữ; các trace tail chiếm tỷ lệ đáng kể.
2. Một bucket ổn định theo `trace_id` giữ hoặc bỏ các log thông thường của trace một cách nhất quán. Tung đồng xu riêng có thể giữ log cuối mà bỏ log mở đầu/context, làm trace khó hiểu và phân tích lỗi không tin cậy.
3. Head sampling quyết định trước khi biết kết quả cuối nên có thể bỏ trace sau đó mới phát hiện chậm hơn 10 giây hoặc cost vượt `$1`. Tail sampling đợi đủ latency/cost mới áp dụng luật giữ.
4. Tăng sampling có kiểm soát cho INFO/DEBUG của nhóm trace bình thường, ví dụ tăng tỷ lệ theo feature hoặc thời điểm debug bằng bucket xác định; đặt ngân sách event/chi phí và tự hạ tỷ lệ khi chạm trần. Giữ 100% ERROR/WARN và trace outlier.

## Bài 7 · Cut-validation gate

1. Haiku-only rẻ nhất trong bốn ứng viên (`$0.00049/resolved`, giảm khoảng 94% so với baseline) nhưng bị loại vì eval `0.818` dưới mức tối thiểu `0.90` và giảm `0.102`, vượt mức regression cho phép `0.02`.
2. Giữ một số replica warm tối thiểu hoặc pre-warm trước khung giờ dự kiến có traffic; chỉ scale phần công suất dư xuống thấp. Như vậy giảm chi phí nhưng tránh cold start làm p95 TTFT vượt `800 ms`.
3. Gate phải xác nhận thay đổi thực sự giảm cost. Ứng viên order ID lên đầu làm cost tăng từ `$0.00819` lên `$0.00910` (11%), dù các SLO khác đạt; cho qua sẽ biến một lần “cắt” thành tăng chi phí.
4. Chạy gate trong CI và trong quy trình phát hành trước khi đổi router/model/cache config. Override nên thuộc người chịu trách nhiệm FinOps và chất lượng/SRE, có lý do, phạm vi, thời hạn và theo dõi rollback rõ ràng.
