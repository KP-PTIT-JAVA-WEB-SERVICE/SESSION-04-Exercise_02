# [Vận dụng cơ bản 2] Gửi Đơn Hàng Mới: POST hay PUT?

## Phần 1 – Lý thuyết

So sánh POST và PUT:

| Tiêu chí | POST | PUT |
|---|---|---|
| Mục đích | Tạo mới tài nguyên | Tạo mới hoặc cập nhật tài nguyên đã xác định |
| Idempotent | Không | Có |
| Khi dùng | Khi server tự tạo ID | Khi client biết ID và muốn cập nhật |

**Idempotent** nghĩa là gửi cùng một request nhiều lần thì kết quả trên server vẫn giống nhau.

Ví dụ:

- `POST /api/v1/orders` gửi 2 lần → tạo 2 đơn hàng khác nhau.
- `PUT /api/v1/orders/1` gửi nhiều lần → vẫn chỉ cập nhật đơn hàng có id là 1.

Trong bài này hệ thống yêu cầu:

- client gửi dữ liệu đơn hàng
- server tự sinh `orderId`
- tạo đơn hàng mới

Vì vậy đồng nghiệp **B đúng**.

Endpoint phù hợp là:

```http
POST /api/v1/orders
```

Lý do:

- đang tạo tài nguyên mới
- `orderId` do server sinh
- dữ liệu nhận từ request body
- đúng chuẩn RESTful API