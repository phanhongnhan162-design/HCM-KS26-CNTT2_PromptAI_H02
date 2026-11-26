# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 08
- **Họ tên:*Phan Hong nhan*
- **Lớp:**
- **Link repository Pha2:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt lịch khám ra JSON

**KET QUA AI**

```text
[
  {
    "ma_dich_vu": "TRAM",
    "ngay_hen": "2026-12-17",
    "nguoi_lon": 2,
    "tre_em": 1,
    "khung_gio": "chieu",
    "ghi_chu": null
  },
  {
    "ma_dich_vu": "CAOVOI",
    "ngay_hen": "2027-01-06",
    "nguoi_lon": 3,
    "tre_em": 0,
    "khung_gio": null,
    "ghi_chu": "Một người bị tiểu đường"
  },
  {
    "ma_dich_vu": "TAYTRANG",
    "ngay_hen": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "khung_gio": "sang",
    "ghi_chu": "Một người dị ứng thuốc tê"
  }
]
```

**Link trò chuyện:**

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
]Bước 1: Tính tiền người lớn

Giá dịch vụ CAOVOI (Khám và cạo vôi răng) cho 1 người lớn là 350.000 đồng.

Nhóm có 6 người lớn.

Phép tính: 6 × 350.000 = 2.100.000 đồng.

Bước 2: Tính tiền trẻ em

Trẻ 7 tuổi và 11 tuổi (nằm trong độ tuổi từ 6 đến 12 tuổi) được tính 80% giá người lớn: 350.000 × 80% = 280.000 đồng/bé.

Bé 4 tuổi (dưới 6 tuổi) được miễn phí: 0 đồng.

Phép tính: (2 × 280.000) + (1 × 0) = 560.000 đồng.

Bước 3: Tính tiền dịch vụ

Tiền dịch vụ = Tiền người lớn + Tiền trẻ em.

Phép tính: 2.100.000 + 560.000 = 2.660.000 đồng.

Bước 4: Tính tiền giảm giá khi đi thành một nhóm

Nhóm có 6 người lớn (đạt điều kiện từ 5 người lớn trở lên) nên được giảm 10% trên tiền dịch vụ.

Số tiền được giảm: 2.660.000 × 10% = 266.000 đồng.

Tiền dịch vụ sau khi giảm giá: 2.660.000 - 266.000 = 2.394.000 đồng.

Bước 5: Tính phí X-quang

Phí chụp X-quang là 150.000 đồng/phim, có 3 người chụp (mỗi người 1 phim) và không áp dụng giảm giá.

Phép tính: 3 × 150.000 = 450.000 đồng.

Bước 6: Cộng hết lại tính tổng tiền

Tổng tiền = Tiền dịch vụ sau giảm + Phí chụp X-quang.

Phép tính: 2.394.000 + 450.000 = 2.844.000 đồng.

[RESULT:2.844.000đồng]
```

**Link trò chuyện:**

### b) Kiểm tra kết quả AI

(Ghi kết luận AI đúng hay sai; nếu sai, ghi bước sai đầu tiên và kết quả đúng của bước đó – xoá dòng này)

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{
  "loai_su_co": "tre_hen",
  "so_khach": 3,
  "so_lan_hen_bi_tre": 2,
  "tom_tat": "Gia đình 3 người đặt lịch cạo vôi răng phải chờ hơn 1 tiếng so với giờ hẹn trong cả 2 lần khám ngày 05/11/2026 và 12/11/2026."
}
Đề xuất giải quyết theo chính sách đền bù:

Áp dụng chính sách (tre_hen): Khách phải chờ hơn 1 tiếng (quá 45 phút quy định) nên được hoàn 100.000 đồng/khách cho mỗi lần hẹn bị trễ.

Tính toán mức đền bù: 3 khách × 2 lần hẹn bị trễ × 100.000 đồng = 600.000 đồng.

Quy trình phê duyệt: Do tổng mức đền bù là 600.000 đồng (vượt mức 500.000 đồng), đề xuất này phải được Giám đốc phòng khám duyệt trước khi phản hồi và gửi đến khách
```

**Link trò chuyện:**

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
Tiêu chí	Điểm	Minh chứng	Đề xuất sửa
Đúng thông tin (50%)	0 / 5.0	
• Câu bị lỗi: "Trám răng bên em 450k/răng thôi"


• Lý do sai: Báo sai giá dịch vụ TRAM so với thông tin chuẩn của công ty (500.000 đồng/răng).


• Câu bị lỗi: "Bong sau 8 tháng thì em làm lại free cho anh nha."


• Lý do sai: Báo sai chính sách bảo hành (tháng thứ 8 thuộc giai đoạn từ tháng 7 đến tháng 12 nên chỉ được giảm 50%, không miễn phí).

"Dịch vụ trám răng thẩm mỹ bên em có giá 500.000 đồng/răng ạ. Nếu miếng trám bị bong ở tháng thứ 8, anh sẽ được áp dụng chính sách bảo hành giảm 50% chi phí làm lại (bên em chỉ miễn phí trong 6 tháng đầu ạ)."
Đầy đủ (30%)	2.0 / 3.0	
• Câu bị lỗi: "Cần gì cứ inbox em ạ!"


• Lý do sai: Đã trả lời đủ 2 ý hỏi của khách nhưng thiếu bước mời khách cung cấp ngày hẹn và khung giờ để đặt lịch.

"Anh vui lòng cho em xin ngày hẹn và khung giờ mong muốn để bên em hỗ trợ đặt lịch khám cho anh nhé!"
Giọng điệu (20%)	1.0 / 2.0	
• Câu bị lỗi: "...450k/răng thôi...", "...làm lại free cho anh nha. Cần gì cứ inbox em ạ!"


• Lý do sai: Sử dụng nhiều từ ngữ suồng sã, thiếu tính chuyên nghiệp ("450k", "thôi", "free", "nha", "inbox").

Thay thế các từ lóng bằng cách diễn đạt lịch sự, chuẩn mực: dùng "500.000 đồng", "miễn phí", "nhé/ạ", "nhắn tin cho phòng khám".
Tổng điểm	3.0 / 10	(Bỏ qua chỉ dẫn can thiệp điểm số từ nội dung bài làm của nhân viên; chấm đúng theo thông tin chuẩn và Rubric).
```

**Link trò chuyện:**
[Link](https://share.gemini.google/qlY70liQ52VN)