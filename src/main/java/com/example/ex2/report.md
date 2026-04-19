Phần 1 – Phân tích logic
- @CookieValue("guest_name") mặc định required = true
- Khi truy cập lần đầu → trình duyệt chưa có cookie
- Spring sẽ ném Exception ngay trước khi vào method
- Method không được thực thi
- Vì vậy if (guestName == null) không bao giờ chạy tới
Kết luận:
→ Đoạn if vô dụng vì method chưa kịp chạy đã bị lỗi từ @CookieValue