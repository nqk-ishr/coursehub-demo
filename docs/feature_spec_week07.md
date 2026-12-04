# Feature spec – Buổi 7: bộ lọc tùy chọn cho GET /sections

## Yêu cầu nghiệp vụ

Người dùng chọn "Chỉ hiện lớp còn chỗ" trên giao diện; việc lọc do API thực hiện thay vì lọc mảng trong React.
Lớp còn chỗ là lớp có `remaining > 0` trong kết quả hiện tại của `GET /sections`.

Hai query parameter tùy chọn:

- `available_only: bool = false` – `true` thì chỉ giữ lớp có `remaining > 0`.
- `course_code: str | None = None` – chỉ giữ lớp của học phần này; không phân biệt hoa/thường, bỏ khoảng trắng đầu/cuối.

Thiếu cả hai tham số thì giữ nguyên hành vi cũ (danh sách, thứ tự, tên trường).

## Contract

| Request | Mong đợi |
|---|---|
| `GET /sections` | Danh sách và thứ tự như trước khi sửa; HTTP 200. |
| `GET /sections?available_only=true` | Chỉ các dòng `remaining > 0`; HTTP 200, có thể trả `[]`. |
| `GET /sections?course_code=INT2204` | Chỉ lớp của INT2204; chấp nhận chữ thường/khoảng trắng. |
| `GET /sections?course_code=INT2204&available_only=true` | Thỏa cả hai điều kiện; không đổi tên trường. |
| `GET /sections?course_code=INT9999` | HTTP 200 và `[]`, không đổi thành 404. |

## Acceptance criteria

- AC1 – Không tham số: kết quả cũ và thứ tự hiển thị được giữ nguyên.
- AC2 – `available_only=true`: không còn lớp có `remaining = 0` hoặc âm.
- AC3 – `course_code` lọc đúng, không phân biệt hoa/thường, bỏ khoảng trắng đầu/cuối.
- AC4 – Kết quả rỗng là `[]` với HTTP 200, không phải lỗi 404.
- AC5 – Không thay bảng, view, dữ liệu, `POST /enrollments`, `DELETE /enrollments` hay HTTP 409.
- AC6 – Tick checkbox ở React tạo request có query parameter và nhận dữ liệu mới từ server, không chỉ lọc state tại client.

## Ví dụ input → expected output

```text
INPUT: WEB-01 (INT2204, remaining=0)
       WEB-02 (INT2204, remaining=2)
       DM-01  (INT2205, remaining=1)

(không tham số)          -> [WEB-01, WEB-02, DM-01]
available_only=true      -> [WEB-02, DM-01]
course_code=int2204      -> [WEB-01, WEB-02]
combined                 -> [WEB-02]
course_code=INT9999      -> []
```

## Ghi chú thiết kế

Route hiện tại đã lọc `available_only` bằng `WHERE remaining > 0` trong SQL; điều kiện này được giữ nguyên.
Helper `filter_sections` (Python thuần) được gọi trước `return` để lọc `course_code` (và kiểm lại `available_only`, không làm đổi kết quả).
Lọc bằng Python không giảm số rows đọc từ PostgreSQL; với dữ liệu lớn cần đẩy điều kiện xuống SQL bằng bind parameter.
