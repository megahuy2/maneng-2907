# ManEng

App học mỗi ngày 1 câu tiếng Anh + 1 câu tiếng Trung. Toàn bộ là file tĩnh, không cần backend.

## Deploy lên Vercel (miễn phí)

Cách 1, qua GitHub (khuyên dùng, sau này sửa câu chỉ cần push):
1. Tạo repo mới trên GitHub, upload toàn bộ file trong thư mục này.
2. Vào vercel.com, chọn Add New, Project, Import repo vừa tạo.
3. Framework Preset để "Other", không cần build command. Bấm Deploy.

Cách 2, dùng dòng lệnh: mở terminal trong thư mục này, chạy `npx vercel --prod`.

## Thêm câu mới

Mở `sentences.json`, mỗi dòng là một câu. Copy một dòng có sẵn, sửa nội dung và đặt `id` mới (vd `en-129`, `zh-114`).
Với câu tiếng Trung: số âm tiết trong `py` phải bằng số chữ Hán trong `t`.

## Lưu ý

- Tiến độ lưu trong trình duyệt (localStorage). Đổi máy hoặc xoá dữ liệu trình duyệt là mất, nên vào Cài đặt, bấm "Tải file sao lưu" định kỳ.
- Cài lên điện thoại: mở trang bằng Safari (iPhone) hoặc Chrome (Android), chọn "Thêm vào màn hình chính".
- Tab "Câu của tôi" chỉ hiện khi mở app trong Claude.
