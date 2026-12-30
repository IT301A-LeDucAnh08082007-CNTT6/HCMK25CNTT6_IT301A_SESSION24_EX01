# Phân tích và thiết kế: ghép sách dùng hết phiếu quà tặng Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1. Xem sách | Không có | `<stt>. <mã> \| <tên> \| <giá>` từng dòng, cuối cùng `Có <n> cuốn` | Kho rỗng: `Có 0 cuốn` |
| 2. Tìm hai cuốn cho một phiếu | Giá trị phiếu (`str` số nguyên `1000..5000000`, có thể có dấu `.`) | `Phiếu <giá trị>: <mã> <tên> + <mã> <tên>` hoặc `Phiếu <giá trị>: không có hai cuốn nào vừa đúng` | Sai định dạng/khoảng: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 5000000`. Kho rỗng hoặc chỉ có 1 cuốn nửa giá: `không có hai cuốn nào vừa đúng` |
| 3. Tìm cho nhiều phiếu | Chuỗi các phiếu cách nhau bởi `;` (`str`) | Mỗi phiếu một dòng theo thứ tự nhập | Rỗng: `Lỗi: Chưa nhập phiếu nào`. Phiếu thứ `k` sai: `Lỗi: Phiếu thứ <k>: Số tiền phải là số nguyên từ 1000 đến 5000000` (không in dòng kết quả nào) |
| 4. Thêm sách | Mã (`str` `FH` + 3 chữ số), tên (`str` 1..40 ký tự), giá (`str`) | `Đã thêm <mã> \| <tên> \| <giá>` | Sai mã: `Lỗi: Mã sách phải có dạng FH và 3 chữ số`. Trùng mã: `Lỗi: Mã sách đã có: <mã>`. Sai tên: `Lỗi: Tên sách phải có từ 1 đến 40 ký tự`. Sai giá: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 5000000` |
| 5. Thoát | Không có | `Kho có <n> cuốn. Tạm biệt!` | Chọn menu ngoài `1-5`: `Lỗi: Vui lòng chọn từ 1 đến 5` |

## 2. Luồng chương trình

1. Khởi tạo danh sách `books = make_books()` và tập hợp mã `codes = {b[0] for b in books}`.
2. Lặp vô hạn:
   - In menu chính (`1..5`) và đọc lựa chọn.
   - Rẽ nhánh theo lựa chọn `1..5`; mọi lỗi `ValueError` từ hàm nghiệp vụ đều được bắt và in `Lỗi: <thông báo>`, không làm dừng chương trình.
   - Chọn `5` thì in câu tạm biệt và thoát vòng lặp.

## 3. Các bước và lưu đồ của `find_pair`; chạy tay phiếu 200.000đ

**Các bước của `find_pair(books, voucher)`:**
- **B1:** Khởi tạo từ điển rỗng `seen = {}` (lưu `{giá: cuốn_sách}`).
- **B2:** Duyệt từng `book` trong `books`:
  - **B2.1:** Tính `need = voucher - book[2]`.
  - **B2.2:** Nếu `need` có trong `seen`, trả về `(seen[need], book)` và kết thúc.
  - **B2.3:** Nếu `book[2]` chưa có trong `seen`, ghi `seen[book[2]] = book`.
- **B3:** Hết danh sách mà chưa tìm thấy, trả về `None`.

```mermaid
flowchart TD
    A["B1: seen = {}"] --> B{"Còn sách trong books?"}
    B -- "Không" --> C["B3: Trả về None"]
    B -- "Có" --> D["B2.1: need = voucher - book.price"]
    D --> E{"need in seen?"}
    E -- "Có" --> F["Trả về (seen[need], book)"]
    E -- "Không" --> G{"book.price not in seen?"}
    G -- "Có" --> H["seen[book.price] = book"]
    G -- "Không" --> B
    H --> B
```

**Bảng chạy tay với phiếu 200.000đ:**

| Cuốn đang xét | Giá cần tìm | Đã có trong từ điển? | Từ điển sau bước |
| --- | --- | --- | --- |
| `(FH101, Dế Mèn..., 65.000)` | `135.000` | Chưa | `{65000: FH101}` |
| `(FH102, Tuổi thơ..., 120.000)` | `80.000` | Chưa | `{65000: FH101, 120000: FH102}` |
| `(FH103, Số đỏ, 85.000)` | `115.000` | Chưa | `{65000: FH101, 120000: FH102, 85000: FH103}` |
| `(FH104, Đất rừng..., 135.000)` | `65.000` | Có (`FH101`) | Trả về `(FH101, FH104)` |

## 4. Tra trước, ghi sau; hai cuốn cùng giá

- **Vì sao phải tra trước rồi mới ghi:** Nếu ghi `seen[book[2]] = book` trước khi kiểm tra `need in seen`, với phiếu `240.000đ` khi xét `FH102 (120.000đ)`:
  1. Ghi `seen[120000] = FH102`.
  2. Tính `need = 240000 - 120000 = 120000`.
  3. Tra `120000 in seen` -> Đúng, trả về `(FH102, FH102)` (ghép một cuốn với chính nó, sai nghiệp vụ).
  Khi tra trước rồi mới ghi, ở bước `FH102`, `120000` chưa có trong `seen` nên không ghép với chính nó.
- **Vì sao hai cuốn cùng giá vẫn tìm được:** Với phiếu `170.000đ`:
  - Khi gặp `FH103 (85.000đ)`: tra `85000` chưa có, ghi `seen[85000] = FH103`.
  - Khi gặp `FH105 (85.000đ)`: tra `85000` đã có (`FH103`), trả về `(FH103, FH105)` ngay lập tức.

## 5. Số cặp của vét cạn và Big-O

- **Số cặp bản vét cạn phải thử** là $\frac{n(n-1)}{2}$:
  - Với $n = 8$ cuốn: $\frac{8 \times 7}{2} = 28$ cặp.
  - Với $n = 200.000$ cuốn: $\frac{200.000 \times 199.999}{2} = 19.999.900.000$ cặp ($\approx 2 \times 10^{10}$ cặp).
- **Độ phức tạp Big-O:**
  - Vét cạn: Thời gian $O(n^2)$, bộ nhớ phụ $O(1)$.
  - Bảng băm duyệt một lượt: Thời gian $O(n)$ (tra cứu và ghi từ điển trung bình $O(1)$), bộ nhớ phụ $O(n)$ cho từ điển `seen`.
