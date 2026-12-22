| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351 px |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | Tràn màn hình | 370,5 px |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / không đổi | ~30 px / lớn theo cài đặt |

- Khung đặt lịch (`.booking-box`) đặt `width: 100%` nhưng vẫn tràn là vì `100%` được tính theo bề rộng của phần tử cha `main` (960 px trước khi sửa, chưa có `<meta name="viewport">` co theo màn hình 390 px), cộng thêm phần `margin` / vị trí mép phải dẫn tới tổng 1012 px.
- Phần đệm và viền (`padding: 24px`, `border: 2px solid #1b5e4a`) giữ đơn vị `px` vẫn ổn vì `* { box-sizing: border-box; }` đã gộp padding và border vào trong bề rộng tính toán của phần tử, nên khi `main` thu về `width: 90%` (351 px trên màn hình 390 px) và có `<meta name="viewport" content="width=device-width, initial-scale=1.0">` thì khung không còn tràn ngang[cite: 1, 2, 3, 4].
