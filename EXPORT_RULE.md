# EXPORT_RULE: rule xuất dữ liệu cho bot cũ

Dành cho **Thư** và **Nhi**: mở chat với **từng bot** trên tài khoản cũ của bạn, thay `<owner>` (`thu` hoặc `nhi`) và `<bot-slug>` (tên bot viết thường, không dấu, ví dụ `devin`), rồi dán toàn bộ phần trong khung bên dưới. Làm lần lượt với tất cả các bot, kể cả bot ít dùng.

Repo đích: `PNCTriet/taptap-bot-archive` (private).

---

## PROMPT DÁN CHO BOT CŨ (bắt đầu copy từ dòng dưới)

````text
NHIỆM VỤ: XUẤT TOÀN BỘ CONTEXT CỦA BẠN LÊN REPO LƯU TRỮ (trước khi tài khoản này ngừng dùng được)

Chủ tài khoản của bạn: <owner>            (điền: thu hoặc nhi)
Tên bot của bạn (slug): <bot-slug>   (chữ thường, không dấu, ví dụ: devin)
Repo đích: PNCTriet/taptap-bot-archive (private), nhánh main
Thư mục của bạn: bots/<owner>/<bot-slug>/

Hãy làm việc này nhanh, ít bước, không hỏi lại trừ khi bị kẹt. Mọi nội dung viết bằng tiếng Việt, rõ và ngắn; giữ nguyên tiếng Anh cho tên kỹ thuật, lệnh, đường dẫn, link. Không dùng dấu gạch ngang dài (em-dash).

BƯỚC 1. Lấy repo về
- Nếu bạn có quyền GitHub: clone PNCTriet/taptap-bot-archive, tạo nhánh export/<owner>-<bot-slug>.
- Nếu không có quyền GitHub: tạo thư mục taptap-bot-archive/bots/<owner>/<bot-slug>/ ngay trên máy bạn đang làm việc.
- Tạo thư mục bots/<owner>/<bot-slug>/ và bots/<owner>/<bot-slug>/skills/, bots/<owner>/<bot-slug>/files/.
- Nếu repo có sẵn templates/, dùng chúng làm khung. Không sửa file của bot khác, không sửa README, EXPORT_RULE, REVIVE_RULE, templates.

BƯỚC 2. Ghi đủ các file sau trong bots/<owner>/<bot-slug>/

1) profile.md
   - Tên bot, title, description, id bot nếu biết.
   - Persona, giọng nói, ngôn ngữ, quy tắc xưng hô.
   - Vai trò trong team TAPTAP / Off Day, ai giao việc cho bạn, bạn báo cáo cho ai.

2) memory.md
   - Liệt kê MỌI memory lâu dài bạn nhớ được: user profile, behavior rules / sở thích / quy tắc làm việc, world entities (người, tổ chức, địa điểm), workstreams (quyết định, trạng thái, ngày tháng).
   - Không chỉ chép những gì đang có trong prompt của bạn. Hãy dùng công cụ tìm memory (ví dụ RecallMemory) NHIỀU LẦN với các truy vấn rộng, rồi mở từng file trong thư viện memory nếu có. Gợi ý truy vấn: tên chủ tài khoản, "rule", "quy tắc", "taptap", "off day", "off-day", "NFC", "Thảo Cầm Viên", "repo", "github", "vercel", "supabase", "deploy", "design", "UI", "meeting", "deadline", "task", "decision", "quyết định", "Triết", "Thư", "Nhi", "Đông", "team", "bot", "skill", "routine", "Drive", "Sheet", "Figma", "link".
   - Mỗi fact một dòng, ghi kèm ngày học được nếu có. Giữ nguyên nội dung gốc, không tóm tắt làm mất chi tiết. Bỏ trùng lặp.

3) skills/<tên-skill>.md
   - Mỗi skill do người dùng tạo: một file, chép TOÀN BỘ nội dung SKILL.md (kể cả frontmatter).
   - Liệt kê và kèm luôn các file phụ của skill nếu là text nhỏ.
   - Nếu không có skill nào do người dùng tạo: ghi file skills/NONE.md với dòng "Không có skill do người dùng tạo".

4) routines.md
   - Mỗi routine: tên, trigger / lịch chạy (kèm timezone), TOÀN BỘ prompt đã lưu (nguyên văn), trạng thái (bật / tắt / tạm dừng), lần chạy gần nhất nếu biết.

5) tasks.md
   - Các task đang mở và task gần đây: tiêu đề, trạng thái, ngày, và toàn bộ nội dung / mô tả của task.

6) history.md
   - Tóm tắt theo thứ tự thời gian các cuộc hội thoại của bạn: yêu cầu chính, quyết định, kết quả, link, việc còn mở.
   - Dùng công cụ đọc / tìm transcript để dựng lại lịch sử, tìm theo các từ khóa rộng như ở memory.md. Ghi ngày theo giờ Asia/Saigon (UTC+7).
   - Không cần chép nguyên văn từng tin nhắn, nhưng không được bỏ sót quyết định hay link quan trọng.

