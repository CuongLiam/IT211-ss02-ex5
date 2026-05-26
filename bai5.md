# BTTH5: Thiết kế API quản lý thư viện

## Bài tập 5: Thiết kế API quản lý thư viện

## Mục tiêu

Thiết kế API cho hệ thống quản lý sách trong thư viện và sử dụng Postman Mock Server để mô phỏng API mà không cần viết backend.

---

# 1. Thiết kế các endpoint API

## 1.1. Lấy danh sách tất cả sách

| Thành phần | Nội dung |
|---|---|
| HTTP method | `GET` |
| URL | `/books` |
| Chức năng | Lấy danh sách tất cả sách |
| Status thành công | `200 OK` |

### Response thành công ví dụ

```json
[
  {
    "id": 1,
    "title": "Lap trinh Java co ban",
    "author": "Nguyen Van A",
    "year": 2022,
    "available": true
  },
  {
    "id": 2,
    "title": "Co so du lieu",
    "author": "Tran Thi B",
    "year": 2021,
    "available": false
  }
]
```

### Mã lỗi có thể xảy ra

| Mã lỗi | Tình huống |
|---|---|
| `500 Internal Server Error` | Server gặp lỗi khi lấy danh sách sách |
| `503 Service Unavailable` | Dịch vụ tạm thời không khả dụng |

---

## 1.2. Lấy chi tiết một sách theo id

| Thành phần | Nội dung |
|---|---|
| HTTP method | `GET` |
| URL | `/books/{id}` |
| Ví dụ | `/books/1` |
| Chức năng | Lấy thông tin chi tiết của một sách theo id |
| Status thành công | `200 OK` |

### Response thành công ví dụ

```json
{
  "id": 1,
  "title": "Lap trinh Java co ban",
  "author": "Nguyen Van A",
  "year": 2022,
  "available": true
}
```

### Mã lỗi có thể xảy ra

| Mã lỗi | Tình huống |
|---|---|
| `400 Bad Request` | id không hợp lệ, ví dụ `/books/abc` |
| `404 Not Found` | Không tìm thấy sách có id được yêu cầu |

---

## 1.3. Thêm một sách mới

| Thành phần | Nội dung |
|---|---|
| HTTP method | `POST` |
| URL | `/books` |
| Chức năng | Thêm một sách mới vào thư viện |
| Status thành công | `201 Created` |

### Request body ví dụ

```json
{
  "title": "Thiet ke Web Service",
  "author": "Le Van C",
  "year": 2024,
  "available": true
}
```

### Response thành công ví dụ

```json
{
  "id": 3,
  "title": "Thiet ke Web Service",
  "author": "Le Van C",
  "year": 2024,
  "available": true
}
```

### Mã lỗi có thể xảy ra

| Mã lỗi | Tình huống |
|---|---|
| `400 Bad Request` | Dữ liệu gửi lên thiếu trường bắt buộc như `title` hoặc `author` |
| `409 Conflict` | Sách đã tồn tại trong hệ thống |

---

## 1.4. Cập nhật toàn bộ thông tin sách theo id

| Thành phần | Nội dung |
|---|---|
| HTTP method | `PUT` |
| URL | `/books/{id}` |
| Ví dụ | `/books/1` |
| Chức năng | Cập nhật toàn bộ thông tin của một sách |
| Status thành công | `200 OK` |

### Request body ví dụ

```json
{
  "title": "Lap trinh Java nang cao",
  "author": "Nguyen Van A",
  "year": 2025,
  "available": false
}
```

### Response thành công ví dụ

```json
{
  "id": 1,
  "title": "Lap trinh Java nang cao",
  "author": "Nguyen Van A",
  "year": 2025,
  "available": false
}
```

### Mã lỗi có thể xảy ra

| Mã lỗi | Tình huống |
|---|---|
| `400 Bad Request` | Body thiếu dữ liệu bắt buộc hoặc sai định dạng |
| `404 Not Found` | Không tìm thấy sách cần cập nhật |

