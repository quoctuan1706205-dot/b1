# Tài liệu Thiết kế Kiến trúc RESTful API - Quản lý Công việc & Người dùng

Tài liệu này đặc tả thiết kế kiến trúc RESTful API cho hệ thống quản lý Công việc (Tasks) và Người dùng (Users). Thiết kế tuân thủ các quy tắc đặt tên chuẩn RESTful, sử dụng danh từ số nhiều, phân tách tài nguyên rõ ràng và cung cấp các quy tắc ràng buộc dữ liệu (Validation).

---

## 1. Thiết kế Thực thể (Entity Relationship & Logic)

Mỗi công việc (`Task`) thuộc về một người dùng (`User`). Đây là mối quan hệ **Nhiều - Một** (Many-to-One).

### Sơ đồ thực thể logic:
```mermaid
erDiagram
    USERS ||--o{ TASKS : "has"
    USERS {
        Long id PK
        String username
        String email
        String role
    }
    TASKS {
        Long id PK
        String title
        String description
        String priority
        String status
        Long userId FK
    }
```

---

## 2. Bảng tổng hợp các Endpoint

| STT | Chức năng | HTTP Method | Endpoint (URI) | Mô tả |
|---|---|---|---|---|
| **1** | Lấy danh sách người dùng | `GET` | `/api/v1/users` | Lấy toàn bộ người dùng trong hệ thống |
| **2** | Lấy danh sách công việc | `GET` | `/api/v1/tasks` | Lấy toàn bộ công việc (có hỗ trợ filter) |
| **3** | Tạo mới người dùng | `POST` | `/api/v1/users` | Đăng ký/Tạo mới thông tin người dùng |
| **4** | Tạo mới công việc | `POST` | `/api/v1/tasks` | Tạo công việc và liên kết với người dùng qua `userId` |
| **5** | Cập nhật vai trò người dùng | `PATCH` | `/api/v1/users/{id}/role` | Cập nhật vai trò (Role) của người dùng |
| **6** | Cập nhật trạng thái công việc | `PATCH` | `/api/v1/tasks/{id}/status` | Cập nhật trạng thái thực hiện công việc |
| **7** | Xóa người dùng | `DELETE` | `/api/v1/users/{id}` | Xóa người dùng khỏi hệ thống |
| **8** | Xóa công việc | `DELETE` | `/api/v1/tasks/{id}` | Xóa công việc khỏi hệ thống |
| **9** | Tìm các công việc có độ ưu tiên "high" | `GET` | `/api/v1/tasks?priority=high` | Tìm kiếm công việc theo độ ưu tiên |
| **10** | Tìm công việc độ ưu tiên "high" của User ID = 1 | `GET` | `/api/v1/tasks?priority=high&userId=1` | Tìm kiếm kết hợp đa tiêu chí |
| **11** | Liệt kê toàn bộ công việc của 1 người dùng | `GET` | `/api/v1/users/{userId}/tasks` | Truy vấn danh sách công việc theo tài nguyên cha |
| **12** | Gắn công việc cho người dùng | `PATCH` | `/api/v1/tasks/{taskId}/assign` | Liên kết công việc với một người dùng cụ thể |

---

## 3. Chi tiết Thiết kế Endpoint & Ví dụ Spring Boot

### 3.1. Nhóm API Quản lý Người dùng (Users)

#### A. Lấy danh sách toàn bộ người dùng
* **Endpoint:** `GET /api/v1/users`
* **Mã phản hồi thành công:** `200 OK`
* **Response Body:**
```json
[
  {
    "id": 1,
    "username": "nguyenvana",
    "email": "vana@example.com",
    "role": "USER"
  },
  {
    "id": 2,
    "username": "admin",
    "email": "admin@example.com",
    "role": "ADMIN"
  }
]
```

#### B. Tạo mới người dùng
* **Endpoint:** `POST /api/v1/users`
* **Mã phản hồi thành công:** `201 Created`
* **Request Body:**
```json
{
  "username": "tranvanb",
  "email": "vanb@example.com",
  "role": "USER"
}
```
* **Quy tắc Kiểm tra Dữ liệu (Validation):**
  * `username`: `@NotBlank`, `@Size(min = 3, max = 50)`
  * `email`: `@NotBlank`, `@Email`
  * `role`: `@NotBlank` (Giá trị hợp lệ: `USER`, `ADMIN`, `MANAGER`)
* **Spring Boot Controller Example:**
```java
@PostMapping("/users")
public ResponseEntity<UserResponse> createUser(@Valid @RequestBody UserCreateDto userDto) {
    UserResponse createdUser = userService.createUser(userDto);
    return new ResponseEntity<>(createdUser, HttpStatus.CREATED);
}
```

