# Phân tích và thiết kế: thiết bị dùng chung

## 1. Input / Output

| Hàm / phương thức   | Đầu vào (kiểu dữ liệu)                                                                                                                  | Trả về khi hợp lệ                                                                                                                                                                                                                                                                                                               | Trả về trong các bẫy                                                                                                                                                                                                                                  |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `shared_devices`      | `logins`: `list[tuple[str, str]]` (hoặc iterable các cặp `(ma_tai_khoan, ma_thiet_bi)` theo thứ tự thời gian); `limit`: `int` | `dict[str, list[str]]`: khóa là mã thiết bị đã chuẩn hóa (theo thứ tự thiết bị xuất hiện lần đầu trong nhật ký), giá trị là danh sách mã tài khoản đã chuẩn hóa khác nhau (theo thứ tự gặp lần đầu trên thiết bị đó), chỉ gồm thiết bị có số tài khoản từ `limit` trở lên | Nếu limit < 2: báo ValueError("Ngưỡng phải từ 2 trở lên"). Nếu nhật ký rỗng: trả về {}. Đăng nhập trùng không tính lại. Mã viết thường hoặc có khoảng trắng được chuẩn hóa trước khi so sánh                         |
| `suspicious_accounts` | logins: list chứa các tuple (account, device). limit: int, ngưỡng số tài khoản khác nhau                                              | Trả về list tài khoản thuộc các thiết bị đáng ngờ. Mỗi tài khoản chỉ xuất hiện một lần, theo thứ tự duyệt các thiết bị và tài khoản trong kết quả shared_device                                                                                                                                       | Nếu limit < 2: báo ValueError("Ngưỡng phải từ 2 trở lên"). Nếu nhật ký rỗng hoặc không có thiết bị đáng ngờ: trả về []. Nếu một tài khoản xuất hiện trên nhiều thiết bị đáng ngờ thì vẫn chỉ xuất hiện một lần  |
| `alert_lines`         | logins: list chứa các tuple (account, device). limit: int, ngưỡng số tài khoản khác nhau                                              | Trả về list các chuỗi, mỗi thiết bị đáng ngờ tương ứng một dòng theo định dạng Thiết bị DEV-A1: 3 tài khoản (KH001, KH003, KH004)                                                                                                                                                                             | Nếu limit < 2: báo ValueError("Ngưỡng phải từ 2 trở lên"). Nếu nhật ký rỗng hoặc không có thiết bị đáng ngờ: trả về ["Không có thiết bị đáng ngờ"]                                                                           |


## 2. Chạy tay shared_devices(logins, 3)



| Lượt | Cặp đã gặp  | Tài khoản theo thiết bị                                  |
| ------ | --------------- | ------------------------------------------------------------ |
| 1      | (KH001, DEV-A1) | DEV-A1: [KH001]                                              |
| 2      | (KH002, DEV-B7) | DEV-A1: [KH001]; DEV-B7: [KH002]                             |
| 3      | (KH003, DEV-A1) | DEV-A1: [KH001, KH003]; DEV-B7: [KH002]                      |
| 4      | (KH006, DEV-B7) | DEV-A1: [KH001, KH003]; DEV-B7: [KH002, KH006]               |
| 5      | (KH004, DEV-A1) | DEV-A1: [KH001, KH003, KH004]; DEV-B7: [KH002, KH006]        |
| 6      | (KH005, DEV-B7) | DEV-A1: [KH001, KH003, KH004]; DEV-B7: [KH002, KH006, KH005] |
| 7      | (KH001, DEV-A1) | Không thay đổi vì cặp này đã xuất hiện.            |
| 8      | (KH002, DEV-B7) | Không thay đổi vì cặp này đã xuất hiện.            |

## 3. Khóa tuple và kiểm tra đăng nhập lại

* `tuple` có thể hash được nếu các phần tử bên trong cũng hash được.
* `set` sử dụng giá trị hash để kiểm tra phần tử đã tồn tại hay chưa.
* Tra cứu và thêm phần tử trong `set` có độ phức tạp trung bình O(1).
* `list` không hash được nên không thể sử dụng làm phần tử của `set` hoặc khóa của `dict`



### Cách xử lý khi gặp đăng nhập trùng

Nếu cặp `(account, device)` đã có trong `seen` thì bỏ qua, không thêm tài khoản lần nữa vào danh sách của thiết bị.

Nếu chưa xuất hiện thì thêm vào `seen` và cập nhật danh sách tài khoản của thiết bị.

## 4. So sánh list và set các cặp

Cách 1: Kiểm tra bằng list

if account not in accounts_of[device]:
    accounts_of[device].append(account)

