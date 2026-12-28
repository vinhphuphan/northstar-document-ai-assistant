# Checklist MVP

Làm từng phần, xong phần đang làm rồi mới sang phần sau. Mục tiêu là một app chạy được: đăng nhập, hỏi tiếng Việt, thấy câu trả lời kèm báo cáo và số trang, hoặc được báo khi báo cáo không đủ căn cứ, và xem lại hội thoại cũ.

Corpus chỉ gồm FPT, VCB, MWG, VIC, năm 2021–2025, báo cáo thường niên (BCTN) và báo cáo tài chính hợp nhất (BCTC). Không làm giá realtime, không đưa lời khuyên đầu tư.

Chưa làm trong MVP: tìm kiếm full-text, nhiều chỉ số tài chính, CANSLIM, streaming, agent framework, deploy.

## 1. Database

Tạo chỗ lưu dữ liệu trước. Chưa cần PDF, embedding, hay Gemini.

- [x] Tạo project Supabase và bật đăng nhập bằng email.
- [x] Lấy URL project, anon key, service role key, và connection string trực tiếp. Để key bí mật trong `backend/.env`, không commit.
- [ ] Thêm Alembic trong backend và khai báo bảng bằng SQLAlchemy.
- [ ] Bảng tài liệu: mã, năm, loại báo cáo (BCTN hoặc BCTC), tên file.
- [ ] Bảng đoạn văn: thuộc tài liệu nào, số trang, nội dung. Cột embedding để trống đến bước RAG.
- [ ] Bảng hội thoại và tin nhắn: thuộc user nào, nội dung, thời gian. Tin nhắn của trợ lý có chỗ ghi trích dẫn (mã, năm, loại báo cáo, trang, đoạn văn).
- [ ] Chạy migration bằng connection trực tiếp, không dùng transaction pooler.
- [ ] Kiểm tra trên Supabase là các bảng đã có.

**Xong khi:** các bảng tồn tại và migration chạy lại được từ đầu.

## 2. Backend

Nối FastAPI với database. API lúc này chỉ lưu và đọc dữ liệu, chưa trả lời bằng AI.

- [ ] Chạy backend (`uv sync`, `uv run uvicorn app.main:app --reload`) và kiểm tra `GET /health`.
- [ ] Đọc cấu hình từ `backend/app/config.py`. Thêm biến Supabase và database vào đó.
- [ ] Viết hàm lưu tài liệu, hội thoại, và tin nhắn.
- [ ] `POST /chats` tạo hội thoại. `GET /chats` và `GET /chats/{id}` chỉ trả hội thoại của user đang đăng nhập.
- [ ] `POST /chats/{id}/messages` lưu câu hỏi của user và một tin trả lời tạm (ví dụ xác nhận đã nhận câu hỏi).
- [ ] Kiểm tra JWT của Supabase trước các route trên. `GET /health` vẫn để public.
- [ ] Thử các route bằng `/docs` hoặc một file test: tạo hội thoại, gửi một câu, đọc lại đúng câu đó.

**Xong khi:** backend lưu được một câu hỏi và đọc lại được, đúng user.

## 3. Frontend

Giao diện để dùng API ở bước 2. Câu trả lời vẫn là tin tạm, chưa có RAG.

- [ ] Tạo app Vite + React + TypeScript bằng pnpm, theo `docs/guides/frontend-setup.md`.
- [ ] Đọc `VITE_API_BASE_URL`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` trong một file `src/lib/env.ts`.
- [ ] Trang đăng nhập bằng email.
- [ ] Trang chat: ô nhập câu hỏi, nút gửi, danh sách tin nhắn, danh sách hội thoại cũ.
- [ ] Gọi backend qua một API client dùng chung, gắn access token vào header.
- [ ] Có trạng thái đang gửi và một dòng báo lỗi khi request thất bại.
- [ ] Tự thử: đăng nhập, gửi một câu, tải lại trang, vẫn thấy câu đó. Đăng nhập user khác thì không thấy hội thoại kia.

**Xong khi:** hai việc trên làm được trên trình duyệt.

## 4. RAG

Phần này làm cho câu trả lời bám báo cáo. Làm một báo cáo chạy đúng đã, rồi mới nạp cả bộ.

- [ ] Sửa script tách PDF để nhận đường dẫn file. Tách một BCTN (ví dụ FPT 2024). Giữ số trang. So vài trang với file PDF, kể cả một trang có bảng.
- [ ] Chia text thành đoạn ngắn, không cắt ngang hai trang. Mỗi đoạn giữ mã, năm, loại báo cáo, số trang.
- [ ] Gọi Gemini để tạo embedding, ghi vào cột đã để trống ở bước 1. Chạy lại ingestion thì không tạo bản sao.
- [ ] Tìm vài đoạn gần nghĩa với câu hỏi nhất.
- [ ] Đổi tin trả lời tạm thành câu trả lời thật: chỉ dùng các đoạn vừa tìm được, trả lời tiếng Việt, kèm trích dẫn. Không có đoạn phù hợp thì nói không đủ thông tin, không gọi model bịa.
- [ ] Bỏ trích dẫn nào không thuộc các đoạn vừa tìm.
- [ ] Trên UI, hiện câu trả lời và đoạn nguồn (báo cáo, trang).
- [ ] Thử một câu có trong báo cáo và một câu không có (ví dụ giá cổ phiếu hôm nay).
- [ ] Khi một báo cáo đã đúng, nạp các báo cáo còn lại. Cho phép lọc theo mã và năm.
- [ ] Thử vài câu trong `docs/brief.md`. Sửa lỗi tách text hoặc tìm kiếm thấy rõ trước khi thêm tính năng mới.

**Xong khi:** user đăng nhập, hỏi về bốn công ty, thấy câu trả lời có trang để đối chiếu, hoặc thấy từ chối khi báo cáo không có căn cứ, và mở lại được hội thoại cũ.

## Sau MVP

- [ ] Thêm full-text search và trộn kết quả với vector search.
- [ ] Tính một chỉ số (ví dụ tăng trưởng doanh thu) bằng code Python, kèm số liệu gốc và trang. Model chỉ giải thích.
- [ ] Thêm chỉ số khác và tóm tắt bằng chứng CANSLIM, không biến thành khuyến nghị mua bán.
- [ ] Cải thiện bảng biểu và trang scan.
- [ ] Streaming, giao diện chat đầy đủ hơn.
- [ ] Deploy lên Railway và cập nhật README theo lệnh đã chạy thật.
