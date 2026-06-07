# 📋 Hướng Dẫn Kết Nối Form → Google Sheets

## Bước 1: Tạo Google Sheet

1. Vào [Google Sheets](https://sheets.google.com) → tạo **Bảng tính mới**
2. Đặt tên: `Booking Sapa 2026`
3. Ở **hàng 1**, gõ các tiêu đề cột:

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Thời gian | Họ tên | SĐT | Email | Combo | Ghi chú |

## Bước 2: Tạo Google Apps Script

1. Trong Google Sheet, vào menu **Tiện ích mở rộng** → **Apps Script**
2. **Xóa hết** code mặc định, dán đoạn code sau:

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    var data = JSON.parse(e.postData.contents);
    
    sheet.appendRow([
      new Date(),          // Thời gian
      data.name || '',     // Họ tên
      data.phone || '',    // SĐT
      data.email || '',    // Email
      data.combo || '',    // Combo
      data.note || ''      // Ghi chú
    ]);
    
    return ContentService
      .createTextOutput(JSON.stringify({ result: 'success' }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (error) {
    return ContentService
      .createTextOutput(JSON.stringify({ result: 'error', error: error.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
```

3. Nhấn **Ctrl+S** để lưu, đặt tên project: `Form Booking Sapa`

## Bước 3: Deploy (Triển khai)

1. Nhấn nút **Triển khai** (Deploy) → **Triển khai mới** (New deployment)
2. Nhấn ⚙ chọn loại: **Ứng dụng web** (Web app)
3. Cấu hình:
   - **Mô tả**: Form Booking Sapa
   - **Thực thi với tư cách**: **Tôi** (Me)
   - **Quyền truy cập**: **Bất kỳ ai** (Anyone)
4. Nhấn **Triển khai** → **Cấp quyền** (Authorize access) → chọn tài khoản Google
5. Nếu có cảnh báo "Ứng dụng chưa xác minh": nhấn **Nâng cao** → **Đi tới Form Booking Sapa (không an toàn)**
6. **Copy URL Web App** được cung cấp (dạng: `https://script.google.com/macros/s/AKfyc.../exec`)

## Bước 4: Dán URL vào Landing Page

1. Mở file `index.html`
2. Tìm dòng:
```javascript
const GOOGLE_SCRIPT_URL = 'PASTE_YOUR_GOOGLE_SCRIPT_URL_HERE';
```
3. Thay `PASTE_YOUR_GOOGLE_SCRIPT_URL_HERE` bằng URL vừa copy:
```javascript
const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/AKfyc.../exec';
```
4. Lưu file → **XONG!** 🎉

## Bước 5: Test thử

1. Mở landing page trên trình duyệt
2. Điền thông tin form → nhấn **Đặt Ngay**
3. Kiểm tra Google Sheet → dữ liệu sẽ xuất hiện ở hàng mới!

---

## ⚠️ Lưu ý quan trọng

- Mỗi lần **sửa code** trong Apps Script, phải **Triển khai lại** (Deploy → New deployment) để có URL mới
- Google Sheets miễn phí, hỗ trợ tới **~10 triệu ô dữ liệu**
- Dữ liệu có thể export CSV/Excel bất cứ lúc nào
