# PHẦN 1 – PHÂN TÍCH

## Vì sao nên đưa cấu hình vào application.properties thay vì hard-code?

Trong ứng dụng Spring Boot, việc viết cứng (hard-code) các giá trị như tên bệnh viện, hotline vào code Java là không tối ưu và gây khó bảo trì.

---

## 1. Dễ bảo trì và thay đổi

Nếu giá trị được viết trong code:

- Khi thay đổi tên bệnh viện hoặc hotline
- Phải sửa nhiều file Java khác nhau

Nếu dùng application.properties:

- Chỉ cần sửa 1 nơi duy nhất
- Không cần sửa code

---

## 2. Tách biệt cấu hình và logic

- Code Java: xử lý logic
- File properties: chứa cấu hình

Điều này giúp:
- Code sạch hơn
- Dễ đọc hơn
- Tuân theo nguyên tắc Clean Code

---

## 3. Dễ deploy nhiều môi trường

Có thể dùng nhiều file:

- application-dev.properties
- application-prod.properties

Mỗi môi trường có cấu hình khác nhau mà không cần sửa code.

---

## 4. Tăng tính linh hoạt

Có thể thay đổi cấu hình mà không cần build lại project (trong nhiều trường hợp).

---

## 5. Kết luận

Việc sử dụng application.properties giúp:

- Dễ bảo trì
- Dễ cấu hình
- Tách biệt rõ ràng giữa cấu hình và logic
- Phù hợp với hệ thống lớn