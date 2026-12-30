# LANGUAGES

> Đây là bản công khai của một dự án nhóm. Dự án được phát triển trong repo gốc của nhóm
> với khoảng 310 commit, hoàn thành tháng 7/2025. Lịch sử commit không được đưa sang,
> nên repo này chỉ chứa mã nguồn ở phiên bản cuối.

Nền tảng luyện thi IELTS trực tuyến với đủ bốn kỹ năng. Bài viết và bài nói được AI chấm và nhận xét, giáo viên có thể chấm lại bài viết.

## Tính năng

**Học viên**

- Làm bài thi Listening, Reading, Writing, Speaking hoặc bài thi đầy đủ
- Thi nói bằng micro trên trình duyệt: hệ thống chuyển giọng nói thành văn bản, phân tích phát âm và ngữ điệu
- Học từ vựng qua danh sách và trò chơi ghép cặp, đọc mẹo làm bài
- Xem lịch sử làm bài và bảng xếp hạng học viên
- Nâng cấp tài khoản Premium qua VNPay

**Giáo viên và quản lý**

- Tạo đề thi, chấm bài viết, thêm từ vựng
- Duyệt đề, quản lý người dùng, xử lý báo cáo và giao dịch

## Công nghệ

| Phần | Công nghệ |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS 4, Radix UI, Ant Design |
| Backend | Java 17, Spring Boot 3.5, Spring Security (JWT, Google OAuth2) |
| Cơ sở dữ liệu | MongoDB |
| AI và giọng nói | OpenAI (GPT, Whisper), Azure Speech, Praat |
| Dịch vụ ngoài | AWS S3 (lưu tệp), VNPay (thanh toán), Gmail SMTP (email) |

## Cấu trúc

```text
backend/ielts/    REST API (Spring Boot)
ReactFrontEnd/    Giao diện (React, Vite)
```

## Chạy trên máy

Cần có JDK 17 trở lên, Node.js và MongoDB.

1. Đặt các biến môi trường liệt kê trong `backend/ielts/.env.example`. Spring Boot không tự đọc file này, nên hãy đặt biến trong shell hoặc trong cấu hình chạy của IDE.

2. Chạy backend tại http://localhost:8080:

   ```bash
   cd backend/ielts
   ./mvnw spring-boot:run
   ```

3. Chạy giao diện tại http://localhost:5173:

   ```bash
   cd ReactFrontEnd
   cp .env.example .env
   npm install
   npm run dev
   ```

Phần phân tích ngữ điệu bài nói cần cài Praat và các script Praat trên máy chủ. Đường dẫn được khai báo trong `ProsodyService.java`, còn các script không kèm trong repo này.
