# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

Đầu vào: prices = [259, 99, 149, 389, 129, 99, 459, 75, 199], k = 3 (len(prices) = 9, i chạy 0, 1, 2).

| Lượt | min_index | List sau lượt |
|---|---|---|
| Ban đầu | — | [259, 99, 149, 389, 129, 99, 459, 75, 199] |
| i = 0 (tìm min trong 0..8) | 7 (giá 75, đổi prices[0] với prices[7]) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| i = 1 (tìm min trong 1..8) | 1 (giá 99, đổi prices[1] với chính nó) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| i = 2 (tìm min trong 2..8) | 5 (giá 99, đổi prices[2] với prices[5]) | [75, 99, 99, 389, 129, 149, 459, 259, 199] |

Vì sao kết quả [75, 99, 99] đúng mà trang shop vẫn bị lỗi?
Vì sau 3 lượt Selection sort, 3 phần tử đầu đúng là 3 giá nhỏ nhất ([75, 99, 99]) nên return prices[:3] trả đúng giá trị cho dải "Giá tốt". Tuy nhiên, hàm lại đổi chỗ trực tiếp trên chính list prices gốc thay vì một bản sao, nên list gốc của trang shop đã bị xáo trộn từ [259, 99, 149, 389, 129, 99, 459, 75, 199] thành [75, 99, 99, 389, 129, 149, 459, 259, 199].

## 2. Lỗi đổi list gốc

- Dòng gây lỗi: dòng 9 trong gia_tot.py (mã gốc), thực hiện hoán đổi trực tiếp trên tham số prices:
  python
  prices[i], prices[min_index] = prices[min_index], prices[i]
  
- Cách sửa mà vẫn giữ đúng giải thuật: Sao chép list trước khi sắp xếp bằng result = prices.copy(), sau đó chạy tối đa k lượt Selection sort trên result và trả về result[:k]. List prices gốc hoàn toàn không bị thay đổi.

## 3. Lỗi với k âm

- Với k = -2, vòng for i in range(-2): chạy mấy lượt?
  0 lượt (trong Python, range(-2) là rỗng).
- prices[:-2] trả về gì?
  Trong Python, lát cắt có chỉ số âm đếm ngược từ cuối list nên prices[:-2] bỏ 2 phần tử cuối và trả về toàn bộ các phần tử còn lại. Trong kịch bản, vì lần gọi cheapest_k(prices, 3) trước đó đã làm biến đổi prices thành [75, 99, 99, 389, 129, 149, 459, 259, 199], nên prices[:-2] trả về 7 giá: [75, 99, 99, 389, 129, 149, 459].
- Vì sao k = 0 lại tình cờ đúng?
  Vì range(0) cũng chạy 0 lượt, và lát cắt prices[:0] trả về list rỗng [] (chỉ tình cờ đúng với đặc tả "tắt dải Giá tốt", trong khi k âm lại sai).
- Cách sửa: Chặn ngay đầu hàm bằng if k <= 0 or not prices: return [].

## 4. Lỗi khi k lớn hơn số món

Với list 4 món [120, 80, 95, 60] (chỉ số hợp lệ 0..3) và k = 10:
- Các lượt i = 0, 1, 2, 3 chạy xong bình thường, list thành [60, 80, 95, 120].
- Lỗi xảy ra ở lượt i = 4, tại dòng 9 của mã gốc:
  python
  prices[i], prices[min_index] = prices[min_index], prices[i]
  
- Vì sao?
  Ở lượt i = 4, min_index = 4, vòng lặp trong range(5, 4) rỗng nên không chạy lệnh if (dòng 7). Thoát vòng trong, dòng 9 truy cập prices[4] vượt quá chỉ số lớn nhất (3) của list 4 phần tử → gây IndexError: list index out of range.
- Cách sửa: Giới hạn số lượt lặp không vượt quá len(result) - 1: limit = min(k, len(result) - 1) (với k <= 0 or not prices đã trả về [] ở đầu hàm).

## 5. Số phép so sánh của k lượt

