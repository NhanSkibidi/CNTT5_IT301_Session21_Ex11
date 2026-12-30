# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `window_totals` | List giá `nightly`, số đêm nguyên `k` | List tổng cho từng ngày nhận phòng | `k<=0`: ValueError; `k>n`: `[]` |
| `cheapest_stay` | `nightly`, `k` | `(ngày nhận phòng, tổng nhỏ nhất)` | Kỳ nghỉ bằng giá chọn ngày sớm; không có kỳ: `None`; k<=0 báo lỗi |
| `stays_within` | `nightly`, `k`, ngân sách | Ngày nhận phòng có tổng <= ngân sách, tăng dần | Không kỳ nào: `[]`; k<=0 báo lỗi |
| `stay_report` | `nightly`, `k`, ngân sách | Hai dòng tổng hợp | k>n: một dòng thông báo thiếu ngày; k<=0 báo lỗi |

## 2. Quy trình bốn bước

1. **Tính lại từ đầu:** với mỗi ngày nhận phòng, cộng k đêm. Đúng nhưng tốn O(k) mỗi cửa sổ.
2. **Tìm phần lặp:** hai kỳ nghỉ liền nhau dùng chung k-1 đêm.
3. **Bỏ phần lặp:** tính tổng cửa sổ đầu một lần; khi trượt, cộng đêm mới `nightly[i]` và trừ đêm rời cửa sổ `nightly[i-k]`.
4. **Đối chiếu:** so danh sách tổng cửa sổ với cách brute force `sum(nightly[i:i+k])` trên dữ liệu ngẫu nhiên.

## 3. Giải thuật window_totals và lưu đồ

B1. Nếu `k<=0`, ném `ValueError("số đêm phải lớn hơn 0")`.

B2. Nếu `k>len(nightly)`, trả `[]`.

B3. Cộng k đêm đầu thành tổng cửa sổ đầu và đưa vào kết quả.

B4. Với i từ k đến n-1, cập nhật tổng bằng `total + nightly[i] - nightly[i-k]`, thêm vào kết quả.

B5. Trả kết quả có `n-k+1` phần tử.

Lưu đồ:

```text
Bắt đầu -> k<=0? báo lỗi
        -> k>n? trả []
        -> tính tổng k đêm đầu
        -> trượt: cộng đêm mới, trừ đêm cũ
        -> hết đêm? chưa: lặp; rồi trả totals
```

## 4. Chạy tay k = 3

| i | Thêm nightly[i] | Bớt nightly[i - 3] | Tổng mới | Ngày nhận phòng |
|---|---|---|---|---|
| Cửa sổ đầu | 800+800+950 | — | 2550 | 0 |
| 3 | 1200 | 800 | 2950 | 1 |
| 4 | 1200 | 800 | 3350 | 2 |
| 5 | 800 | 950 | 3200 | 3 |
| 6 | 750 | 1200 | 2750 | 4 |
| 7 | 750 | 1200 | 2300 | 5 |
| 8 | 800 | 800 | 2300 | 6 |

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Kịch bản, k=3 | totals `[2550,2950,3350,3200,2750,2300,2300,2500,3050,3550,3450,2850]` | Đạt |
| Hai kỳ rẻ nhất bằng nhau | `(1,600)`, chọn ngày đầu trong các kỳ đồng hạng | Đạt |
| k=15, bảng có 14 đêm | `[]`, `None`, `[]`, báo thiếu bảng giá | Đạt |
| k=0 hoặc k âm | `ValueError("số đêm phải lớn hơn 0")` | Đạt |
| k=1 và k=n | Bảng giá nguyên vẹn; một tổng toàn kỳ | Đạt |
| 365.000 đêm, k=90.000 | Tìm rẻ nhất dưới 2 giây | Đạt |

## 6. Độ phức tạp, số phép cộng

Cách tính lại từ đầu: có `n-k+1` cửa sổ, mỗi cửa sổ cộng k giá, O(k(n-k+1)); với n=365.000, k=90.000 là 24.750.090.000 phép cộng gần đúng.

Cửa sổ trượt: tính cửa sổ đầu bằng k-1 phép cộng; mỗi lần trượt có một phép cộng và một phép trừ, tức xấp xỉ `k-1 + 2(n-k)` = 639.999 phép toán số học cho bộ dữ liệu trên. Tổng O(n), bộ nhớ O(n-k+1) để lưu các tổng.
