# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Lê Vân Anh
- **Lớp:** CNTT 1
- **Link repository:** https://github.com/lva130907-png/HN-K25-CNTT01_CTDL-GT_H01/
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):**

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_may | O(n) | Duyệt tuần tự tối đa n máy. |
| loc_trung | O(n²) | `not in` trên list là O(n), lặp n lần. |
| goi_het | O(n²) | `pop(0)` dồn cả list là O(n), lặp n lần. |

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] huy_bao_hanh
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
la_doi_xung("PP")

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân

Mã độ dài chẵn bị cắt dần về chuỗi rỗng "", mà điều kiện dừng chỉ xét `len(ma) == 1` nên `ma[0]` lỗi; sửa thành `len(ma) <= 1`.