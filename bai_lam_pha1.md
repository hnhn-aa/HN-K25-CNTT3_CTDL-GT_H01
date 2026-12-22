# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên: Bùi Hữu Nhân**
- **Lớp: CNTT3**
- **Link repository:**
- **Hệ điều hành (Windows/macOS): Window 11**
- **Phiên bản Python (gõ `python --version`): Python 3.14.5**

## 4.1. Phân tích độ phức tạp

| Hàm         | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                                                                                                              |
| ------------ | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| tim_don_giat | O(n)                                    | Khi tìm đơn giặt thì cần duyệt để tìm ra đơn đúng. Trường hợp xấu nhất là đơn giặt nằm ở cuối mảng nên độ phức tạp là O(n)                     |
| loc_trung    | O(n)                                    | Khi thêm bỏ trùng thì cần loại bỏ các mã đơn giặt bị ghi trùng. Trường hợp xấu nhất là không có mã đơn nào bị trùng nên độ phức tạp là O(n)   |
| goi_het      | O(n)                                    | Khi gọi đơn giặt vào để giặt thì cần gọi lệnh để xóa đầu mảng rồi dịch chuyển từng phần tử ở sau lên trước 1 vị trí nên độ phức tạp là O(n) |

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
"ABBA" (hoặc chuỗi rỗng)
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Khi hàm chạy nó sẽ so sánh 2 phần từ đầu và cuối xem có giống nhau hay không. Nếu như gặp trường hợp rỗng hoặc số phần tử là số chẵn thì nó sẽ so sánh cho đến khi số phần tử còn là 0.
