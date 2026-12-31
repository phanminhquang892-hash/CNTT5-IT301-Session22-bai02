# Phân tích và thiết kế: ghép phụ kiện theo ngân sách FPT Shop

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem danh mục | Không | Danh sách và số món | Có 0 phụ kiện nếu rỗng |
| Ghép đúng | Ngân sách (int) | Cặp món và số bước | Không có hai món nào vừa đúng nếu thiếu món hoặc không có cặp |
| Ghép sát | Ngân sách (int) | Cặp món và tiền dư | Không đủ mua hai món nếu không có cặp |
| Thêm | Giá, mã, tên (str) | Mã và vị trí từ 1 | Báo lỗi nếu giá sai, mã sai, mã trùng hoặc tên sai |
| Thoát | 5 | Số phụ kiện và lời chào | Lựa chọn ngoài 1–5 báo không hợp lệ |

Hai món cùng giá vẫn ghép được nếu khác vị trí, số tiền sai báo lỗi theo đề

## 2. Luồng chương trình

Khởi tạo danh mục và tập mã → In menu → Nhập lựa chọn → Gọi hàm tương ứng → In kết quả hoặc lỗi → Quay lại menu, chọn 5 thì thoát

## 3. Các bước, lưu đồ của exact_pair; chạy tay

- B1: Đặt lo = 0, hi = n - 1, steps = 0
- B2: Nếu lo >= hi thì trả None và steps
- B3: Tính tổng hai giá và tăng steps
- B4: Nếu tổng bằng ngân sách thì trả cặp và steps, nếu nhỏ hơn tăng lo, nếu lớn hơn giảm hi rồi quay lại B2

```mermaid
flowchart TD
 A[Bắt đầu] --> B[Khởi tạo lo, hi, steps]
 B --> C{lo < hi?}
 C -- Không --> D[Trả None và steps]
 C -- Có --> E[Tính tổng, tăng steps]
 E --> F{Tổng bằng ngân sách?}
 F -- Có --> G[Trả cặp và steps]
 F -- Không --> H{Tổng nhỏ hơn ngân sách?}
 H -- Có --> I[Tăng lo]
 H -- Không --> J[Giảm hi]
 I --> C
 J --> C
```

Ngân sách 800.000đ

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 | 7 | 980000 | Lớn | hi giảm |
| 2 | 0 | 6 | 740000 | Nhỏ | lo tăng |
| 3 | 1 | 6 | 800000 | Bằng | Dừng |

Ngân sách 180.000đ

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 | 7 | 980000 | Lớn | hi giảm |
| 2 | 0 | 6 | 740000 | Lớn | hi giảm |
| 3 | 0 | 5 | 580000 | Lớn | hi giảm |
| 4 | 0 | 4 | 480000 | Lớn | hi giảm |
| 5 | 0 | 3 | 340000 | Lớn | hi giảm |
| 6 | 0 | 2 | 340000 | Lớn | hi giảm |
| 7 | 0 | 1 | 240000 | Lớn | hi giảm |

lo gặp hi nên không có cặp

## 4. Vì sao bỏ được một món

Danh mục xếp tăng theo giá nên nếu tổng nhỏ hơn ngân sách thì ghép lo với món nào còn lại cũng không đủ, bỏ lo

Nếu tổng lớn hơn ngân sách thì ghép hi với món nào còn lại cũng vượt, bỏ hi

## 5. Thiết kế closest_pair; chạy tay 1.000.000đ

Nếu tổng vượt ngân sách thì giảm hi, nếu không vượt thì cập nhật cặp tốt nhất khi tổng lớn hơn kỷ lục rồi tăng lo để tìm tổng lớn hơn, bằng ngân sách thì dừng

| lo | hi | Tổng | Kỷ lục | Dịch |
|---|---|---|---|---|
| 0 | 7 | 980000 | 980000 | lo tăng |
| 1 | 7 | 1040000 | 980000 | hi giảm |
| 1 | 6 | 800000 | 980000 | lo tăng |
| 2 | 6 | 900000 | 980000 | lo tăng |
| 3 | 6 | 900000 | 980000 | lo tăng |
| 4 | 6 | 1040000 | 980000 | hi giảm |
| 4 | 5 | 880000 | 980000 | lo tăng |

Chọn FS204 và FS205, còn dư 20.000đ

## 6. Big-O

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| exact_pair | O(n) | O(1) |
| closest_pair | O(n) | O(1) |
| add_item | O(n) do dịch phần tử khi chèn | O(1) phụ cho một lần thêm, tập mã lưu O(n) |
| Thử mọi cặp | O(n²) | O(1) |

Tìm vị trí chèn bằng bisect_left mất O(log n), kiểm tra tập mã trung bình O(1)

Với 300000 món, thử mọi cặp cần 44999850000 lần tính tổng, hai con trỏ tối đa 299999 lần

Kiểm thử gốc đạt 4/4 mục, danh mục 300000 món đạt giới hạn 2 giây trong môi trường kiểm thử
