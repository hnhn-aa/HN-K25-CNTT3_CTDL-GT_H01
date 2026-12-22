# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên: Bùi Hữu Nhân**
- **Lớp: CNTT3**
- **Link repository:[github.com/hnhn-aa/HN-K25-CNTT3_CTDL-GT_H01.git](https://github.com/hnhn-aa/HN-K25-CNTT3_CTDL-GT_H01.git)**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini): Gemini**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng: [share.gemini.google/GkYZpBEoaB4a](https://share.gemini.google/GkYZpBEoaB4a)**

## 4.6. Đơn giặt rời hàng chờ

> Chấm trực tiếp trên file cleanpro/hang_doi.py (phương thức roi_hang).

- [X] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file cleanpro/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
2 passed in 0.02s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("DG-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có DG-111, đơn giặt đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng DG-111, DG-222, DG-333; đơn giặt cuối rời hàng, sau đó thêm DG-444
   roi_hang trả True; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm DG-444: to_list() = ['DG-111', 'DG-222', 'DG-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng DG-111, DG-222; gọi roi_hang("DG-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp                                                        | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
| -------------------------------------------------------------------- | --------------------------- | ------------------ |
| TH1. Hàng rỗng                                                     | Đúng                      |                    |
| TH2. Hàng chỉ có 1 đơn giặt, đơn giặt đó rời hàng       | Đúng                      |                    |
| TH3. Đơn giặt cuối rời hàng, sau đó thêm 1 đơn giặt mới | Đúng                      |                    |
| TH4. Mã đơn giặt không có trong hàng                          | Đúng                      |                    |

### b) Độ phức tạp của roi_hang

| Bước                                                              | Độ phức tạp (xấu nhất) | Lý do (một câu)                                                                                                                               |
| ------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Tìm node có giá trị value                                       | O(n)                         | Trong trường hợp xấu nhất (node ở cuối hàng hoặc không tồn tại), phải duyệt tuần tự tối đa n node từ `head` đến `tail`. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1)                         | Chỉ cần cập nhật lại liên kết `prev.next = curr.next` (cùng `head`/`tail` nếu ở đầu/cuối) và giảm `_size`.                |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không giảm, độ phức tạp tổng thể vẫn là O(n). Vì bước tốn thời gian nhất là tìm node có giá trị `value` vẫn phải duyệt tuần tự qua tối đa n node.