#### C. Cập nhật vai trò của người dùng
* **Endpoint:** `PATCH /api/v1/users/{id}/role`
* **Mã phản hồi thành công:** `200 OK`
* **Request Body:**
```json
{
  "role": "ADMIN"
}
```
* **Quy tắc Kiểm tra Dữ liệu (Validation):**
  * `role`: `@NotBlank`

#### D. Xóa người dùng khỏi hệ thống
* **Endpoint:** `DELETE /api/v1/users/{id}`
* **Mã phản hồi thành công:** `204 No Content` (hoặc `200 OK` kèm thông báo thành công)

---

### 3.2. Nhóm API Quản lý Công việc (Tasks)

#### A. Lấy danh sách toàn bộ công việc
* **Endpoint:** `GET /api/v1/tasks`
* **Mã phản hồi thành công:** `200 OK`
* **Response Body:**
```json
[
  {
    "id": 101,
    "title": "Viết tài liệu thiết kế API",
    "description": "Thiết kế RESTful API cho dự án b1",
    "priority": "high",
    "status": "in-progress",
    "userId": 1
  }
]
```

#### B. Tạo mới công việc (Liên kết với User qua ID)
* **Endpoint:** `POST /api/v1/tasks`
* **Mã phản hồi thành công:** `201 Created`
* **Request Body:**
```json
{
  "title": "Kiểm thử API",
  "description": "Thực hiện unit test các REST endpoint",
  "priority": "high",
  "status": "todo",
  "userId": 1
}
```
* **Quy tắc Kiểm tra Dữ liệu (Validation):**
  * `title`: `@NotBlank`, `@Size(max = 100)`
  * `priority`: `@NotBlank` (Giá trị hợp lệ: `low`, `medium`, `high`)
  * `status`: `@NotBlank` (Giá trị hợp lệ: `todo`, `in-progress`, `done`)
  * `userId`: `@NotNull` (Khóa ngoại trỏ đến User)
* **Spring Boot Controller Example:**
```java
@PostMapping("/tasks")
public ResponseEntity<TaskResponse> createTask(@Valid @RequestBody TaskCreateDto taskDto) {
    TaskResponse createdTask = taskService.createTask(taskDto);
    return new ResponseEntity<>(createdTask, HttpStatus.CREATED);
}
```

#### C. Cập nhật trạng thái một công việc
* **Endpoint:** `PATCH /api/v1/tasks/{id}/status`
* **Mã phản hồi thành công:** `200 OK`
* **Request Body:**
```json
{
  "status": "done"
}
```
* **Quy tắc Kiểm tra Dữ liệu (Validation):**
  * `status`: `@NotBlank`

#### D. Xóa một công việc
* **Endpoint:** `DELETE /api/v1/tasks/{id}`
* **Mã phản hồi thành công:** `204 No Content`

---

### 3.3. Nhóm API Truy vấn đặc thù (Tìm kiếm & Lọc)

#### A. Tìm các công việc có mức độ ưu tiên là "high"
* **Endpoint:** `GET /api/v1/tasks?priority=high`
* **Mã phản hồi thành công:** `200 OK`
* **Mô tả:** Sử dụng Query Parameter `priority` để lọc danh sách công việc.

#### B. Tìm các công việc có độ ưu tiên là "high" và được giao cho người dùng với id là 1
* **Endpoint:** `GET /api/v1/tasks?priority=high&userId=1`
* **Mã phản hồi thành công:** `200 OK`
* **Mô tả:** Lọc kết hợp nhiều điều kiện sử dụng các Query Parameters.

#### C. Liệt kê toàn bộ công việc của 1 người dùng
* **Endpoint:** `GET /api/v1/users/{userId}/tasks`
* **Mã phản hồi thành công:** `200 OK`
* **Mô tả:** Truy cập danh sách Tasks dưới dạng tài nguyên con (Sub-resource) của một User cụ thể.
* **Response Body:**
```json
[
  {
    "id": 101,
    "title": "Viết tài liệu thiết kế API",
    "description": "Thiết kế RESTful API cho dự án b1",
    "priority": "high",
    "status": "in-progress"
  }
]
```

#### D. Gắn công việc cho người dùng (Assign Task)
* **Endpoint:** `PATCH /api/v1/tasks/{taskId}/assign`
* **Mã phản hồi thành công:** `200 OK`
* **Request Body:**
```json
{
  "userId": 1
}
```
* **Quy tắc Kiểm tra Dữ liệu (Validation):**
  * `userId`: `@NotNull` (Kiểm tra xem User ID có hợp lệ và tồn tại trong hệ thống trước khi gán)
* **Mô tả:** Cập nhật khóa ngoại `userId` của công việc chỉ định sang người dùng mới.
