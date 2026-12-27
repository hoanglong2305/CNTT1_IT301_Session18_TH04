# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | `"1"` (`str`) | `<số>. <tên>: <sl> bưu phẩm` | Bưu cục rỗng: `0 bưu phẩm` |
| 2. Nhận bưu phẩm | `"2"`, `office_text`, `code`, `time_text` (`str`) | `Đã nhận <MÃ> tại bưu cục <tên>` | Kiểm tra đúng thứ tự: `Lỗi: Bưu cục phải từ 1 đến <k>` → `Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số` → `Lỗi: Mã bưu phẩm đã có: <MÃ>` → `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00` → `Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)` |
| 3. Xem bảng kê chung | `"3"` (`str`) | Từng dòng `<stt>. <HH:MM> \| <MÃ>` và `Tổng <n> bưu phẩm, <c> phép so sánh` | Rỗng hết: `Tổng 0 bưu phẩm, 0 phép so sánh`. 1 bưu cục: trả list mới. Không sửa dữ liệu gốc; không dùng `sort()`/`sorted()`. 20 bưu cục, 40.000 bưu phẩm < 3s |
| 4. Xem theo khung giờ | `"4"`, `start_text`, `end_text` (`str`) | Các dòng `<stt>. <HH:MM> \| <MÃ>` với `start <= giờ <= end` | Sai giờ: `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`. Ngược giờ: `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`. Không có: `Không có bưu phẩm trong khung giờ này` |
| 5. Thoát / Menu sai | `"5"` hoặc chuỗi khác (`str`) | `Tạm biệt!` (dừng lặp) | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `offices = make_offices()`.
2. Lặp: in menu → đọc `choice`:
   - `1`: in số bưu phẩm từng bưu cục.
   - `2`: nhập bưu cục, mã, giờ → gọi `add_parcel`; bắt `ValueError` in `Lỗi: ...`.
   - `3`: gọi `merge_all` → in danh sách và tổng bưu phẩm, phép so sánh.
   - `4`: nhập giờ đầu/cuối → gọi `in_window`; rỗng thì báo không có, bắt `ValueError` in `Lỗi: ...`.
   - `5`: in `Tạm biệt!` rồi thoát.
   - Khác: báo lựa chọn không hợp lệ.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

**Giải thuật `merge_all(offices)`:**
1. Khởi tạo `merged = []`, `total_comparisons = 0`.
2. Với từng bưu cục `parcels` trong `offices`:
   - Gọi `merge_two(merged, parcels)`: dùng hai con trỏ `i, j`; mỗi vòng tăng bộ đếm so sánh, nếu `left[i][0] <= right[j][0]` lấy `left[i]` ngược lại lấy `right[j]`; xong vòng lặp thì chép phần còn lại vào list mới.
   - Cập nhật `merged` và cộng dồn số phép so sánh.
3. Trả `(merged, total_comparisons)`.

```mermaid
flowchart TD
    A["Bắt đầu: merged = [], total = 0"] --> B{"Còn bưu cục?"}
    B -- "Có" --> C["Lấy parcels kế tiếp; out = [], i = j = c = 0"]
    C --> D{"i < len(merged) và j < len(parcels)?"}
    D -- "Có" --> E["c += 1; giờ merged[i] <= parcels[j]?"]
    E -- "Đúng" --> F["out.append(merged[i]); i += 1"]
    E -- "Sai" --> G["out.append(parcels[j]); j += 1"]
    F --> D
    G --> D
    D -- "Không" --> H["Chép phần còn lại; merged = out; total += c"]
    H --> B
    B -- "Không" --> I["Trả (merged, total)"]
```

**Chạy tay trên `make_offices()`:**
- **Sau bưu cục 1 (Cầu Giấy):** `[]` trộn `[VP1001, VP1004, VP1007]`
  → `[07:10 VP1001, 08:40 VP1004, 10:05 VP1007]` (**0** phép so sánh; tổng **0**).
- **Sau bưu cục 2 (Hà Đông):** trộn thêm `[07:10 VP1002, 09:00 VP1005]` (4 lần so sánh: `07:10<=07:10`, `08:40<=07:10`, `08:40<=09:00`, `10:05<=09:00`, chép `VP1007`)
  → `[07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 09:00 VP1005, 10:05 VP1007]` (**4** phép so sánh; tổng **4**).
- **Sau bưu cục 3 (Long Biên):** trộn thêm `[06:55 VP1003, 08:40 VP1006, 11:30 VP1008]` (7 lần so sánh, chép `VP1008`)
  → `[06:55 VP1003, 07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 08:40 VP1006, 09:00 VP1005, 10:05 VP1007, 11:30 VP1008]` (**7** phép so sánh; tổng **11**).

## 4. Quy định cùng giờ

- `merge_all` duyệt từ trái sang phải nên các bưu cục đứng trước luôn nằm ở `left`, bưu cục mới luôn nằm ở `right`.
- Trong `merge_two`, điều kiện `<=` chọn `left` trước khi hai giờ bằng nhau. Nếu dùng `<`, phần tử bên `right` (bưu cục sau) sẽ bị đưa lên trước.
- Kết hợp cả hai đảm bảo bưu phẩm cùng giờ từ bưu cục trước luôn đi trước.

## 5. Chi phí khi có k bưu cục

Với $k$ bưu cục, mỗi bưu cục $m$ phần tử, trộn lần lượt sẽ chép:
$$m + 2m + \dots + km = \frac{k(k+1)}{2} \cdot m \approx \frac{k^2 \cdot m}{2}$$

**Gợi ý tối ưu hơn:** trộn theo cặp (chia để trị) để giảm số phần tử chép xuống cỡ $k \cdot m \cdot \log_2 k$ (hoặc dùng Min-Heap kích thước $k$ để mỗi phần tử chỉ chép 1 lần).