Với một thiết bị có m tài khoản khác nhau:

account in list phải duyệt lần lượt các phần tử

Trường hợp xấu nhất phải kiểm tra m phần tử

Độ phức tạp là O(m) cho mỗi lần kiểm tra

Cách 2: Kiểm tra bằng set các cặp tuple

key = (account, device)

if key not in seen:
    seen.add(key)
    accounts_of[device].append(account)

Với một thiết bị có m tài khoản khác nhau:

Kiểm tra sự tồn tại trong set có độ phức tạp trung bình O(1)

Thêm phần tử vào set cũng có độ phức tạp trung bình O(1)

## 5. Vị trí kiểm tra limit

Việc kiểm tra limit phải được thực hiện ở đầu mỗi hàm trước khi xử lý nhật ký

## 6. Bộ dữ liệu thử



| Đầu vào                                                                                                                                    | Kết quả mong đợi                                                                                                                                                                             | Kết quả chạy thật                                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| `[("KH001", "DEV-A1"), ("KH001", "DEV-A1"), ("KH002", "DEV-A1")]`, limit = 2                                                                | `{"DEV-A1": ["KH001", "KH002"]}`. Tài khoản KH001 đăng nhập hai lần nhưng chỉ tính một lần.                                                                                         | Đối chiếu khi chạy chương trình.                                   |
| `<span>[(" kh006 ", " dev-a1 "), ("KH006", "DEV-A1"), ("kh007", "dev-a1")]</span>`, limit = 2                                               | `<span>{"DEV-A1": ["KH006", "KH007"]}</span>`. Các mã khác cách viết được chuẩn hóa.                                                                                                 | Đối chiếu khi chạy chương trình.                                   |
| `[("KH001", "DEV-A1"), ("KH002", "DEV-A1"), ("KH001", "DEV-B7"), ("KH003", "DEV-B7"), ("KH004", "DEV-B7")]`, limit = 2                      | `shared_devices`:`{"DEV-A1": ["KH001", "KH002"], "DEV-B7": ["KH001", "KH003", "KH004"]}`.`suspicious_accounts`:`["KH001", "KH002", "KH003", "KH004"]`. KH001 chỉ xuất hiện một lần. | Đối chiếu khi chạy chương trình.                                   |
| `[]`, limit = 2                                                                                                                             | `shared_devices`trả`{}`;`suspicious_accounts`trả`[]`;`alert_lines`trả`["Không có thiết bị đáng ngờ"]`.                                                                     | Đối chiếu khi chạy chương trình.                                   |
| `[("KH001", "DEV-A1"), ("KH002", "DEV-A1")]`, limit = 1                                                                                     | Báo lỗi`ValueError("Ngưỡng phải từ 2 trở lên")`                                                                                                                                        | Đối chiếu khi chạy chương trình.                                   |
| `[("KH001", "DEV-A1"), ("KH002", "DEV-A1"), ("KH003", "DEV-A1"), ("KH004", "DEV-B7"), ("KH005", "DEV-B7"), ("KH006", "DEV-B7")]`, limit = 3 | `{"DEV-A1": ["KH001", "KH002", "KH003"], "DEV-B7": ["KH004", "KH005", "KH006"]}`. Cả hai thiết bị đều đáng ngờ.                                                                        | Đối chiếu khi chạy chương trình.                                   |
| Kịch bản chính với 400.000 lượt đăng nhập và 50.000 thiết bị                                                                      | Xử lý đúng dữ liệu, không tính trùng tài khoản trên cùng thiết bị; mục tiêu thời gian dưới 3 giây.                                                                          | Đo thực tế bằng`time.perf_counter()`khi chạy trên máy kiểm thử |

## 7. Độ phức tạp



| Hàm                    | Thời gian                                                                                                                 | Bộ nhớ phụ                                                                                   |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `shared_devices`      | O(n) trung bình. Duyệt n lượt đăng nhập, mỗi lần kiểm tra set và cập nhật dict có chi phí trung bình O(1). | O(d + p). Lưu danh sách thiết bị, tài khoản và set các cặp đã gặp.                  |
| `suspicious_accounts` | O(n + r) trung bình. Gọi`shared_devices`mất O(n), sau đó duyệt các tài khoản trên thiết bị đáng ngờ.      | O(d + p + r) nếu tính cả dữ liệu trả về và set dùng để loại bỏ tài khoản trùng. |
| `alert_lines`         | O(n + r). Gọi`shared_devices`, sau đó duyệt danh sách tài khoản để tạo chuỗi thông báo.                     | O(d + p + r). Tính cả kết quả danh sách chuỗi được tạo ra.                            |
