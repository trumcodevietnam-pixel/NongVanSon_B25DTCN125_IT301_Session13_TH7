# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay hàm `group_by_district` của mã hiện tại

Mã cũ khởi tạo bằng `dict.fromkeys(districts, [])`. Vì vậy, ba khóa ban đầu cùng tham chiếu đến đúng một list. Gọi list dùng chung đó là `L`.

| Sau chuyến | Thao tác của mã cũ | `groups` sau chuyến |
|---|---|---|
| Ban đầu | Tạo ba khóa cùng trỏ tới `L` | `Ba Đình: L=[]; Cầu Giấy: L=[]; Hai Bà Trưng: L=[]` |
| CX101, Ba Đình | Thêm CX101 vào `L` | Cả ba quận đều thấy `[CX101]` |
| CX102, Cầu Giấy | Thêm CX102 vào `L` | Cả ba quận đều thấy `[CX101, CX102]` |
| CX103, Ba Đình | Thêm CX103 vào `L` | Cả ba quận đều thấy `[CX101, CX102, CX103]` |
| CX104, Long Biên | Gán `groups["Khác"] = ["CX104"]` | Ba quận cùng thấy `[CX101, CX102, CX103]`; Khác có `[CX104]` |
| CX105, Cầu Giấy | Thêm CX105 vào `L` | Cả ba quận đều thấy `[CX101, CX102, CX103, CX105]`; Khác có `[CX104]` |
| CX106, Ba Đình | Thêm CX106 vào `L` | Cả ba quận đều thấy `[CX101, CX102, CX103, CX105, CX106]`; Khác có `[CX104]` |
| CX107, Gia Lâm | Gán lại `groups["Khác"] = ["CX107"]` | Ba quận giữ list chung năm chuyến; Khác chỉ còn `[CX107]` |

Có **1 đối tượng list khác nhau** trong ba giá trị quận ban đầu. Có thể kiểm chứng bằng:

```python
groups = dict.fromkeys(["Ba Đình", "Cầu Giấy", "Hai Bà Trưng"], [])
print(id(groups["Ba Đình"]))
print(id(groups["Cầu Giấy"]))
print(id(groups["Hai Bà Trưng"]))
```

Ba số `id(...)` giống nhau vì cả ba khóa cùng tham chiếu một đối tượng list. `id` cụ thể có thể khác ở mỗi lần chạy, nhưng trong cùng một lần chạy chúng bằng nhau.

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(keys, value)` gán cùng một đối tượng `value` cho mọi khóa, không tạo bản sao mới cho từng khóa. Vì `[]` là một list có thể thay đổi, thao tác `append` qua khóa nào cũng làm thay đổi list mà các khóa còn lại đang tham chiếu.

Khởi tạo đúng là dùng dict comprehension để tạo list mới ở mỗi lần lặp:

```python
groups = {district: [] for district in districts}
```

## 3. Lỗi của khóa `"Khác"`

Dòng gây lỗi là `groups["Khác"] = [code]`. Mỗi chuyến ngoài danh sách lại gán một list mới vào khóa, nên list cũ bị thay thế và chỉ còn mã chuyến cuối cùng.

Cách sửa bằng `setdefault`:

```python
groups.setdefault("Khác", []).append(code)
```

Hoặc dùng `if`:

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

Hai cách có cùng độ phức tạp Big-O trung bình: thao tác tra cứu/thêm khóa dict là O(1), nên mỗi chuyến ngoài danh sách được xử lý O(1) trung bình. `setdefault` viết ngắn hơn; cách `if` thể hiện rõ từng bước. Lưu ý biểu thức `[]` trong `setdefault` vẫn được tạo khi gọi hàm, nhưng list đã có thì list đó được trả về và dùng để append.

## 4. `max(groups, key=len)` so sánh gì

Duyệt dict trực tiếp sẽ lấy từng **khóa**. Vì vậy `max(groups, key=len)` so sánh `len(tên_quận)`, không phải số phần tử trong list chuyến. Với dữ liệu đề bài, `Hai Bà Trưng` có tên dài nhất nên hàm cũ trả về `Hai Bà Trưng`, dù list chuyến của quận này rỗng.

Cài đặt đúng bằng vòng lặp, chỉ cập nhật khi số chuyến lớn hơn số lớn nhất đã gặp:

```python
def busiest(groups):
    if not groups:
        return None

    busiest_district = None
    max_trips = -1

    for district, codes in groups.items():
        if len(codes) > max_trips:
            max_trips = len(codes)
            busiest_district = district

    return busiest_district