---

## 1.5. Xóa một sách theo id

| Thành phần | Nội dung |
|---|---|
| HTTP method | `DELETE` |
| URL | `/books/{id}` |
| Ví dụ | `/books/1` |
| Chức năng | Xóa một sách theo id |
| Status thành công | `204 No Content` |

### Response thành công

Không có body trả về.

### Mã lỗi có thể xảy ra

| Mã lỗi | Tình huống |
|---|---|
| `400 Bad Request` | id không hợp lệ |
| `404 Not Found` | Không tìm thấy sách cần xóa |

---

## 1.6. Tìm sách theo tác giả

| Thành phần | Nội dung |
|---|---|
| HTTP method | `GET` |
| URL | `/books?author={authorName}` |
| Ví dụ | `/books?author=Nguyen Van A` |
| Chức năng | Tìm danh sách sách theo tác giả |
| Status thành công | `200 OK` |

### Response thành công ví dụ

```json
[
  {
    "id": 1,
    "title": "Lap trinh Java co ban",
    "author": "Nguyen Van A",
    "year": 2022,
    "available": true
  }
]
```

### Mã lỗi có thể xảy ra

| Mã lỗi | Tình huống |
|---|---|
| `400 Bad Request` | Query parameter `author` bị thiếu hoặc rỗng |
| `500 Internal Server Error` | Server lỗi khi xử lý tìm kiếm |

---

# 2. Ví dụ cụ thể cho 2 request/response

## 2.1. Thêm một sách mới thành công

### Request

```http
POST /books HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Accept: application/json
```

### Body

```json
{
  "title": "Nhap mon Spring Boot",
  "author": "Pham Van D",
  "year": 2024,
  "available": true
}
```

