# Bài 01 — Phân tích bộ nhớ đệm báo giá

## 1. Chạy tay mã cũ

Mã cũ dùng `int(distance_km)` làm khóa, nên cả bốn lần hỏi dưới đây đều có khóa `5`. Các giá trong bảng là kết quả sau từng lần gọi; dịch vụ chỉ được gọi ở lần đầu.

| Lần hỏi | Khóa cũ | Gọi dịch vụ? | `_cache` sau lần hỏi |
|---|---|---:|---|
| `quote(5.2, "Bike")` | `5` | Có, giá `35400` | `{5: 35400}` |
| `quote(5.2, "Car")` | `5` | Không | `{5: 35400}` |
| `quote(5.8, "Bike")` | `5` | Không | `{5: 35400}` |
| `quote(5.24, "Bike")` | `5` | Không | `{5: 35400}` |

`Car` nhận giá `Bike` vì khóa chỉ có quãng đường, không có loại xe. Khóa đúng phải chứa cả hai yếu tố: `(quãng_đường_đã_làm_tròn, loại_xe)`. Không thể thay tuple bằng list như `[quãng_đường, loại_xe]`: list có thể thay đổi nên không hashable, Python sẽ báo `TypeError: unhashable type: 'list'` khi dùng làm khóa dict.

## 2. `int` và `round`

| Quãng đường | `int(distance_km)` | `round(distance_km, 1)` |
|---:|---:|---:|
| 5.2 | 5 | 5.2 |
| 5.24 | 5 | 5.2 |
| 5.8 | 5 | 5.8 |
| 5.25 | 5 | 5.2 |

Với `int`, cả bốn giá trị cùng thành khóa `5`. Với `round`, 5.2, 5.24 và 5.25 cùng thành `5.2`, còn 5.8 thành `5.8`. Python làm tròn trường hợp đúng giữa hai mức về số chẵn; vì vậy `round(5.25, 1)` là `5.2`.

Đặc tả yêu cầu truyền quãng đường đã làm tròn cho dịch vụ, không chỉ dùng nó làm khóa. Nếu truyền quãng đường gốc, giá được lưu sẽ do **lần hỏi đầu tiên** cho khóa đó quyết định. Chẳng hạn, với `Bike`, 5.2 km cho `35400`, còn 5.24 km cho `35500`. Nếu hỏi 5.2 trước, khóa `(5.2, "Bike")` giữ `35400`; nếu hỏi 5.24 trước, cùng khóa đó giữ `35500`. Làm tròn cả đầu vào dịch vụ loại bỏ sự phụ thuộc vào thứ tự hỏi.

## 3. Sửa `reset` và số lần gọi

`self._cache.clear` chỉ lấy tham chiếu tới phương thức `clear`, không thực thi nó. Python không báo lỗi vì đọc thuộc tính phương thức là thao tác hợp lệ. Gọi `self._cache.clear()` mới xóa dict.

Sau khi sửa, ba yêu cầu đầu tiên có khóa mới là Bike 5.2, Car 5.2 và Bike 5.8. Bike 5.24 dùng lại khóa Bike 5.2; 1.000 lần hỏi lại Car 5.2 cũng dùng giá đã lưu. Sau khi đổi `surge`, `reset()` xóa cache và lần hỏi Car tiếp theo gọi dịch vụ thêm một lần:

- Có cache: **4 lần gọi** tổng cộng, **1.001 lần gọi được tránh**.
- Không có cache: **1.005 lần gọi** (2 + 2 + 1.000 + 1 yêu cầu).
- Với 300 ms mỗi lần gọi, thời gian tiết kiệm ước tính là `1.001 × 300 ms = 300.300 ms`, tức **300,3 giây**.

## 4. Bộ dữ liệu kiểm thử

| Trường hợp | Thao tác | Kết quả mong đợi |
|---|---|---|
| Cùng quãng đường, khác loại xe | Hỏi Bike và Car ở 5.2 km | `35400` và `90700`; 2 lần gọi, 2 giá được lưu |
| Cùng khóa sau làm tròn | Hỏi Bike ở 5.2 rồi 5.24 km | Cả hai là `35400`; chỉ 1 lần gọi |
| Hỏi lại sau `reset()` | Hỏi Car 5.2 km, đổi surge thành 1.5, reset rồi hỏi lại | `90700`, sau reset là `136100`; tổng 2 lần gọi |
| Surge đổi nhưng không reset | Lưu Car 5.2 km ở surge 1.0, đổi thành 1.5 rồi hỏi lại | Vẫn nhận giá cũ `90700`; dịch vụ vẫn chỉ được gọi 1 lần. Đây là lý do phải reset khi surge đổi |
| 1.000 lần cùng khóa | Hỏi Car 5.2 km lặp 1.000 lần | Mỗi lần trả `90700`; tổng 1 lần gọi, 1 giá được lưu |

Đã chạy `python bao_gia.py`; kết quả đúng:

```text
Bike 5.2 km: 35400 | Car 5.2 km: 90700
Bike 5.8 km: 37900 | Bike 5.24 km: 35400
Số lần gọi dịch vụ: 3 | số giá đã lưu: 3
Giờ cao điểm, Car 5.2 km: 136100 | giá đã lưu: 1
```

## 5. Giới hạn và lợi ích của cache

Nếu quãng đường chỉ từ 0,1 đến 50 km theo bước 0,1 km thì có 500 mức quãng đường. Với hai loại xe, tối đa là **1.000 khóa**. Cache không tăng vô hạn trong miền dữ liệu này, nhưng các giá vẫn chiếm bộ nhớ cho đến khi reset hoặc tiến trình kết thúc. Nếu miền quãng đường không bị giới hạn thì cache không có cơ chế tự loại bỏ và có thể tiếp tục lớn lên.

Cache ít có ích khi phần lớn yêu cầu có khóa khác nhau, ít được hỏi lại, hoặc dịch vụ tính giá vốn rất rẻ. Khi đó chi phí bộ nhớ và quản lý cache không bù được số lần gọi tiết kiệm.
