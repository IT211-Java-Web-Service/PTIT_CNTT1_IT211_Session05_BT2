# Thiết Kế RESTful API — Quản Lý Sách & Thẻ Mượn

---

## Mô hình dữ liệu

### Book
```json
{
  "id": 1,
  "title": "Tôi thấy hoa vàng trên cỏ xanh",
  "author": "Nguyễn Nhật Ánh",
  "year": 2010,
  "quantity": 5
}
```

### Loan
```json
{
  "id": 1,
  "bookId": 1,
  "borrowerName": "Trần Văn A",
  "borrowDate": "2024-06-01",
  "returnDate": null
}
```

---

## Bảng Thiết Kế Endpoint

| Chức năng | Method | URL | Query Params (nếu có) | Status thành công | Status lỗi (ví dụ) |
|-----------|--------|-----|----------------------|-------------------|---------------------|
| Lấy danh sách sách (phân trang & lọc theo tác giả) | GET | `/books` | `?page=1&limit=10&author=...` | 200 OK | 400 (sai tham số, page < 1) |
| Lấy chi tiết một sách | GET | `/books/{id}` | — | 200 OK | 404 (không tìm thấy sách) |
| Thêm sách mới | POST | `/books` | — | 201 Created | 400 (thiếu trường bắt buộc: title, author) |
| Cập nhật toàn bộ thông tin sách | PUT | `/books/{id}` | — | 200 OK | 404 (sách không tồn tại) |
| Cập nhật số lượng sách (chỉ 1 trường) | PATCH | `/books/{id}` | — | 200 OK | 400 (quantity < 0), 404 (không tìm thấy) |
| Xóa sách | DELETE | `/books/{id}` | — | 204 No Content | 404 (sách không tồn tại), 409 (sách đang được mượn) |
| Lấy danh sách thẻ mượn của một sách (sub-resource) | GET | `/books/{id}/loans` | `?status=active` (`active` = chưa trả) | 200 OK | 404 (sách không tồn tại) |
| Tạo thẻ mượn mới | POST | `/loans` | — | 201 Created | 400 (thiếu bookId hoặc borrowerName), 409 (sách hết hàng) |
| Lấy danh sách tất cả thẻ mượn | GET | `/loans` | `?page=1&limit=10&returned=false` | 200 OK | 400 (sai tham số) |
| Lấy chi tiết một thẻ mượn | GET | `/loans/{id}` | — | 200 OK | 404 (thẻ mượn không tồn tại) |
| Trả sách (cập nhật ngày trả) | PATCH | `/loans/{id}` | — | 200 OK | 400 (đã trả rồi), 404 (không tìm thấy thẻ) |
| Xóa thẻ mượn | DELETE | `/loans/{id}` | — | 204 No Content | 404 (không tìm thấy), 409 (thẻ chưa trả sách) |

---

## Ví dụ Request / Response

### 1. Lấy danh sách sách có lọc và phân trang
```
GET /books?page=2&limit=5&author=Nguyễn Nhật Ánh
```
**Response 200 OK:**
```json
{
  "page": 2,
  "limit": 5,
  "total": 12,
  "data": [
    { "id": 6, "title": "Cho tôi xin một vé đi tuổi thơ", "author": "Nguyễn Nhật Ánh", "year": 2008, "quantity": 3 }
  ]
}
```

---

### 2. Thêm sách mới
```
POST /books
Content-Type: application/json
```
**Body:**
```json
{
  "title": "Dế Mèn Phiêu Lưu Ký",
  "author": "Tô Hoài",
  "year": 1941,
  "quantity": 10
}
```
**Response 201 Created:**
```json
{
  "id": 42,
  "title": "Dế Mèn Phiêu Lưu Ký",
  "author": "Tô Hoài",
  "year": 1941,
  "quantity": 10
}
```

---

### 3. Cập nhật số lượng sách (PATCH — chỉ 1 trường)
```
PATCH /books/42
Content-Type: application/json
```
**Body:**
```json
{ "quantity": 15 }
```
**Response 200 OK:**
```json
{
  "id": 42,
  "title": "Dế Mèn Phiêu Lưu Ký",
  "author": "Tô Hoài",
  "year": 1941,
  "quantity": 15
}
```
> ✅ Các trường không gửi lên (title, author, year) được **giữ nguyên**.

---

### 4. Xóa sách
```
DELETE /books/42
```
**Response 204 No Content** *(không có body)*

**Response 409 Conflict** *(nếu sách đang được mượn):*
```json
{ "error": "Không thể xóa sách đang có người mượn." }
```

---

### 5. Lấy danh sách thẻ mượn của một sách (sub-resource)
```
GET /books/1/loans?status=active
```
**Response 200 OK:**
```json
[
  {
    "id": 3,
    "bookId": 1,
    "borrowerName": "Trần Văn A",
    "borrowDate": "2024-06-01",
    "returnDate": null
  }
]
```

---

### 6. Tạo thẻ mượn mới
```
POST /loans
Content-Type: application/json
```
**Body:**
```json
{
  "bookId": 1,
  "borrowerName": "Lê Thị B",
  "borrowDate": "2024-06-10"
}
```
**Response 201 Created:**
```json
{
  "id": 10,
  "bookId": 1,
  "borrowerName": "Lê Thị B",
  "borrowDate": "2024-06-10",
  "returnDate": null
}
```

---

### 7. Trả sách (PATCH — cập nhật returnDate)
```
PATCH /loans/10
Content-Type: application/json
```
**Body:**
```json
{ "returnDate": "2024-06-20" }
```
**Response 200 OK:**
```json
{
  "id": 10,
  "bookId": 1,
  "borrowerName": "Lê Thị B",
  "borrowDate": "2024-06-10",
  "returnDate": "2024-06-20"
}
```

---

## Ghi Chú Thiết Kế

| Nguyên tắc | Áp dụng trong thiết kế này |
|------------|---------------------------|
| Dùng danh từ số nhiều | `/books`, `/loans` |
| Sub-resource cho quan hệ 1-n | `/books/{id}/loans` — thẻ mượn thuộc về sách |
| PATCH thay vì PUT khi chỉ cập nhật 1 trường | PATCH `/books/{id}` chỉ cập nhật `quantity` |
| 204 khi xóa thành công | DELETE không cần trả dữ liệu về |
| 409 Conflict cho xung đột nghiệp vụ | Xóa sách đang mượn, mượn sách hết hàng |
| Query params cho lọc & phân trang | `?page`, `?limit`, `?author`, `?status` |
