# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Khởi tạo: total = sum(counts\[:3\]) = 40 + 55 + 70 = 165, result = \[165\].

| i | counts\[i\] | total sau vòng | Tổng đúng của cửa sổ |
| --- | --- | --- | --- |
| 3 | 120 | 285 | 280 (\[70, 120, 90\]) |
| 4 | 90 | 375 | 270 (\[120, 90, 60\]) |
| 5 | 60 | 435 | 180 (\[90, 60, 30\]) |
| 6 | 30 | 465 | 175 (\[60, 30, 85\]) |
| 7 | 85 | 550 | (hết cửa sổ độ dài 3) |

(Ghi chú: về mặt chạy tay range(3, 8) tạo 5 lần lặp nên result có 6 phần tử \[165, 285, 375, 435, 465, 550\]; phần log mẫu trong đề hiển thị 6 giá trị 55.0 95.0 125.0 145.0 155.0 183.3 là do lệch với cài đặt vòng lặp hiện tại.)

## 2. Lỗi làm tổng chỉ tăng

* Dòng gây lỗi: total += counts\[i\] (thiếu - counts\[i - k\]).
* Trái với giải thuật: Trái với Bước 3 của đặc tả ("cộng giờ mới và trừ giờ vừa ra khỏi cửa sổ", tức total += counts\[i\] - counts\[i - k\]).
* Ở vòng i = 3: Giờ đáng lẽ phải bị trừ là counts\[i - k\] = counts\[0\] = 40.

## 3. Vì sao k = 8 vẫn đúng

* Với n = 8 và k = 8, counts\[:8\] đã bao trùm toàn bộ mảng nên total = sum(counts\[:8\]) = 550 ngay từ đầu.
* Vòng lặp for i in range(8, 8) không chạy lần nào nên lỗi thiếu trừ counts\[i - k\] không được kích hoạt.
* Bài học chọn dữ liệu thử: Test chỉ có một cửa sổ phủ hết dữ liệu (k = n) không kiểm tra được logic trượt cửa sổ; cần bổ sung test có nhiều bước trượt (1 < k < n), trường hợp biên (k > n, mảng rỗng, k <= 0) và đối chiếu ngẫu nhiên với sum(counts\[i:i + k\]).

## 4. k lớn hơn số giờ

* Mã hiện tại trả về gì và vì sao: Trong Python, slice counts\[:9\] không báo lỗi mà trả về toàn bộ 8 phần tử (total = 550), range(9, 8) rỗng nên trả \[550\], dẫn đến trung bình 550 / 9 = 61.1.
* Theo đặc tả: Phải trả \[\] (để average_line in (không đủ dữ liệu)).
* Vì sao \[\] hợp lý hơn báo lỗi: k > len(counts) là tình huống không đủ cửa sổ hợp lệ (dữ liệu hợp lệ nhưng ngắn hơn kích thước cửa sổ), không phải lỗi tham số sai kiểu/miền giá trị như k <= 0; trả danh sách rỗng giúp tầng hiển thị xử lý gọn gàng.

## 5. k = 0

* Lỗi ZeroDivisionError phát sinh ở đâu: Phát sinh trong moving_average tại biểu thức total / k.
* Vì sao nên báo ValueError ngay trong window_sums: window_sums là hàm kiểm soát tiền điều kiện của cửa sổ trượt; bắt k <= 0 sớm giúp fail-fast, tránh tính toán vô nghĩa và không rò rỉ lỗi chia cho 0 từ tầng tính trung bình.

## 6. Chạy tay sau khi sửa (k = 3)

* Sáu tổng cửa sổ: \[165, 245, 280, 270, 180, 175\].
* Trung bình tương ứng: 55.0, 81.7, 93.3, 90.0, 60.0, 58.3.
* Trung bình cao nhất: 93.3 (tổng 280, tức 280 / 3), rơi vào 3 giờ liên tiếp h = 2, 3, 4 (\[70, 120, 90\]).

## 7. Số phép tính và độ phức tạp

Với n = 200.000, k = 50.000 (số cửa sổ n - k + 1 = 150.001):

* Tính lại từ đầu (sum(counts\[i:i+k\])): Khoảng (n - k + 1) \* k ≈ 7,5 × 10^9 phép cộng; độ phức tạp $O(n \cdot k)$.
* Cửa sổ trượt: Khoảng k + 2 \* (n - k) = 350.000 phép cộng/trừ (khoảng \~3,5 × 10^5 thao tác); độ phức tạp $O(n)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| --- | --- | --- |
| counts = \[40, 55, 70, 120, 90, 60, 30, 85\], k = 1 | window_sums -> \[40, 55, 70, 120, 90, 60, 30, 85\]; average_line -> TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0 | Khớp kết quả mong đợi |
| counts = \[40, 55, 70, 120, 90, 60, 30, 85\], k = 8 (n) | window_sums -> \[550\]; average_line -> TB 8 giờ: 68.8 | Khớp kết quả mong đợi |
| counts = \[40, 55, 70, 120, 90, 60, 30, 85\], k = 9 (n + 1) | window_sums -> \[\]; average_line -> TB 9 giờ: (không đủ dữ liệu) | Khớp kết quả mong đợi |
| counts = \[\], k = 1 (dãy rỗng) | window_sums -> \[\]; moving_average -> \[\] | Khớp kết quả mong đợi |
| counts = \[40, 55, 70, 120, 90, 60, 30, 85\], k = 0 | ValueError("k phải lớn hơn 0") (in Lỗi: k phải lớn hơn 0) | Khớp kết quả mong đợi |
