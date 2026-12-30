# CLAUDE.md — Website vnsec.com.vn

Website của **Công ty Cổ phần VIETSAFE E&C** (tư vấn / thiết kế PCCC).
HTML tĩnh, không framework, không bước build. Trả lời người dùng bằng **tiếng Việt**.

## Triển khai (quan trọng)
- Nhánh `main` = bản đang chạy. Push lên `main` → **Vercel tự deploy** lên vnsec.com.vn (1–2 phút).
- Chỉ deploy bằng `git push origin main`. **KHÔNG dùng Vercel CLI** (từng làm mất bài do ghi đè).
- Mặc định: sửa xong thì **mở pull request** để người dùng duyệt; chỉ push thẳng `main` khi người dùng nói rõ.
- Commit message ngắn gọn, mô tả thay đổi.

## Cấu trúc
- Trang tiếng Việt ở gốc; tiếng Anh ở `/en/` với cùng tên file (vd `kien-thuc/x.html` ↔ `en/kien-thuc/x.html`).
- `kien-thuc/` — bài kiến thức / công cụ tính; `hoat-dong/` — tin hoạt động; `images/` — ảnh.
- `sitemap.xml`, `llms.txt`, `robots.txt`, `vercel.json` ở gốc.

## Quy tắc bắt buộc
1. **Song ngữ:** sửa bản VI thì sửa tương ứng bản EN (và ngược lại). Không để sót tiếng Việt trong bản EN.
2. **Bài mới** (cả VI + EN):
   - SEO head đủ: title, description, canonical, hreflang (vi / en / x-default), Open Graph, Twitter Card, JSON-LD (Article + BreadcrumbList), GA4 `G-6KWXGHR56C`.
   - Header điều hướng `.site-header`, breadcrumb, nút chuyển ngữ VI/EN — copy từ một bài có sẵn trong `kien-thuc/`.
   - Thêm card vào `kien-thuc/index.html` và `en/kien-thuc/index.html`.
   - Bài về thiết kế theo hiệu năng (PBD): thêm thẻ vào `pbd.html` và `en/pbd.html` (mục `#bai-viet`), không thêm vào trang Kiến thức; breadcrumb trỏ về trang PBD.
   - Thêm 2 URL (VI + EN) vào `sitemap.xml`; thêm bài vào `llms.txt`.
3. **Nội dung kỹ thuật:** trích đúng điều/khoản của tiêu chuẩn, không bịa số liệu. Không chắc thì hỏi lại người dùng.
   - **Bảng tính chỉ để xem:** 4 trang `tinh-toan-hut-khoi-tcvn-5687-2024`, `tinh-luong-khi-hfc-227ea`, `tinh-be-nuoc-chua-chay`, `hieu-cach-tinh-hut-khoi` (VI + EN) chỉ hiện ví dụ tĩnh, đã gỡ mã tính. Khung ASET/RSET trong bài `luan-chung-ky-thuat-thiet-ke-theo-tinh-nang-pbd` cũng vậy. Không mở lại khi người dùng chưa yêu cầu. Bản tính được nằm ở commit `5a64edf`.
   - Trang `tinh-toan-hut-khoi-tcvn-5687-2024.html`: **chỉ theo TCVN 5687:2024, không đưa NFPA**. Công thức theo đúng bản in chính thức (H.3, H.4, H.5, G.10–G.12); số cửa hút làm tròn chẵn, bố trí đối xứng.
   - **Sơ đồ có cơ quan nhà nước:** không vẽ bước xem sơ bộ / trao đổi sớm / xem đề cương. Cơ quan chỉ thẩm định khi chủ đầu tư nộp hồ sơ: cơ quan chuyên môn về xây dựng (5 nội dung, cùng báo cáo nghiên cứu khả thi), cơ quan Công an (hệ thống PCCC và điện phục vụ PCCC, sau khi dự án được phê duyệt).
   - **Cấp công trình kho xăng dầu, LPG, LNG:** chỉ xét tổng dung tích (Phụ lục I; điểm a khoản 3 Điều 2 Thông tư 34/2026/TT-BXD), không xét chiều cao bể.
4. Không xoá bài / trang có sẵn khi chưa được người dùng đồng ý.
5. **Miễn trừ trách nhiệm:** mọi trang mới phải có dòng `<aside class="mtn">` ngay trước `</body>`; mọi công cụ tính / tra cứu mới phải có khung "Lưu ý khi dùng kết quả" cạnh kết quả (copy từ một trang có sẵn, đúng ngôn ngữ). Toàn văn: `mien-tru-trach-nhiem.html` và `en/mien-tru-trach-nhiem.html`; đổi nội dung thì ghi ngày áp dụng mới.
6. Ảnh mới: ưu tiên `.webp`, có `alt`, dung lượng nhỏ.

## Thông tin công ty (dùng thống nhất)
- Địa chỉ: Tầng 5, Tòa nhà VIMECO, Lô E9, Đường Phạm Hùng, Phường Yên Hòa, Hà Nội.
- ĐT: +84-24-3783 4392. Chỉ một trụ sở (không còn chi nhánh HCM).

## Kiểm tra trước khi giao
- Mở file HTML đã sửa, kiểm tra không vỡ thẻ, link nội bộ đúng, bản VI và EN khớp nhau.
- Với trang có công thức (KaTeX) hoặc hình SVG: kiểm tra không lỗi hiển thị, chữ không đè / không bị cắt.
- Báo lại cho người dùng: file nào đã sửa, link PR hoặc commit, và URL để xem trên vnsec.com.vn.
