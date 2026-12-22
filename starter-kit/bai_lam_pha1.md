
# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Bùi Hữu Nhân
- **Lớp:** CNTT3
- **Link repository:** https://github.com/hnhn-aa/HN-K25-CNTT3_CTDL-GT_H01.git
- **Hệ điều hành (Windows/macOS):** Windows 11
- **Phiên bản Python (gõ `python --version`):** Python 3.14.5

## 4.1. Phân tích độ phức tạp

| Hàm         | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                                                                            |
| ------------ | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| tim_don_giat | O(n)                                    | Vòng lặp `for` duyệt tối đa n đơn giặt trong danh sách khi đơn giặt cần tìm nằm ở cuối hoặc không tồn tại.             |
| loc_trung    | O(n^2)                                  | Vòng lặp `for` chạy n lần và bên trong kiểm tra `not in ket_qua` trên `list` (duyệt tuyến tính tối đa n phần tử).        |
| goi_het      | O(n^2)                                  | Vòng lặp `while` chạy n lần và mỗi lần gọi `ds_cho.pop(0)` trên `list` phải dịch chuyển các phần tử còn lại mất O(n). |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X] enqueue
- [X] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [X] huy_nhan
- [X] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [X] hoan_tac đẩy thao tác vào _lam_lai
- [X] lam_lai
- [X] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
"ABBA" (hoặc chuỗi rỗng "")
```
