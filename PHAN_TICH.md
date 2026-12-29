# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Hợp lệ | Bẫy / lỗi |
|---|---|---|---|
| 1. Xem danh mục | Không nhập | In từng dòng `vị trí. mã \| tên \| giáđ`, kết thúc `Có n sản phẩm` | Danh mục rỗng thì in `Có 0 sản phẩm` |
| 2. Lọc trong khoảng | Giá từ, giá đến | `low <= giá <= high`, có tính cả hai đầu | Giá sai: `Giá phải là số nguyên từ 0 đến 200000000`; low > high: `Khoảng giá không hợp lệ: low - high`; rỗng: `Có 0 sản phẩm` |
| 2. Dưới mức | Một mức giá | Giá `< price` | Giá sai hoặc rỗng như trên |
| 2. Từ mức trở lên | Một mức giá | Giá `>= price` | Giá sai hoặc rỗng như trên |
| 2. Menu phụ | Phím 1-4 | Chọn hoặc quay lại | Phím khác: `Lựa chọn lọc phải từ 1 đến 4` |
| 3. Gợi ý ngân sách | Một mức ngân sách | In sản phẩm đắt nhất không vượt ngân sách và rẻ nhất vượt ngân sách | Không có phía nào thì in `không có` |
| 4. Thêm sản phẩm | Giá, mã, tên | Thêm đúng thứ tự `(giá, mã)`, in vị trí từ 1 | Giá, mã, trùng mã, tên sai lần lượt theo thông báo quy định |
| 5. Thoát | Không nhập | In tổng số danh mục và thoát | Không |
| Menu chính | Phím 1-5 | Vào chức năng tương ứng | Phím khác: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Tạo danh mục và tập mã bằng `make_catalog()`.
2. In menu chính, đọc lựa chọn.
3. Chức năng xem: gọi `show_rows(catalog)`.
4. Chức năng lọc: in menu phụ; kiểm tra lựa chọn; dùng `check_price()` rồi gọi `in_range`, `below` hoặc `at_least`; bắt `ValueError` và in `Lỗi: ...`.
5. Chức năng gợi ý: kiểm tra ngân sách bằng `check_price()`, gọi `suggest()`, định dạng hai dòng kết quả.
6. Chức năng thêm: kiểm tra giá/mã/trùng/tên trong `add_product()`, báo vị trí `position + 1`, giữ danh mục và tập mã khớp.
7. Chức năng thoát hoặc tiếp tục vòng lặp.

## 3. Mốc tìm và vị trí

Danh mục có thứ tự giá tăng dần; trong cùng giá, mã tăng dần. Tuple `(giá, mã, tên)` so với mốc `(giá,)` giống phần đầu `giá` là khóa chính. Vì vậy `bisect_left(catalog, (giá,))` tìm được đúng vị trí bắt đầu nhóm giá đó.

| Mốc | `bisect_left(catalog, (mốc,))` | Nhóm dữ liệu bắt đầu |
|---|---:|---|
| 3.990.000 | 1 | NK1002 |
| 4.000.000 | 3 | NK1001 |
| 8.990.000 | 4 | NK1004 |
| 9.000.000 | 6 | NK1003 |

`bisect_left((giá,))` không tìm theo mã trong nhóm: hai đầu có cùng giá vẫn nằm trong lát cắt.

## 4. Vì sao dùng `giá đến + 1`

Mốc cuối của khoảng là vị trí đầu của nhóm giá lớn hơn `high`. Vì danh mục có đúng các bộ `(giá, mã, tên)`, dùng `bisect_left(catalog, (high + 1,))` trả vị trí sau toàn bộ nhóm `high`.

`bisect_right(catalog, (high,))` không phải cận phải đáng tin ở đây: Python coi `(high,)` ngắn hơn tuple `(high, mã, tên)`, nên khi so nhị phân nó có thể dừng trước nhóm giá thay vì sau nhóm đó. Ví dụ `high = 8.990.000`, `bisect_right(..., (8990000,))` cho 4 trong khi đúng cận sau là 6. Các vị trí cuối phải lấy bằng `(high + 1,)`.

## 5. Big-O

- `in_range`, `below`, `at_least`, `suggest`: `O(log n + k)`, trong đó `k` là kích thước lát cắt/lát kết quả.
- `add_product`: `bisect_left` mất `O(log n)`, chèn vào list mất `O(n)` do dịch phần tử; tổng `O(n)`, bộ nhớ thêm `O(1)` ngoài tuple mới.