```

## 5. Quy tắc khi số chuyến bằng nhau

Dùng `>` thì khi bằng nhau không cập nhật, vì vậy quận xuất hiện trước trong dict được giữ lại. Nếu đổi thành `>=`, quận xuất hiện sau sẽ thay thế quận trước mỗi khi có số chuyến bằng nhau; kết quả cuối cùng là quận đứng sau cùng trong nhóm đồng hạng.

Đặc tả cần nói rõ quy tắc hòa để kết quả ổn định, có thể dự đoán và tránh điều xe khác nhau khi dữ liệu có cùng số chuyến. Bài này quy định lấy quận đứng trước.

## 6. Độ phức tạp

Gọi `n` là số chuyến và `k` là số quận theo dõi:

- Tạo dict ban đầu cần O(k) thời gian và O(k) khóa/list rỗng.
- Mỗi chuyến thực hiện kiểm tra khóa và `append`. Tra cứu khóa trong dict là O(1) trung bình; `append` list là O(1) trung bình (khấu hao).
- Tổng thời gian `group_by_district` là **O(n + k)** trung bình; bộ nhớ là **O(n + k)** tính cả các mã chuyến được lưu.
- `district in groups` kiểm tra sự tồn tại của khóa trong dict, O(1) trung bình. Dùng `district in groups` phù hợp vì `groups` là dict tra cứu theo khóa; không cần duyệt riêng list `districts` (phép `in` trên list là O(k)).

## 7. Thứ tự khóa

Dict giữ thứ tự thêm khóa. Dict comprehension thêm các quận theo đúng thứ tự trong `districts`; khóa `"Khác"` chỉ được thêm khi gặp chuyến ngoài danh sách đầu tiên, tức là sau khi các khóa quận theo dõi đã được tạo. Các lần sau chỉ cập nhật list của khóa đó, không thay đổi vị trí khóa. Vì vậy `"Khác"` luôn ở cuối mà không cần sắp xếp.

## 8. Năm bộ dữ liệu thử và kết quả mong đợi

| Trường hợp | Đầu vào minh họa | Kết quả mong đợi |
|---|---|---|
| Không có chuyến | `trips=[]`, `districts=["Ba Đình", "Cầu Giấy"]` | `{"Ba Đình": [], "Cầu Giấy": []}`; `busiest` trả `"Ba Đình"` vì hai quận hòa 0 chuyến và lấy quận đứng trước |
| Mọi chuyến ở quận ngoài danh sách | `trips=[("A", "Long Biên"), ("B", "Gia Lâm")]`, `districts=["Ba Đình"]` | `{"Ba Đình": [], "Khác": ["A", "B"]}`; đông nhất là `"Khác"` |
| Danh sách quận rỗng | `trips=[("A", "Long Biên"), ("B", "Gia Lâm")]`, `districts=[]` | `{"Khác": ["A", "B"]}`; đông nhất là `"Khác"` |
| Hai quận bằng số chuyến | `trips=[("A", "Tây Hồ"), ("B", "Hoàn Kiếm")]`, `districts=["Tây Hồ", "Hoàn Kiếm"]` | `{"Tây Hồ": ["A"], "Hoàn Kiếm": ["B"]}`; đông nhất là `"Tây Hồ"` vì đứng trước |
| Tên quận dài nhất nhưng ít chuyến nhất | `trips=[("A", "Ba Đình"), ("B", "Ba Đình"), ("C", "Cầu Giấy")]`, `districts=["Ba Đình", "Cầu Giấy", "Thành phố Thủ Đức"]` | `{"Ba Đình": ["A", "B"], "Cầu Giấy": ["C"], "Thành phố Thủ Đức": []}`; đông nhất là `"Ba Đình"`, không phải quận có tên dài nhất |

Lưu ý: nếu `groups` thực sự rỗng `{}`, `busiest(groups)` trả `None`. Trường hợp `districts=[]` nhưng có chuyến ngoài danh sách thì dict có khóa `"Khác"`, nên không rỗng.
