# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** chatgpt
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

### **4.8. Phản biện CSS do AI viết**

| Lỗi | Dòng mã gây lỗi  | Hậu quả (ở bề rộng nào thấy gì)| Cách sửa |
| --- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| 1   | `height: 300px;`                                                   | Ở mọi bề rộng, ảnh có thể bị méo hoặc biến dạng do chiều cao cố định, không giữ đúng tỷ lệ gốc.                    | Thay bằng `max-width: 100%; height: auto;`          |
| 2   | `@media (min-width: 768)`                                          | Ở bề rộng từ 768px trở lên, Media Query không hợp lệ nên các quy tắc bên trong không được áp dụng.                 | Thêm đơn vị `px`: `@media (min-width: 768px)`       |
| 3   | Đặt `@media (min-width: 1024px)` trước `@media (min-width: 768px)` | Ở bề rộng từ 1024px trở lên, `flex-basis: 48%` ghi đè `23%`, khiến chỉ bố trí khoảng 2 thẻ mỗi hàng thay vì 4 thẻ. | Đưa Media Query 768px lên trước Media Query 1024px. |

**Lưu ý:** Giữ nguyên file `ai_goi_y.css`, chỉ ghi bảng phản biện này vào `bai_lam_pha2.md`.

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 358,8 px | Không |
| 768px | 2 | 339,15 px | Không |
| 1280px | 4 | 270,85 px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
