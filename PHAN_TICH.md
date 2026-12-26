# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Không nhập thêm | Mỗi bưu cục một dòng `<stt>. <tên>: <số lượng> bưu phẩm` | Danh sách rỗng thì không in dòng nào; không sửa dữ liệu |
| 2. Nhận bưu phẩm | `office_text: str`, `code: str`, `time_text: str` | `Đã nhận <MÃ> tại bưu cục <tên>` | Kiểm tra theo đúng thứ tự: `Bưu cục phải từ 1 đến <k>` → `Mã bưu phẩm phải có dạng VP và 4 chữ số` → `Mã bưu phẩm đã có: <mã>` → `Giờ phải có dạng HH:MM từ 06:00 đến 21:00` → `Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)` |
| 3. Xem bảng kê chung | Không nhập thêm | Các dòng `<stt>. <giờ> \| <mã>` và dòng `Tổng <n> bưu phẩm, <c> phép so sánh` | Không có / rỗng: `Tổng 0 bưu phẩm, 0 phép so sánh`; cùng giờ: bưu cục đứng trước đi trước; không sửa dữ liệu bưu cục |
| 4. Xem bưu phẩm trong khung giờ | `start_text: str`, `end_text: str` | Các dòng bưu phẩm có giờ trong `[start, end]` | Sai giờ: `Giờ phải có dạng HH:MM từ 06:00 đến 21:00`; khung ngược: `Giờ bắt đầu không được muộn hơn giờ kết thúc`; rỗng: `Không có bưu phẩm trong khung giờ này` |
| 5. Thoát | Lựa chọn `"5"` | `Tạm biệt!` | Lựa chọn khác `1-5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `offices = make_offices()`.
2. Lặp vô hạn:
   - Gọi `show_menu()`, đọc `choice`.
   - `"1"`: in tên và số lượng bưu phẩm từng bưu cục.
   - `"2"`: đọc số bưu cục, mã, giờ; gọi `add_parcel(...)`, bắt `ValueError` và in `Lỗi: <thông báo>`.
   - `"3"`: gọi `merge_all(offices)`, in các dòng bằng `show_rows(rows)` và dòng tổng số bưu phẩm + số phép so sánh.
   - `"4"`: đọc giờ bắt đầu, giờ kết thúc; gọi `in_window(...)`; nếu rỗng thì in `Không có bưu phẩm trong khung giờ này`; bắt `ValueError` và in `Lỗi: <thông báo>`.
   - `"5"`: in `Tạm biệt!` rồi `break`.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật `merge_all`
- **B1:** Khởi tạo `result = []`, `total_comparisons = 0`.
- **B2:** Duyệt từng cặp `(ten, parcels)` trong `offices`:
  - Gọi `result, cmp_count = merge_two(result, parcels)` (trộn hai danh sách đã sắp xếp theo giờ bằng hai chỉ số `i`, `j`; tạo list mới).
  - Cộng `total_comparisons += cmp_count`.
- **B3:** Trả về `(result, total_comparisons)`.

### Lưu đồ
```mermaid
flowchart TD
    A["Bắt đầu: result = [], total = 0"] --> B{"Còn bưu cục chưa trộn?"}
    B -- Có --> C["Lấy danh sách parcels của bưu cục tiếp theo"]
    C --> D["result, c = merge_two(result, parcels)"]
    D --> E["total += c"]
    E --> B
    B -- Không --> F["Trả về (result, total)"]
```

### Chạy tay trên dữ liệu mẫu
Dữ liệu:
- Bưu cục 1 (Cầu Giấy): `[("07:10", "VP1001"), ("08:40", "VP1004"), ("10:05", "VP1007")]`
- Bưu cục 2 (Hà Đông): `[("07:10", "VP1002"), ("09:00", "VP1005")]`
- Bưu cục 3 (Long Biên): `[("06:55", "VP1003"), ("08:40", "VP1006"), ("11:30", "VP1008")]`

| Bước | Bưu cục trộn vào | Kết quả sau khi trộn | Số phép so sánh lần này | Tổng lũy kế |
|---|---|---|---|---|
| 1 | Cầu Giấy | `VP1001, VP1004, VP1007` | `0` (vì `result` ban đầu rỗng) | `0` |
| 2 | Hà Đông | `VP1001, VP1002, VP1004, VP1005, VP1007` | `4` (`07:10<=07:10`, `08:40<=07:10`, `08:40<=09:00`, `10:05<=09:00`) | `4` |
| 3 | Long Biên | `VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008` | `7` (`07:10<=06:55`, `07:10<=08:40`, `07:10<=08:40`, `08:40<=08:40`, `09:00<=08:40`, `09:00<=11:30`, `10:05<=11:30`) | `11` |

## 4. Quy định cùng giờ

Trong `merge_two(left, right)`:
- Điều kiện `if left[i][0] <= right[j][0]:` luôn ưu tiên phần tử bên `left` khi hai giờ nhận bằng nhau.
- Trong `merge_all(offices)`, mỗi lần trộn đều đặt `result` (chứa các bưu cục đứng trước) làm `left` và bưu cục mới (đứng sau) làm `right`.
- Do đó, với mọi hai bưu phẩm cùng giờ từ hai bưu cục khác nhau, bưu phẩm thuộc bưu cục đứng trước trong `offices` luôn nằm trong `left` ở lần trộn giữa chúng và được chèn trước. Tính ổn định này được bảo toàn qua mọi lượt trộn.

## 5. Chi phí khi có k bưu cục

- Giả sử có `k` bưu cục, mỗi bưu cục có `m` bưu phẩm.
- Khi trộn lần lượt:
  - Lần 1: chép `m` phần tử.
  - Lần 2: chép `2m` phần tử.
  - ...
  - Lần `k`: chép `k·m` phần tử.
- Tổng số phần tử được chép là:
  $$m + 2m + \dots + km = m \cdot \frac{k(k + 1)}{2} \approx \frac{k^2 \cdot m}{2}$$
- **Cách cải thiện:** thay vì trộn tuần tự từng bưu cục vào kết quả đang lớn dần, có thể **trộn theo cặp (chia để trị)** giống Merge Sort — ghép 2 bưu cục thành 1 nhóm, lặp qua $\log_2 k$ tầng. Khi đó tổng số phần tử được chép chỉ còn khoảng $O(k \cdot m \cdot \log k)$, giảm đáng kể khi `k` lớn. (Hoặc dùng `heapq` min-heap kích thước `k` cũng đạt $O(k \cdot m \cdot \log k)$.)