Với n món và k lượt (0 < k < n):
- Lượt i = 0 so sánh n - 1 lần; lượt i = 1 so sánh n - 2 lần; ...; lượt i = k - 1 so sánh n - k lần.
- Công thức tổng số phép so sánh:
  (n - 1) + (n - 2) + ... + (n - k) = k × (2n - k - 1) / 2
  (Nếu k >= n - 1, hàm chỉ chạy n - 1 lượt và tốn n × (n - 1) / 2 phép so sánh.)

Tính cho n = 2.000, k = 5:
- Chạy k = 5 lượt: 1.999 + 1.998 + 1.997 + 1.996 + 1.995 = 5 × 3.994 / 2 = 9.985 phép so sánh.
- Xếp cả list (n - 1 = 1.999 lượt): 2.000 × 1.999 / 2 = 1.999.000 phép so sánh.
- So sánh: Chạy 5 lượt tốn ít hơn khoảng 200,2 lần (chỉ bằng khoảng 0,5% số phép so sánh của việc xếp toàn bộ list).

## 6. Khi nào chạy k lượt

- Nên chạy k lượt Selection sort khi k nhỏ hơn rất nhiều so với n (ví dụ shop có hàng nghìn món nhưng dải "Giá tốt" chỉ hiển thị k = 3..6 món): chi phí gần với O(k × n), tiết kiệm rất nhiều công so sánh và đổi chỗ so với xếp cả list O(n²).
- Có khi nào hai cách tốn như nhau không?
  Có. Khi k >= n - 1 (tức k = n - 1, k = n hoặc k > n), cả hai cách đều chạy đủ n - 1 lượt và tốn đúng n × (n - 1) / 2 phép so sánh như nhau. Ngoài ra, nếu k xấp xỉ n (ví dụ k ≈ n / 2 trở lên), chạy k lượt cũng không tiết kiệm đáng kể (vẫn là O(n²)).

## 7. Bộ nhớ phụ

- Sau khi sửa, bộ nhớ phụ là bao nhiêu theo n?
  O(n) — do result = prices.copy() tạo một bản sao đầy đủ n phần tử của prices, cộng thêm lát cắt result[:k] trả về k phần tử (với k <= n, tổng vẫn là O(n)).
- Ý tưởng giữ list gốc mà không chép cả list:
  - Duy trì một list kết quả riêng tối đa k phần tử (hoặc max-heap kích thước k), duyệt qua prices chỉ đọc mà không sửa nó: khi list kết quả chưa đủ k phần tử thì chèn vào đúng thứ tự; khi đã đủ k phần tử và gặp giá nhỏ hơn phần tử lớn nhất hiện tại thì thay thế phần tử lớn nhất đó rồi sắp xếp lại trong phạm vi k phần tử. Cách này chỉ dùng O(k) bộ nhớ phụ.
  - Hoặc chạy k lượt tìm giá nhỏ nhất trong prices kèm theo một tập k chỉ số đã chọn để bỏ qua ở các lượt sau — cũng chỉ tốn O(k) bộ nhớ phụ thay vì O(n).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| 1. List rỗng: prices = [], k = 3 | Trả []; prices gốc giữ nguyên [] | Trả []; prices gốc không đổi (True) — Đạt |
| 2. k = 0: prices = [259, 99, 149], k = 0 | Trả []; prices gốc giữ [259, 99, 149] | Trả []; prices gốc không đổi (True) — Đạt |
| 3. k âm: prices = [259, 99, 149], k = -2 | Trả []; prices gốc giữ [259, 99, 149] | Trả []; prices gốc không đổi (True) — Đạt |
| 4. k lớn hơn số món: prices = [120, 80, 95, 60], k = 10 | Trả [60, 80, 95, 120]; prices gốc giữ [120, 80, 95, 60] | Trả [60, 80, 95, 120]; prices gốc không đổi (True) — Đạt |
| 5. Giá trùng nhau: prices = [150, 99, 200, 99, 75, 99], k = 3 | Trả [75, 99, 99]; prices gốc giữ [150, 99, 200, 99, 75, 99] | Trả [75, 99, 99]; prices gốc không đổi (True) — Đạt |
