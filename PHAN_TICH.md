# Phân tích lỗi: đối soát hai khoản đặt cọc

Sổ: `[900, 350, 1250, 600, 350, 800]`

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | [900] | -200 | Không |
| 1 | 350 | [900, 350] | 350 | Có, trả (1, 1) |

Ở j = 1, số 350 vừa được ghi vào `seen` rồi tra ra chính nó.

## 2. Lỗi ghép một đơn với chính nó

Dòng `seen.append(amounts[j])` đứng trước lệnh tra `if need in seen`. Lỗi trái với thứ tự B4 rồi mới đến B5: tra trước, ghi sau.

Lỗi chỉ lộ khi `need == amounts[j]`, tức khoản chuyển bằng hai lần một đơn (700 = 2 × 350, 1800 = 2 × 900). Với 1500 và 1600, khi xét từng đơn cho đến lúc tìm thấy cặp, không có đơn nào bằng đúng một nửa khoản chuyển.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

`need in seen` với `seen` là list phải dò từng phần tử, tức là có một vòng lặp ẩn bên trong vòng `for`.

Mã hiện tại ghi trước khi tra, nên ở vòng j list có j + 1 phần tử. Với 60.000 đơn không khớp, số phép so là:

1 + 2 + ... + 60.000 = 60.000 × 60.001 / 2 = **1.800.030.000**, khoảng 1,8 tỷ.

Tổng này tăng theo n², nên hàm là O(n²).

## 4. Ghi gì vào từ điển

Phải ghi `seen[amounts[j]] = j` vì kết quả cần **vị trí trong sổ** để kế toán đánh dấu đã thu. Nếu chỉ lưu số tiền thì biết là có đơn khớp nhưng không biết đơn nào, muốn biết phải dò lại cả sổ.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | {} | -200 | Không |
| 1 | 350 | {900: 0} | 350 | Không |
| 2 | 1250 | {900: 0, 350: 1} | -550 | Không |
| 3 | 600 | {900: 0, 350: 1, 1250: 2} | 100 | Không |
| 4 | 350 | {900: 0, 350: 1, 1250: 2, 600: 3} | 350 | Có |

Hàm dừng ở j = 4, trả `((1, 4), 5)`.

## 6. Sổ có nhiều đơn cùng số tiền

Khi j = 4, `seen[350]` đang là **1**.

Nếu có ba đơn 350 và khoản chuyển là 700, hàm trả cặp gồm **hai đơn 350 đầu tiên** trong sổ, vì nó dừng ngay khi gặp đơn thứ hai và không xét tới đơn thứ ba.

## 7. Độ phức tạp, so với hai con trỏ

- Thời gian trung bình O(n), bộ nhớ phụ O(n).
- Xếp sổ rồi dùng hai con trỏ tốn O(n log n) thời gian. Việc xếp làm mất vị trí gốc, muốn giữ phải lưu thêm các cặp (số tiền, vị trí), tốn O(n) bộ nhớ. Vì vậy ở đây dùng từ điển vừa nhanh hơn vừa đơn giản hơn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]`, khoản 1500 | `(None, 0)` | `(None, 0)` |
| `[900]`, khoản 1500 | `(None, 1)` | `(None, 1)` |
| `[350, 350]`, khoản 700 | `((0, 1), 2)` | `((0, 1), 2)` |
| `[900, 350]`, khoản 1800 (hai lần một đơn duy nhất) | `(None, 2)` | `(None, 2)` |
| `[900, 350, 800]`, khoản 5000 (không có cặp) | `(None, 3)` | `(None, 3)` |
