# Phân tích lỗi: số cách đi trò chơi "Lì xì"

## 1. Liệt kê tay; giá trị đúng của cơ sở

| Số ô | Các cách đi | Số cách |
|---|---|---|
| 2 | 1-1, 2 | 2 |
| 3 | 1-1-1, 1-2, 2-1 | 3 |
| 4 | 1-1-1-1, 1-1-2, 1-2-1, 2-1-1, 2-2 | 5 |

Cơ sở đúng: `route_count(0) = 1` (đã ở đích, không đi lượt nào) và `route_count(1) = 1` (chỉ tiến 1 ô).

`return cells` sai ở bản đồ 0 ô: trả 0 thay vì 1. Từ đó `route_count(2) = 1 + 0 = 1` (đúng phải là 2), các giá trị sau đều lệch (5 ô ra 5, 10 ô ra 55).

## 2. Ba câu hỏi kiểm tra (mã hiện tại); cells âm

1. Trường hợp cơ sở: sai. `cells = 0` trả 0 (phải là 1), `cells` âm trả chính số âm (phải là 0).
2. Phần ghép: đúng. Số cách = số cách khi tiến 1 ô + số cách khi tiến 2 ô.
3. Tiến về trường hợp cơ sở: đúng. Mỗi lần gọi `cells` giảm 1 hoặc 2 nên sẽ chạm `cells <= 1`.

Với `cells` âm, hàm trả về chính giá trị `cells` (ví dụ -3 trả -3), sai vì số cách không thể âm.

## 3. Cây lời gọi route_count(5)

```
route_count(5)
├─ route_count(4)
│  ├─ route_count(3)
│  │  ├─ route_count(2)
│  │  │  ├─ route_count(1)
│  │  │  └─ route_count(0)
│  │  └─ route_count(1)
│  └─ route_count(2)
│     ├─ route_count(1)
│     └─ route_count(0)
└─ route_count(3)
   ├─ route_count(2)
   │  ├─ route_count(1)
   │  └─ route_count(0)
   └─ route_count(1)
```

Tổng cộng 15 lời gọi. `route_count(3)` xuất hiện 2 lần, `route_count(2)` xuất hiện 3 lần.

## 4. Số lời gọi đo được

Dùng biến đếm toàn cục `dem` tăng 1 ở đầu mỗi lời gọi của mã cũ:

| n | Số lời gọi |
|---|---|
| 10 | 177 |
| 20 | 21891 |
| 25 | 242785 |

Vì sao bản đồ 40 ô đứng yên: mỗi lời gọi tách thành hai lời gọi trên các bài toán con chồng lấn nên cùng một bài toán con bị tính đi tính lại. Số lời gọi tăng gấp khoảng 1,6 lần mỗi khi n tăng 1, cỡ O(2ⁿ). Với n = 40 cần khoảng 331 triệu lời gọi, với n = 80 cần khoảng 7,6 x 10^16 lời gọi nên không bao giờ xong.

## 5. Cách cải thiện đã chọn; số lần tính với 80 ô; Big-O

Chọn ghi nhớ kết quả bằng `@lru_cache(maxsize=None)`, đồng thời sửa cơ sở: `cells < 0` trả 0, `cells` bằng 0 hoặc 1 trả 1.

Mỗi giá trị `cells` chỉ tính một lần nên `route_count(80)` cần 81 lần tính thật sự (`cells` từ 0 đến 80, đo bằng `cache_info()`: misses = 81).

Big-O thời gian: O(n). Bộ nhớ: O(n).

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `cells = 0` | 1 | 1 |
| `cells = 4` | 5 | 5 |
| `cells = -3` | 0 | 0 |
