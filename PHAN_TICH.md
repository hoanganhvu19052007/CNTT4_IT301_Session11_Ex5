# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng đợi | Không | Mỗi dòng `YCxxxxx \| SĐT \| số tiền`, theo thứ tự gửi; cuối cùng `Đang chờ: n yêu cầu` | Hàng trống: chỉ in `Đang chờ: 0 yêu cầu` |
| 2. Gửi yêu cầu | Số điện thoại (str), số tiền (str → int) | `Đã nhận YC00005: 300.000đ.` | `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`; `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 50.000.000` (gồm số < 1.000, > 50.000.000, số thập phân, số âm, chuỗi rỗng) |
| 3. Xử lý yêu cầu | k (str → int dương) | Mỗi yêu cầu: `Đã xử lý YCxxxxx: số tiền`, theo thứ tự gửi (Bẫy 1); k lớn hơn số đang chờ thì xử lý hết | `Lỗi: Số yêu cầu phải là số nguyên dương` (0, âm, chữ, rỗng); `Lỗi: Không có yêu cầu đang chờ` (hàng trống) |
| 4. Đo | Không | Bảng `n \| list.pop(0) (ms) \| LinkedQueue (ms) \| deque (ms)` cho n = 20.000, 40.000, 80.000 và dòng số byte list/deque 80.000 phần tử | Dựng hàng đợi ngoài phần tính giờ (Bẫy 2); số byte lấy bằng `sys.getsizeof` trên máy chạy (Bẫy 3) |
| 5. Thoát | Không | `MoMo cảm ơn bạn!` | — |
| Menu sai | Chuỗi bất kỳ khác 1-5 | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```
queue = make_queue()
lặp:
    in menu, đọc lựa chọn
    thử:
        1: duyệt queue.requests, in từng yêu cầu và số đang chờ
        2: đọc SĐT, số tiền -> submit() kiểm tra, cấp mã YC + issued (5 chữ số), append cuối deque
        3: đọc k -> process() kiểm tra k, kiểm tra hàng trống, popleft min(k, len) lần
        4: bench_drain(SIZES) -> in bảng; memory_report(80000) -> in số byte
        5: in lời cảm ơn, thoát vòng lặp
        khác: in "Lựa chọn không hợp lệ..."
    bắt ValueError: in "Lỗi: <thông báo>" rồi quay lại menu
```

Hàm nghiệp vụ (`thanh_toan.py`) chỉ kiểm tra dữ liệu và báo `ValueError`; mọi `input()`/`print()` nằm trong `main.py`.

## 3. Thời gian

| Cách | Lấy một phần tử (Big-O) | Lấy hết n phần tử (Big-O) |
|---|---|---|
| list.pop(0) | O(n) — dời mọi phần tử còn lại lên một ô | O(n²) |
| LinkedQueue | O(1) — chỉ dời `head` | O(n) |
| deque.popleft | O(1) — khối nhớ liên kết đôi, cài bằng C | O(n) |

Phiên bản Python, máy đo: Python 3.15.2, Windows.

| n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms) |
|---|---|---|---|
| 20.000 | 40.2 | 4.2 | 1.2 |
| 40.000 | 160.4 | 6.4 | 1.7 |
| 80.000 | 697.9 | 13.6 | 3.5 |

Khi n gấp đôi:
- `list.pop(0)`: tăng ≈ 4,0 lần và 4,4 lần → đúng O(n²).
- `LinkedQueue`: tăng ≈ 1,5 và 2,1 lần → gần tuyến tính O(n).
- `deque`: tăng ≈ 1,4 và 2,1 lần → gần tuyến tính O(n), nhanh hơn LinkedQueue khoảng 4 lần và nhanh hơn list khoảng 200 lần ở n = 80.000.

(Ở n nhỏ, số đo dễ bị nhiễu nên tỉ lệ đầu có thể dưới 2.)

## 4. Bộ nhớ

Trên máy này, với 80.000 phần tử: list **640.056 byte**, deque **660.760 byte** (chỉ tính cấu trúc, không tính các số).

- list: mảng con trỏ liền nhau, 8 byte/phần tử + phần đầu.
- deque: các khối 64 con trỏ nối đôi với nhau, tốn thêm con trỏ trái/phải mỗi khối → chỉ hơn list khoảng 3%.
- LinkedQueue: mỗi phần tử là một đối tượng `Node` (có `__dict__`, `value`, `next`) tốn khoảng 50 byte trở lên mỗi phần tử (tùy phiên bản Python) so với ~8 byte của deque → nhiều gấp vài lần.

## 5. Kết luận

| Tiêu chí | LinkedQueue tự cài | collections.deque |
|---|---|---|
| Tốc độ | O(1) mỗi thao tác nhưng chạy bằng Python, chậm hơn ~4 lần | O(1), cài bằng C, nhanh nhất |
| Bộ nhớ | Một đối tượng Node cho mỗi phần tử, rất tốn | Gần bằng list |
| Bảo trì | Tự viết, tự kiểm thử, dễ lỗi (quên cập nhật `tail`, `_size`) | Thư viện chuẩn, đã kiểm chứng, không cần bảo trì |
| Ưu điểm riêng | Dễ học, dễ tùy biến | Có sẵn `append`, `popleft`, `len`, duyệt, `maxlen`, an toàn khi append/popleft từ nhiều luồng |

**Kết luận cho MoMo:** dùng `collections.deque` cho hàng đợi yêu cầu thanh toán. `list.pop(0)` là O(n²) khi lấy hết hàng, giờ cao điểm hàng chục nghìn yêu cầu sẽ chậm rõ rệt. `LinkedQueue` đúng độ phức tạp nhưng chậm hơn, tốn bộ nhớ hơn và tốn công bảo trì; chỉ nên dùng làm bài học về cấu trúc dữ liệu.
