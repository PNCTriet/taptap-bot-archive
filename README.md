# taptap-bot-archive

Kho lưu toàn bộ context của các bot Grok Bot trên tài khoản của **Thư** và **Nhi** (dự án TAPTAP / Off Day).
Mục đích: trước khi hai tài khoản này ngừng dùng được, mỗi bot đẩy hết dữ liệu của mình lên đây dưới dạng Markdown. Sau đó, bot trên một tài khoản khác có thể đọc lại và "hồi sinh" với đầy đủ context như trước.

## Bối cảnh dự án
- Off Day: nền tảng sưu tầm tem số bằng NFC, pilot tại Thảo Cầm Viên.
- Repo sản phẩm: `PNCTriet/taptap`.
- Repo planning: `dongnnh2112work/off-day-planning`, `dongnnh2112work/tap-tap`.

## Cấu trúc thư mục

```
taptap-bot-archive/
├── README.md              # file này
├── EXPORT_RULE.md         # rule dán cho từng bot CŨ (Thư / Nhi) để xuất dữ liệu
├── REVIVE_RULE.md         # rule dán cho bot MỚI để hồi sinh context
├── templates/             # mẫu cho từng file export
│   ├── profile.md
│   ├── memory.md
│   ├── skill.md
│   ├── routines.md
│   ├── tasks.md
│   ├── history.md
│   ├── connectors.md
│   ├── files.md
│   ├── teammates.md
│   ├── open-items.md
│   └── MANIFEST.md
└── bots/
    ├── thu/
    │   └── <bot-slug>/    # mỗi bot cũ của Thư một thư mục
    │       ├── MANIFEST.md
    │       ├── profile.md
    │       ├── memory.md
    │       ├── skills/    # mỗi skill một file .md
    │       ├── routines.md
    │       ├── tasks.md
    │       ├── history.md
    │       ├── connectors.md
    │       ├── files.md
    │       ├── files/     # bản sao các file text nhỏ bot đã tạo
    │       ├── teammates.md
    │       └── open-items.md
    └── nhi/
        └── <bot-slug>/
```

- `<owner>`: `thu` hoặc `nhi` (chữ thường, không dấu).
- `<bot-slug>`: tên bot viết thường, không dấu, cách nhau bằng dấu gạch ngang. Ví dụ: `ivan`, `devin`, `kai`.

## Hướng dẫn nhanh 3 bước

1. **Xuất từ bot cũ**: Thư / Nhi mở chat với từng bot cũ của mình và dán prompt trong [EXPORT_RULE.md](EXPORT_RULE.md). Bot tự ghi các file md vào `bots/<owner>/<bot-slug>/`, rồi push lên repo hoặc gửi file zip.
2. **Kiểm tra**: anh Triết (hoặc chủ bot) mở `MANIFEST.md` của từng bot, đối chiếu checklist cuối EXPORT_RULE.md, và xác nhận không có secret nào bị commit.
3. **Hồi sinh trên tài khoản mới**: tạo bot mới, dán prompt trong [REVIVE_RULE.md](REVIVE_RULE.md) kèm `<owner>` và `<bot-slug>`. Bot mới đọc dữ liệu, lưu lại memory, tạo lại skill, và báo lại những gì đã nắm được.

## Quyền riêng tư
- Repo này là **public**: ai cũng đọc được. Chỉ ghi thông tin chấp nhận công khai.
- **Không bao giờ commit**: mật khẩu, API key, token, OTP / mã xác thực, số thẻ, cookie, private key, file `.env`.
- Gặp dữ liệu nhạy cảm thì thay bằng `[REDACTED: <loại dữ liệu>]`, ví dụ `[REDACTED: API key Supabase]`.
- Chỉ ghi tên / nhãn tài khoản dịch vụ (ví dụ "Gmail studio"), không ghi thông tin đăng nhập.