### Response

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /books/4
```

### Body

```json
{
  "id": 4,
  "title": "Nhap mon Spring Boot",
  "author": "Pham Van D",
  "year": 2024,
  "available": true
}
```

### Giải thích

- Sử dụng `POST` vì đây là thao tác tạo tài nguyên mới.
- Trả về `201 Created` vì sách đã được tạo thành công.
- Header `Location: /books/4` cho biết URL của tài nguyên mới.

---

## 2.2. Tìm sách theo tác giả không có kết quả

### Request

```http
GET /books?author=KhongTonTai HTTP/1.1
Host: localhost:8080
Accept: application/json
```

### Response

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### Body

```json
[]
```

### Giải thích

- Request hợp lệ nhưng không tìm thấy sách nào phù hợp.
- Trả về `200 OK` với mảng rỗng `[]`.
- Không nên trả `404 Not Found` trong trường hợp tìm kiếm danh sách không có kết quả, vì endpoint vẫn tồn tại và request vẫn xử lý thành công.

---

# 3. Thực hành trên Postman Mock Server

## 3.1. Tạo Collection

Trong Postman:

```text
New → Collection
```

Đặt tên collection:

```text
Library_API_Mock
```

---

## 3.2. Tạo các request mẫu

Tạo các request sau trong collection:

| Tên request | Method | URL mẫu |
|---|---|---|
| Get all books | `GET` | `/books` |
| Get book by id | `GET` | `/books/1` |
| Create book | `POST` | `/books` |
| Update book | `PUT` | `/books/1` |
| Delete book | `DELETE` | `/books/1` |
| Search books by author | `GET` | `/books?author=Nguyen Van A` |

---

## 3.3. Tạo Example Response cho từng request

Với mỗi request:

```text
Send → Save Response → Save as Example
```

Sau đó chỉnh status code và response body đúng theo thiết kế.

Ví dụ với `GET /books`:

```json
[
  {
    "id": 1,
    "title": "Lap trinh Java co ban",
    "author": "Nguyen Van A",
    "year": 2022,
    "available": true
  },
  {
    "id": 2,
    "title": "Co so du lieu",
    "author": "Tran Thi B",
    "year": 2021,
    "available": false
  }
]
```

---

## 3.4. Tạo Mock Server

Thực hiện:

```text
Collection → More Actions → Mock Collection
```

Cấu hình:

```text
Mock server name: Library_API_Mock_Server
Environment: No environment
Save mock server URL: Yes
```

Postman sẽ tạo một URL mock server dạng:

```text
https://xxxxxxxx.mock.pstmn.io
```

---

## 3.5. Gửi thử request đến Mock Server

Ví dụ:

```http
GET https://xxxxxxxx.mock.pstmn.io/books
```

Kết quả mong đợi:

```http
200 OK
```

Body:

```json
[
  {
    "id": 1,
    "title": "Lap trinh Java co ban",
    "author": "Nguyen Van A",
    "year": 2022,
    "available": true
  },
  {
    "id": 2,
    "title": "Co so du lieu",
    "author": "Tran Thi B",
    "year": 2021,
    "available": false
  }
]
```

---

## 3.6. Export Collection để nộp

Thực hiện:

```text
Collection → More Actions → Export
```

Chọn:

```text
Collection v2.1
```

File nộp có dạng:

```text
Library_API_Mock.postman_collection.json
```

---

# 4. Câu hỏi lý thuyết: Sự khác nhau giữa PUT và PATCH

## 4.1. PUT là gì?

`PUT` dùng để cập nhật toàn bộ tài nguyên.

Khi dùng `PUT`, client thường phải gửi đầy đủ thông tin của đối tượng cần cập nhật.

Ví dụ cập nhật toàn bộ sách:

```http
PUT /books/1
```

```json
{
  "title": "Lap trinh Java nang cao",
  "author": "Nguyen Van A",
  "year": 2025,
  "available": false
}
```

Nếu thiếu trường, server có thể hiểu là trường đó bị xóa hoặc bị đặt về giá trị mặc định, tùy cách thiết kế API.

---

## 4.2. PATCH là gì?

`PATCH` dùng để cập nhật một phần tài nguyên.

Client chỉ gửi những trường cần thay đổi.

Ví dụ chỉ cập nhật trạng thái còn sách:

```http
PATCH /books/1
```

```json
{
  "available": false
}
```

Các trường khác như `title`, `author`, `year` vẫn giữ nguyên.

---

## 4.3. So sánh PUT và PATCH

| Tiêu chí | PUT | PATCH |
|---|---|---|
| Mục đích | Cập nhật toàn bộ tài nguyên | Cập nhật một phần tài nguyên |
| Dữ liệu gửi lên | Thường gửi đầy đủ các trường | Chỉ gửi trường cần thay đổi |
| Mức độ thay đổi | Ghi đè toàn bộ object | Chỉ sửa một phần object |
| Ví dụ | Sửa toàn bộ thông tin sách | Chỉ sửa trạng thái `available` |

---

## 4.4. Trong bài cập nhật sách nên dùng PUT hay PATCH?

Trong bài tập này nên dùng `PUT`.

Lý do:

- Yêu cầu đề bài là **cập nhật toàn bộ thông tin sách theo id**.
- Khi cập nhật toàn bộ tài nguyên, `PUT` phù hợp hơn `PATCH`.
- Client sẽ gửi đầy đủ các trường: `title`, `author`, `year`, `available`.
- Server thay thế thông tin cũ của sách bằng thông tin mới.

Nếu bài toán chỉ yêu cầu sửa một phần, ví dụ chỉ đổi trạng thái `available`, khi đó nên dùng `PATCH`.

---

# 5. Tổng kết

Qua bài tập này đã thiết kế được API quản lý thư viện với các thao tác chính:

- Lấy danh sách sách.
- Lấy chi tiết sách.
- Thêm sách mới.
- Cập nhật sách.
- Xóa sách.
- Tìm sách theo tác giả.
- Sử dụng đúng HTTP method và status code.
- Biết cách tạo Mock Server bằng Postman.
- Phân biệt được `PUT` và `PATCH`.
