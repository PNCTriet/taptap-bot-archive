# Brief demo v5 - Idea 1 Summit Your Drawing (Thư, 16/11/2026)

Làm tiếp từ demo v4 (/workspace/summit-demo-v4.zip).

## 1. Đổi art style UI
- UI chuyển sang line art trắng đen, theo ref `ref-ui-lineart-bw.png` (game mèo của kkiruk studio): nền trắng, nét đen mảnh, button bo tròn viền đen, gần như không có màu. Có thể giữ một chút điểm nhấn vàng nhạt như nút trong ref
- **Bản đồ giữ nguyên** như v4
- Tham khảo cách làm button và bố cục của ref: thanh trên cùng gọn, nút tròn ở góc dưới, popup thông tin dạng card có viền

## 2. Hướng dẫn lần đầu quét NFC (onboarding)
- Chỉ hiện ở lần quét NFC đầu tiên
- Màn hình tối đi một chút, hiện thông báo: "Bạn có 60s để vẽ hình con vật [tên con vật]"
- Có 2 nút: **Tiếp theo** và **Bỏ qua**
  - Bỏ qua: vào thẳng artboard vẽ
  - Tiếp theo: giữ màn tối, highlight lần lượt từng phần kèm note:
    a) Thanh thời gian: "Thời gian còn lại của bạn"
    b) Bút vẽ: "Dùng để vẽ"
    c) Hoàn tác: "Hoàn tác phần bạn vừa vẽ"
    d) Tẩy: "Dùng để xóa"
    e) Hoàn thành: "Dùng khi bạn đã hoàn thành bức vẽ"
- Đổi nút "Xong" thành **"Hoàn thành"** ở mọi chỗ

## 3. Màn hình sau khi bấm Hoàn thành
- Hình vẽ thu nhỏ vào một khung ở phía trên giữa màn hình
- Phía sau khung có hiệu ứng ta-da chúc mừng: nét line đen tỏa ra
- Phía dưới giữa màn hình là fact của con vật vừa vẽ, nội dung xem file `fact-sau-khi-ve.md`
- **Riêng sư tử (tưởng niệm Mimi):** nền đổi đen, nét vẽ người dùng đổi trắng, có đốm hoa trắng rơi xuống. Không dùng hiệu ứng ta-da

## Fact 15 con (copy đúng chữ)
1. Capybara: Tiệc đầy tháng Anh, Yêu, Em, 3 bé capy mới sinh, sáng 15/11/2026
2. Meerkat: Thay phiên nhau đứng gác, thấy chuyển động lạ là kêu báo động
3. Voi: Cụ voi Chuông đã hơn 67 tuổi, về từ Campuchia khi còn nhỏ
4. Hươu cao cổ: Hoa văn đốm như vân tay, không con nào giống con nào
5. Tê giác: Mỗi ngày ăn khoảng 90 kg cỏ, mê bắp trái
6. Ngựa vằn: Sọc mỗi con là duy nhất, dưới lớp lông là da màu đen
7. Đà điểu: Loài chim duy nhất có 2 ngón chân
8. Hà mã: Ăn cỏ nhưng lực cắn khoảng 800 kg/cm²
9. Hổ: Hổ Bengal Nhất trông ngầu nhưng nghịch, đêm có tour hay bứt cây kiểng
10. Sư tử: Mimi mất chiều 21/10/2026, thọ 18 tuổi, suy đa cơ quan vì tuổi già, là sư tử cuối cùng ở TCV
11. Gấu ngựa: Valentine 14/2/2025, TCV kỷ niệm 30 năm Misa và Misi về chung chuồng (từ 1995); hơn 30 tuổi, chưa có con
12. Vượn má vàng: Sợ nước, không biết bơi, chưa bao giờ rời đảo
13. Hồng hạc: Bố mẹ nuôi con bằng "sữa diều" màu đỏ tươi, dễ tưởng là máu
14. Công: Có 11 kiểu tiếng kêu; ở TCV được thả bán tự nhiên nên dễ bắt gặp
15. Cá sấu: Nuốt sỏi để tiêu hóa và giữ thăng bằng khi lặn

## Giữ nguyên
Font Quicksand (tiêu đề) và Be Vietnam Pro, mobile-first, chạy được trên điện thoại và desktop, các phần giả lập NFC, login Google, chỉ đường như v4.

## Giao file
Xuất /workspace/summit-demo-v5.zip kèm screenshot ở /workspace/summit-demo/screenshots/v5/ (gồm các bước onboarding, màn sau khi vẽ của 1 con thường và của sư tử).
