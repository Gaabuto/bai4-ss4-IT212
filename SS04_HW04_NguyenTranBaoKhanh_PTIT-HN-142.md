Đáp án lựa chọn: B
Vì sao phương án B là tối ưu nhất?
Phương án B:

"Hàm fib đệ quy trên có độ phức tạp O(2N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

Đây là prompt tốt nhất vì nó đáp ứng đầy đủ các thành phần quan trọng của một Iterative Prompt:
1. Xác định chính xác vấn đề


Chỉ rõ nguyên nhân: thuật toán đệ quy hiện tại quá chậm.


Nêu tình huống thực tế: chương trình bị treo khi n = 50.


2. Chỉ định rõ hướng giải quyết


Không yêu cầu AI "tự đoán" thuật toán.


Nêu cụ thể:


Dynamic Programming


Tabulation hoặc Memoization




3. Đưa ra mục tiêu hiệu năng cụ thể


Yêu cầu thời gian:


từ gần O(2ⁿ) xuống O(N)




Yêu cầu bộ nhớ:


O(1) hoặc O(N)




Điều này giúp AI đánh giá được chất lượng lời giải sinh ra.
4. Giữ ràng buộc kỹ thuật


Giữ nguyên kiểu trả về long.


Tránh việc AI tự ý thay đổi API hoặc thiết kế hàm.


5. Đúng tinh thần Iterative Prompting


Prompt mới dựa trên kết quả chưa tốt của lần trước.


Phân tích nhược điểm của lời giải cũ.


Đưa ra yêu cầu cải tiến có định lượng rõ ràng.



Loại trừ phương án A
Phương án A:

"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

Nhược điểm
Quá mơ hồ
Không nói rõ:


Chậm ở đâu?


Độ phức tạp hiện tại là gì?


Muốn tối ưu đến mức nào?


Không chỉ định kỹ thuật
AI có thể chọn:


Memoization


Tabulation


Matrix Exponentiation


Fast Doubling


Hoặc chỉ tối ưu nhỏ nhưng vẫn dùng đệ quy


Không có tiêu chí đánh giá
Không yêu cầu:


O(N)


O(log N)


O(1) bộ nhớ


Kết quả sinh ra có thể đúng nhưng không đạt mục tiêu mong muốn.

Loại trừ phương án C
Phương án C:

"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

Nhược điểm
Giải quyết sai nguyên nhân gốc rễ
Vấn đề nằm ở:
fib(n - 1) + fib(n - 2)
gây tính toán lặp lại rất nhiều lần.
Ví dụ:
fib(50) ├─ fib(49) └─ fib(48)
Trong đó fib(48) bị tính đi tính lại hàng triệu lần.
Song song hóa không loại bỏ được sự lặp lại này.

Parallel không làm thay đổi độ phức tạp
Thuật toán vẫn là:
O(2^N)
chỉ chia việc cho nhiều luồng.
Khi N lớn:


vẫn tốn tài nguyên


vẫn có thể treo


còn phát sinh chi phí tạo và quản lý thread



Stream API không phù hợp
Java Stream:


mạnh cho xử lý tập dữ liệu


không phải công cụ tối ưu cho bài toán Fibonacci đệ quy


Dùng Stream API ở đây thường làm code phức tạp hơn mà không giải quyết được bản chất thuật toán.

Kết luận
Phương ánĐánh giáAQuá chung chung, không có ràng buộc kỹ thuậtBTốt nhất: xác định rõ vấn đề, chỉ định DP, yêu cầu độ phức tạp cụ thể và giữ nguyên APICTập trung vào song song hóa thay vì sửa thuật toán, không giải quyết nguyên nhân gốc rễ
Đáp án đúng: B.