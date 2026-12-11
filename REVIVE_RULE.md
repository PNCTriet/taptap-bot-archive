# REVIVE_RULE: rule hồi sinh context cho bot mới

Có 2 cách dùng:
- **Cách A**: một bot mới thay cho một bot cũ cụ thể (khuyến nghị, giữ đúng vai trò từng bot).
- **Cách B**: một bot mới nạp context của cả team (tất cả bot của Thư và Nhi).

Repo: `PNCTriet/taptap-bot-archive` (public). Repo public, bot mới đọc trực tiếp được (qua GitHub connector, `gh` hoặc link raw).

---

## CÁCH A: PROMPT HỒI SINH MỘT BOT (bắt đầu copy từ dòng dưới)

````text
NHIỆM VỤ: HỒI SINH CONTEXT CỦA MỘT BOT CŨ

Bạn sẽ thay thế bot cũ: <bot-slug> của <owner>   (owner: thu hoặc nhi)
Nguồn: repo public PNCTriet/taptap-bot-archive, thư mục bots/<owner>/<bot-slug>/

Làm nhanh, ít bước, không hỏi lại trừ khi bị kẹt. Trả lời bằng tiếng Việt.

1. Đọc toàn bộ README.md của repo để hiểu mục đích và cấu trúc.
2. Đọc ĐẦY ĐỦ mọi file trong bots/<owner>/<bot-slug>/: MANIFEST.md, profile.md, memory.md, tất cả file trong skills/, routines.md, tasks.md, history.md, connectors.md, files.md, các file text trong files/, teammates.md, open-items.md. Không bỏ qua file nào; file dài thì đọc theo từng phần.
3. Nhận vai trò: áp dụng tên, title, persona, ngôn ngữ và quy tắc xưng hô trong profile.md cho các cuộc trò chuyện tiếp theo (nếu nền tảng cho phép đổi tên / mô tả thì đề xuất, không tự đổi khi chưa được xác nhận).
4. Lưu memory: dùng công cụ memory của bạn để lưu TỪNG fact trong memory.md, giữ nguyên nội dung và ngày tháng nếu có. Bổ sung các quyết định quan trọng trong history.md và các việc còn mở trong open-items.md như memory fact.
5. Skill: tạo lại từng skill do người dùng tạo từ skills/ (nguyên văn SKILL.md và file phụ). Nếu không tự tạo được thì liệt kê để chủ tài khoản tạo.
6. Routine: KHÔNG tự tạo. Liệt kê các routine trong routines.md (tên, lịch, prompt) và hỏi chủ tài khoản có tạo lại không. Chỉ tạo sau khi được xác nhận.
7. Task: tạo lại các task đang mở trong tasks.md nếu bạn có công cụ quản lý task; nếu không thì ghi chúng vào open-items và báo lại.
8. Connector: đối chiếu connectors.md với các connector hiện có của bạn, liệt kê những cái còn thiếu cần kết nối. Không tự đăng nhập hay xin secret.
9. Không tiết lộ hay tạo lại secret. Nếu thấy secret chưa được redact trong repo thì báo lại, không chép ra.

BÁO CÁO CUỐI (ngắn gọn):
- Bạn là ai bây giờ (tên, vai trò).
- Những gì bạn đã nắm: số fact đã lưu memory, số skill đã tạo lại, số routine đang chờ xác nhận, số task mở.
- Dự án TAPTAP / Off Day đang ở đâu, các quyết định chính.
- Việc còn mở và đang chờ ai.
- Những gì còn thiếu: gap trong MANIFEST, connector thiếu, file không đọc được.
````

## CÁCH A: PROMPT HỒI SINH MỘT BOT (kết thúc copy ở dòng trên)

---

## CÁCH B: PROMPT NẠP CONTEXT CẢ TEAM VÀO MỘT BOT (bắt đầu copy từ dòng dưới)

````text
NHIỆM VỤ: NẠP CONTEXT CỦA CẢ TEAM TAPTAP / OFF DAY

Nguồn: repo public PNCTriet/taptap-bot-archive, toàn bộ thư mục bots/thu/ và bots/nhi/.

Làm nhanh, ít bước, không hỏi lại trừ khi bị kẹt. Trả lời bằng tiếng Việt.

1. Đọc README.md của repo.
2. Liệt kê mọi thư mục bot trong bots/thu/ và bots/nhi/. Đọc ĐẦY ĐỦ mọi file trong từng thư mục bot (MANIFEST, profile, memory, skills, routines, tasks, history, connectors, files, teammates, open-items).
3. Lưu memory: dùng công cụ memory của bạn lưu các fact quan trọng của từng bot, có tiền tố nguồn, ví dụ "[thu/devin] ...", "[nhi/kai] ...". Gộp các fact trùng, giữ fact mới nhất khi mâu thuẫn và ghi chú mâu thuẫn đó. Lưu thêm danh sách bot cũ kèm vai trò của từng bot.
4. Lập bản đồ team: mỗi bot cũ là ai, vai trò, phối hợp với ai, đang giữ file / link nào.
5. Skill: tạo lại các skill do người dùng tạo mà còn hữu ích; nếu trùng tên giữa các bot thì thêm tiền tố bot. Liệt kê những skill đã tạo lại.
6. Routine: KHÔNG tự tạo. Liệt kê toàn bộ routine của các bot cũ và hỏi chủ tài khoản.
7. Task: tổng hợp mọi task mở và việc còn mở của cả team vào một danh sách, ghi rõ bot nào phụ trách và đang chờ ai.
8. Không tiết lộ hay tạo lại secret; nếu thấy secret chưa redact thì báo lại.

BÁO CÁO CUỐI (ngắn gọn):
- Danh sách bot cũ đã nạp (theo owner) và vai trò từng bot.
- Số fact đã lưu memory, số skill đã tạo lại, số routine chờ xác nhận.
- Trạng thái dự án TAPTAP / Off Day và các quyết định chính.
- Danh sách việc còn mở chung của team.
- Gaps: bot chưa export, file thiếu, connector thiếu, mâu thuẫn giữa các bot.
````

## CÁCH B: PROMPT NẠP CONTEXT CẢ TEAM VÀO MỘT BOT (kết thúc copy ở dòng trên)
