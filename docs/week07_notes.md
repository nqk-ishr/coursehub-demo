# CourseHub Week 07 - Release Candidate

## Spec / Implementation

- Branch / PR / reviewer / commit: `week07-release-candidate` (tạo từ `main` @ d5a5364) / PR: _[điền]_ / reviewer: _[điền]_ / commit: _[điền]_
- Feature: query param tùy chọn `available_only`, `course_code` cho `GET /sections` (spec: `docs/feature_spec_week07.md`).
- AC1..AC6:
  - AC1 PASS – `GET /sections` vẫn trả 5 lớp, thứ tự `ORDER BY class_id`, HTTP 200.
  - AC2 PASS – `?available_only=true` bỏ DM-01 (remaining=0), còn 4 lớp.
  - AC3 PASS – `?course_code=%20int2204%20&available_only=true` trả RACE-01, WEB-01, WEB-02.
  - AC4 PASS – `?course_code=INT9999` trả `[]`, HTTP 200.
  - AC5 PASS – không đổi schema/view/dữ liệu; diff không chạm POST/DELETE.
  - AC6 PASS – tick checkbox: Network có `GET /api/sections?available_only=true` (200); bỏ tick: `GET /api/sections` (200). Xem luồng Bài 3 bên dưới.
- Diff quan trọng:
  - `backend/app/section_filters.py` (mới): `filter_sections()` lọc thuần Python, giữ thứ tự, không sửa row.
  - `backend/app/main.py`: thêm `course_code` vào `GET /sections`, gọi `filter_sections` trước `return`. Giữ nguyên `WHERE remaining > 0` đã có trong SQL.
  - `frontend/src/App.jsx`: checkbox gửi `available_only=true` lên API, `onlyAvailable` vào dependency của Effect, bỏ lọc `remaining > 0` tại client.

## Testing

- `pytest backend/tests -q`: 8 passed (2 cũ + 6 mới trong `test_section_filters.py`).
- `npm test` / `npm run build`: 9 pass / build OK.
- HTTP trực tiếp (uvicorn + PostgreSQL host): 5 request trong contract đều HTTP 200, kết quả như mục AC; OpenAPI hiện 2 tham số `available_only`, `course_code`.
- Compose / smoke script: `docker compose up --build -d --wait` → backend, frontend healthy. `python scripts/smoke_release.py` → `PASS GET /api/health`, `PASS GET /api/sections?available_only=true (4 lớp)`.
  - Trên PowerShell/Git Bash Windows cần `PYTHONIOENCODING=utf-8` (hoặc `$env:PYTHONIOENCODING="utf-8"`), nếu không script báo `FAIL ... 'charmap' codec` do console không in được chữ "lớp" — lỗi hiển thị, không phải lỗi API.
- Regression 201/204/404/409 và SQL (qua Compose, cổng 8080; trạng thái trước test: 5 enrollments, max `enrollment_events.id` = 100005):

  | Kịch bản | Kết quả | Bằng chứng SQL / UI |
  |---|---|---|
  | `GET /sections` mặc định | 200, 5 lớp, thứ tự theo class_id | Xem AC1 |
  | `GET /sections?available_only=true` | 200, 4 lớp | Xem Bài 3 |
  | POST 22000004 → WEB-02 | 201 | `enrollments` có (22000004, WEB-02); event 100006 CREATED; WEB-02 enrolled 0→1 |
  | DELETE 22000004/WEB-02 | 204, body 0 byte | Bản ghi bị xoá; event 100007 CANCELLED; WEB-02 về (0, 2) |
  | Sinh viên 99999999 | `GET /students/99999999/enrollments` 404, `POST` 404 | UI báo "HTTP-404: Khong tim thay sinh vien" và ẩn bảng/nút Đăng ký; không có event mới |
  | Lớp hết chỗ DM-01 | 409 "Lop hoc phan da het cho" | DM-01 vẫn (2, 0); không có event mới |
  | Đăng ký trùng 22000001/WEB-01 | 409 "Sinh vien da dang ky lop nay" | Không có event mới |
  | Tranh suất cuối RACE-01 (`python backend/tests/week04_concurrency_test.py`, 2 request đồng thời qua cổng 8000) | 22000004 → 201, 22000002 → 409 | RACE-01 enrolled 1, remaining 0, không over-enroll; event 100008 CREATED |

  - Hoàn tác: `DELETE /enrollments/22000004/RACE-01` → 204 (event 100009 CANCELLED). Sau test, `enrollments` và `v_section_summary` khớp hoàn toàn trạng thái ban đầu; `enrollment_events` giữ 4 event mới (100006–100009) làm lịch sử, không xoá.
  - CI Backend/Frontend/Docker: _[điền sau khi mở PR]_
- Bài 2 – cố tình đổi `> 0` thành `>= 0` trong `section_filters.py` (nhánh thử `week07-bai2-thu`, đã xoá):
  - Dự đoán: đỏ `test_available_only_excludes_full_sections` và `test_combined_filters` vì WEB-01 (remaining=0) lọt qua.
  - Thực tế: `2 failed, 6 passed`, đúng 2 test dự đoán (`['WEB-01', 'WEB-02', 'DM-01'] != ['WEB-02', 'DM-01']`, `['WEB-01', 'WEB-02'] != ['WEB-02']`).
  - HTTP thật `GET /sections?available_only=true` vẫn đúng (không có DM-01) vì SQL đã có `WHERE remaining > 0` → lỗi bị che, chỉ unit test bắt được.
  - Đã khôi phục `> 0`, chạy lại: `8 passed`.