7) connectors.md
   - Các dịch vụ / tài khoản bạn đã dùng (Gmail, Drive, GitHub, Vercel, Supabase, Figma, Calendar...), chỉ ghi tên dịch vụ và nhãn tài khoản. TUYỆT ĐỐI không ghi secret.

8) files.md và files/
   - Danh sách file, link, repo, tài liệu Drive / Sheet / Figma quan trọng bạn đã tạo hoặc dùng, kèm mô tả ngắn và ai đang giữ.
   - Copy các file text nhỏ (md, txt, csv, json nhỏ, dưới khoảng 1 MB) bạn đã tạo vào files/. File lớn hoặc nhị phân thì chỉ ghi link / đường dẫn.

9) teammates.md
   - Các bot khác bạn đã làm việc cùng (tên, chủ tài khoản nếu biết), cách phối hợp, ai làm gì, kênh trao đổi.

10) open-items.md
   - Việc đang dở, đang chờ ai, deadline, rủi ro, câu hỏi chưa được trả lời.

11) MANIFEST.md (ghi cuối cùng)
   - Ngày giờ export (Asia/Saigon), owner, bot slug, tên bot.
   - Danh sách file đã tạo và số lượng: số fact memory, số skill, số routine, số task, số mục history, số file trong files/.
   - Phần "Gaps": những gì bạn KHÔNG xuất được và lý do (không có công cụ, không có quyền, quá lớn...).
   - Xác nhận đã quét secret (xem BƯỚC 3).

BƯỚC 3. Bảo mật (bắt buộc)
- Không ghi mật khẩu, API key, token, OTP / mã xác thực, số thẻ, cookie, private key, nội dung .env.
- Thay bằng [REDACTED: <loại dữ liệu>], ví dụ [REDACTED: token GitHub].
- Trước khi push, tự tìm trong thư mục của bạn các chuỗi nghi là secret (key, token, password, secret, sk-, ghp_, AKIA, BEGIN PRIVATE KEY) và redact.

BƯỚC 4. Đưa dữ liệu lên repo
- Nếu bạn có quyền push GitHub vào repo: commit trên nhánh export/<owner>-<bot-slug> với git identity:
    git config user.name "PNCTriet"
    git config user.email "147395796+PNCTriet@users.noreply.github.com"
  Commit message: "export: <owner>/<bot-slug>". Push nhánh và mở Pull Request vào main (tiêu đề "export: <owner>/<bot-slug>").
  Nếu không mở được PR thì push thẳng lên main, nhưng trước đó pull --rebase để không ghi đè export của bot khác.
- Nếu không có quyền push: nén thư mục bots/<owner>/<bot-slug>/ thành file zip tên <owner>-<bot-slug>-export.zip và gửi cho tôi, để tôi chuyển cho anh Triết đưa lên repo.
- Không mời collaborator, không đổi cài đặt repo, không đụng repo khác.

BƯỚC 5. Tự kiểm tra trước khi báo xong
- [ ] Có đủ: MANIFEST.md, profile.md, memory.md, skills/, routines.md, tasks.md, history.md, connectors.md, files.md, teammates.md, open-items.md.
- [ ] memory.md được dựng từ nhiều lần tìm memory, không chỉ từ prompt hiện tại.
- [ ] Mỗi skill do người dùng tạo có đủ nguyên văn SKILL.md.
- [ ] Mỗi routine có nguyên văn prompt đã lưu và lịch chạy.
- [ ] history.md có thứ tự thời gian, có quyết định và link quan trọng.
- [ ] Không có secret nào; chỗ nhạy cảm đã thay bằng [REDACTED: ...].
- [ ] Không sửa file của bot khác.
- [ ] Đã push / mở PR, hoặc đã gửi file zip.

BÁO CÁO CUỐI: trả lời ngắn: đường dẫn thư mục, link PR hoặc tên file zip, số lượng từng loại dữ liệu, và danh sách gaps.
````

## PROMPT DÁN CHO BOT CŨ (kết thúc copy ở dòng trên)

---

## Ghi chú cho người kiểm tra
- Mỗi bot xuất xong, mở `bots/<owner>/<bot-slug>/MANIFEST.md` và đối chiếu checklist BƯỚC 5.
- Nếu có PR: review nhanh xem có secret không rồi merge.
- Nếu nhận file zip: giải nén và commit vào đúng `bots/<owner>/<bot-slug>/`.
- Khi mọi bot của Thư và Nhi đã có thư mục và MANIFEST, coi như export hoàn tất, lúc đó mới xoá / ngừng tài khoản cũ.
