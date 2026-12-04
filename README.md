# Bảng giá online — app "Gói 5G & Lắp Mạng Viettel"

App đọc tệp **gia.json** trong kho này mỗi lần khách mở app (có mạng). Sửa giá ở đây là máy khách tự nhận, **không cần phát hành bản app mới**.

## Sửa giá / thêm gói (trên web GitHub)
1. Mở tệp `gia.json` → bấm biểu tượng bút chì ✏️ (Edit).
2. Mỗi gói nằm trên **một dòng**. Sửa con số giá (đơn vị đồng, không dấu chấm), ví dụ `"gia":150000`.
   - Thêm gói: chép một dòng gói có sẵn, dán xuống dưới, sửa mã/giá/mô tả. Giữa các dòng phải có dấu phẩy `,`; dòng cuối của nhóm **không** có dấu phẩy.
3. Bấm **Commit changes**. Sau khoảng 5–10 phút, khách mở lại app sẽ thấy giá mới.

## Các nhóm trong tệp
- `GOI_DI_DONG`: gói di động (ma, gia, ngay = số ngày, mota, nhom, hot = bán chạy).
- `GOI_INTERNET`: gói Internet cáp quang. `gia.T` = 32 tỉnh + ngoại thành HN/HCM, `gia.H` = nội thành HN/HCM; `tv` = giá combo kèm truyền hình [App Giải trí, Box Giải trí, App Đẳng cấp, Box Đẳng cấp].
- `CHINH_SACH_FTTH`: phí phụ (TV thứ 2, Box thêm, camera thêm…).
- `GOI_CAMERA`, `CLOUD_CAMERA`, `CLOUD_CAMERA_THEO_THANG`: camera.
- `moTa`: dòng "Bảng giá … cập nhật ngày …" hiện trong app — nên sửa ngày khi đổi giá.

## Lưu ý
- Tệp sai cú pháp (thiếu dấu phẩy, ngoặc) → app bỏ qua và dùng giá cũ, không bị lỗi. Kiểm tra lại bằng tab **Preview** hoặc nhờ Claude kiểm tra.
- Không sửa `pb` và `appToiThieu` (Claude đổi khi phát hành bản app mới).
- Kho này công khai: chỉ để bảng giá, không để mật khẩu, khóa ký hay thông tin khách.