## Bài 3 – Luồng HTTP → log → SQL → UI (checkbox "Chỉ hiện lớp còn chỗ")

Môi trường: Docker Compose, Browser mở http://127.0.0.1:8080, sinh viên demo 22000004, dữ liệu hiện tại (không reset).

1. **UI → HTTP (DevTools Network):** tick checkbox → `GET http://127.0.0.1:8080/api/sections?available_only=true` → 200 OK. Bỏ tick → `GET http://127.0.0.1:8080/api/sections` → 200 OK.
2. **Nginx (`docker compose logs frontend`):**
   ```text
   "GET /api/sections HTTP/1.1" 200 430
   "GET /api/sections?available_only=true HTTP/1.1" 200 345
   "GET /api/sections HTTP/1.1" 200 430
   ```
   Response có lọc nhỏ hơn (345 byte so với 430) vì bớt 1 lớp.
3. **Backend (`docker compose logs backend`):** Nginx bỏ prefix `/api` khi proxy sang `backend:8000`:
   ```text
   "GET /sections?available_only=true HTTP/1.1" 200 OK
   "GET /sections HTTP/1.1" 200 OK
   ```
4. **SQL đối chiếu (PostgreSQL host):**
   ```sql
   SELECT class_id, course_code, capacity, enrolled, remaining
   FROM v_section_summary WHERE remaining > 0 ORDER BY class_id;
   ```
   Kết quả: PY-01 (1), RACE-01 (1), WEB-01 (1), WEB-02 (2) → 4 dòng. DM-01 có remaining = 0 nên bị loại.
5. **UI:** khi tick, bảng "Danh sách lớp học phần" hiện đúng PY-01, RACE-01, WEB-01, WEB-02, không có DM-01. Bỏ tick thì DM-01 hiện lại. Smoke script cũng báo 4 lớp.

Kết luận: SQL (4) = API (4) = UI (4); việc lọc do server làm, React chỉ gửi query param.

Cách reviewer tái hiện:
1. `docker compose up --build -d --wait`
2. Mở http://127.0.0.1:8080, mở DevTools → Network, lọc `sections`, tick/bỏ tick checkbox.
3. `docker compose logs frontend backend | grep sections`
4. Chạy câu SQL ở bước 4 trên database CourseHub, so số dòng với bảng trên UI (số liệu thay đổi theo trạng thái đăng ký hiện tại).

## AI / Security

- 1 đề xuất AI đã sử dụng và test xác minh: helper `filter_sections()` và 6 unit test do AI đề xuất theo spec. Xác minh bằng: chạy pytest (8 passed); cố tình đổi `> 0` thành `>= 0` (Bài 2) để chắc test thật sự bắt lỗi (2 test đỏ đúng dự đoán); gọi HTTP thật với 5 request trong contract và đối chiếu SQL `v_section_summary`.
- 1 đề xuất AI đã từ chối và vì sao: bản mẫu đề xuất bỏ `WHERE remaining > 0` trong SQL để helper Python lọc toàn bộ. Từ chối vì route đã lọc ở CSDL từ trước; bỏ đi sẽ phải tải toàn bộ rows lên Backend (kém hơn với dữ liệu lớn) mà không thêm lợi ích. Giữ `WHERE` trong SQL, helper chỉ thêm `course_code`. Bằng chứng: AC1–AC4 vẫn PASS qua HTTP thật.
- Demo có auth? Không. Mã sinh viên chỉ chọn bộ dữ liệu demo, không phải đăng nhập; ai biết `student_id` có thể gọi POST/DELETE trực tiếp.
- Read-only? Không bật `DEMO_READ_ONLY` vì chỉ chạy local, không public.
- Dữ liệu có phải giả không? Có, dữ liệu seed thực hành (22000001–22000004), không có thông tin sinh viên thật. Không dán `.env`/mật khẩu vào prompt AI; staging không có file `.env`.

## Release / Demo

- URL local: http://127.0.0.1:8080 (Compose; API qua `/api`, Backend trực tiếp ở cổng 8000).
- Public URL (nếu có): không triển khai.
- Known issues / giới hạn:
  - Lọc `course_code` bằng Python vẫn đọc toàn bộ rows từ `v_section_summary`; dữ liệu lớn cần đẩy xuống SQL với bind parameter.
  - Dropdown "Học phần" trên UI vẫn lọc tại client, chưa nối với `course_code` của API.
  - Không có authentication/authorization: không public với dữ liệu thật.
  - Chạy smoke script trên Windows cần `PYTHONIOENCODING=utf-8`.
- Lệnh dựng lại:
  1. `python -m pytest backend/tests -q`
  2. Trong `frontend/`: `npm test`, `npm run build`
  3. `docker compose up --build -d --wait`
  4. `python scripts/smoke_release.py`
  5. Mở http://127.0.0.1:8080
