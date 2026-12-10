# Web Đăng bài My Auris — bàn giao cho Claude Code

Đọc file này trước khi sửa bất cứ thứ gì. Cập nhật đến 30/11/2026.

## Đây là gì

Web tĩnh (1 file `index.html` + `config.js`) chạy trên GitHub Pages cho team marketing My Auris tải video/ảnh, để AI viết caption theo tuyến, chọn kênh + giờ và tự lên lịch đăng.

- Web: https://myauriscontent.github.io/dang-bai-my-auris/
- Repo: https://github.com/myauriscontent/dang-bai-my-auris (public, nhánh `main`, Pages build từ gốc `main`)
- Chủ dự án: Evelyn / Mai, marketing My Auris (GitHub `myauriscontent`, n8n `mkt06@myauris.vn`)
- Backend: hệ thống n8n của **anh Duy (itc@myauris.vn)** tại n8n.myauris.vn. **Không sửa workflow đăng bài của anh Duy.** Việc cần làm phía n8n thì ghi vào `API.md` và gửi anh Duy.

## Kiến trúc

```
index.html  ──POST {action, input, token, nguoi}──▶  https://n8n.myauris.vn/webhook/dang-bai-api  (anh Duy)
                                                     ├─ dữ liệu bài: n8n data table (không còn Google Sheet)
                                                     ├─ file: Google Drive "Kho media" / thư mục tuyến
                                                     ├─ caption: Gemini, prompt chung + prompt theo tuyến
                                                     └─ đăng: Upload-Post → FB / TikTok / Instagram
```

- `config.js`: `window.MYA_CONFIG = { API_URL: "https://n8n.myauris.vn/webhook/dang-bai-api" }`
- Đăng nhập: mỗi người một **mã riêng** do anh Duy cấp. Lưu ở `localStorage.mya_token`, tên lưu ở `mya_name`. 401/403 → hiện lại màn đăng nhập. Không có mã trong repo, không commit mã.
- Không có build step, không framework. JS thuần trong 1 thẻ `<script>` cuối `index.html`.

### Action API đang dùng

`tong_quan`, `ds_tuyen`, `tao_tuyen`, `sua_tuyen`, `danh_sach_bai` (loc: can_xu_ly | kho | da_len_lich | dang_viet_lai | da_dang | tat_ca, hoặc `ma` để xem chi tiết), `len_lich`, `sua_bai`, `doi_trang_thai` (skip | draft…), `duyet_dang`, `tao_link_tai_len` (trả Drive resumable upload URL; web PUT file thẳng lên Drive), `nhap_tu_drive`, `xem_prompt`, `sua_prompt`. Chi tiết đầy đủ trong `API.md`.

Trường bài thường gặp: `ma, ten, loai (video|album|anh), tuyen, kenh ("—" = còn trong kho), trang_thai, ngay, gio, tieu_de, caption_ngan, nguoi_quan_ly, kenh_chon, cac_kenh, link_bai, link_media, thumbnail, anh (mảng id ảnh của bài nhiều ảnh), ghi_chu`.

### Tuyến (thư mục Drive trong "Kho media")

| ma | tên | thư mục Drive |
|---|---|---|
| bacsi | Bác Sĩ My Auris | 1QBGx44NIATysnDg6cvws2-zX1qG7xBrY |
| nhakhoa | Nha Khoa My Auris | 1x7qYp1Sgz_Kz2PgiTtBsZ0dKPkCzmBWx |
| vietkieu | My Auris Việt Kiều | 1V5ubGCcMA850tv5buROc_1i--yBAvnsR |

File để thẳng trong thư mục tuyến = mỗi file 1 bài. Thư mục con = 1 bài nhiều ảnh (tên thư mục = tên bài, ảnh xếp theo tên `01_…`, `02_…`). Hệ thống quét mỗi 2 phút.

### Kênh (tên trong hệ thống → tên trang thật hiện tại)

Hệ thống vẫn dùng tên cũ để đăng; web chỉ đổi chữ hiển thị qua `REAL_NAME` trong `index.html`:
- `FB: Bác Sĩ Nha Khoa My Auris` → **Chuyện Của Nha Sĩ MAS Standard** (fb.com/Bacsinhakhoa.MyAuris, id 1806747082715535)
- `TikTok: Bác sĩ Nha Khoa My Auris` → **Chuyện Nha Sĩ - MAS Standard** (@bacsimyauris)
- Còn lại đúng tên: My Auris (468850327220757), Nha Khoa My Auris (215902588916258), Nha khoa My Auris - Chuyên Răng Sứ Thẩm Mỹ, Hồ Sơ Nụ Cười My Auris, Auris - Nơi nụ cười bắt đầu từ bên trong (trang tuyển dụng, tài khoản của Mai không quản lý), Instagram my_auris. Trang thử: iWay Club (bị ẩn trên web).

## Giao diện (đã chốt 30/11)

Phương án **A · Thanh bên tím thương hiệu**, chuẩn nhận diện My Auris:
- Màu: tím `#512786`, tím đậm `#24123F`, xanh lá `#4BC087` (chữ trên nền xanh dùng `#0F3B26`), nền `#F6F3FA`, lilac `#C9A8F0`. Màu tuyến: bacsi `#512786`, nhakhoa `#1F7A52`, vietkieu `#8A4FC4`.
- Font: Montserrat 700/800 (tiêu đề, giống chữ logo), Cormorant Garamond nghiêng (chữ nhấn), Be Vietnam Pro (nội dung).
- Logo `logo-white.png` + linh vật `mascot.png` cắt từ file chính thức "LOGO MY AURIS.pdf" trên Drive (id 1EBFNeTFt_TN3bFX4pWUZiz8f1_RrLrDk). Khẩu hiệu: "Chính xác · Chu đáo · An toàn".
- Bản thiết kế (3 phương án A/B/C + vòng 1): https://claude.ai/artifact/W2QSKY4CoJjBNig95Ngekm (trang "Vòng 2"). Bản HTML các artboard có trong thư mục `design/` của gói bàn giao.

Các tab (thứ tự): Kho bài · Đã lên lịch (data-tab="lich") · Đã đăng (lịch sử 50 bài gần nhất qua `danh_sach_bai loc=da_dang`, mới nhất trên cùng) · Cần xử lý · Prompt Caption. Số ở thanh bên là tổng, không theo bộ lọc. Số đếm cạnh chip tuyến chỉ hiện ở Kho bài. Kho có 3 kiểu xem (Lưới / Danh sách / Lịch tuần), lọc tuyến, lọc định dạng (Tất cả / Video / Ảnh), lọc người đăng (`nguoi_tai_len` → `nguoi_len_lich` → `nguoi_quan_ly`, localStorage `mya_owner`), lọc kênh (nhóm FACEBOOK / TIKTOK / INSTAGRAM).

## Hành vi quan trọng (đừng làm hỏng)

- **Kho mới nhất lên đầu**: `newestFirst()`. API chưa trả thời gian tạo và trả bài cũ trước, nên web đảo ngược. Nếu API thêm `tao_luc` (hoặc `created_at`…) thì tự sắp theo trường đó.
- **Cần xử lý**: gồm mọi bài có kênh, cộng bài trong kho có trạng thái lỗi / chờ duyệt / AI viết lại (`isIssue`). Số trên tab = số ở thẻ thống kê = số bài hiện trong tab. Tab này không lọc theo tuyến. Mỗi bài ghi "Vấn đề" + "Cần làm" (`issueInfo`).
- **Tải lên**: 2 chế độ "Mỗi file là 1 bài" / "Nhiều ảnh = 1 bài". Chế độ nhiều ảnh đặt tên `01_`, `02_`… và gửi `album` để n8n tạo thư mục con. Nếu chọn ≥2 ảnh ở chế độ lẻ, web hiện nút "Gộp thành 1 bài nhiều ảnh".
- **Lịch đăng ngay trong cửa sổ tải lên** (`schPanel`, `schPayload`): gửi `{hen_gio, lich, ngay, gio, lich_mau}`, n8n trả `hen_gio` nếu đã hẹn.
- Bài nhiều ảnh đăng thành **1 bài nhiều ảnh** trên Facebook, không tạo Album (đã kiểm tra trên trang thật 28/11).
- **Chống đăng trùng** (`baseKey`, `dupOf`): 2 file cùng gốc tên (bỏ `_FINAL`, `_KhongOutro`, `_9x16`, tiền tố `TIKTOK-`/`FB-`…) lên cùng kênh cùng ngày → cảnh báo, chặn cho tới khi bấm "Vẫn đăng cả 2 bản". Cửa sổ Tải bài lên **không chọn sẵn kênh** (trước đây chọn sẵn kênh mặc định của tuyến, gây đăng nhầm bản KhongOutro lên FB My Auris).
- TikTok đang kết nối (từ 09/12): @bacsimyauris (hệ thống: `TikTok: Bác sĩ Nha Khoa My Auris`, hiển thị "Chuyện Nha Sĩ - MAS Standard"), @myauris (`TikTok: Nha Khoa My Auris`), @inside.my.auris (`TikTok: Inside My Auris`). YouTube: `YouTube: Nha Khoa My Auris` (chỉ video; bài ảnh bị khóa chọn YouTube). Danh sách kênh web lấy tự động từ `tong_quan.kenh` (chỉ kênh `da_ket_noi: true`), thêm kênh mới không cần sửa code.
- localStorage: `mya_token, mya_name, mya_view, mya_fmt, mya_sch_mode, mya_ch:<slug>, mya_album:<slug>`.
- Ảnh xem trước: `thumbnail` từ API, hoặc `https://drive.google.com/thumbnail?id=ID&sz=w640`.

## Cách deploy

Có quyền push thì: `git push origin main`. GitHub Pages cập nhật sau khoảng 1 phút. Mở `?v=<số mới>` để bỏ cache.
(Trong chat cũ không có quyền push nên phải tải file lên qua trang github.com/…/upload/main.)

## Cách thử an toàn

- Sau mỗi lần sửa: tách JS ra và chạy `node --check` để kiểm tra cú pháp.
- Thử giao diện bằng Playwright/Chrome headless: mở `file://…/index.html`, chặn request `n8n.myauris.vn` và trả dữ liệu giả. Mẫu ở `tools/shot.py`.
- **Hệ thống đang ở chế độ LIVE (đăng lên trang thật).** Không bấm Tải lên / Lên lịch / Duyệt đăng thật khi thử. Không gọi `len_lich`, `duyet_dang`, `doi_trang_thai` trừ khi người dùng yêu cầu rõ.

## Việc còn dở / chờ anh Duy

1. **Mục 4**: 8 video "Reup Tiktok 21.11-1 → 8" chưa có tuyến và người quản lý → nhờ anh Duy gán tuyến, hoặc bỏ khỏi kho.
2. **Mục 10 (tự hẹn giờ khi tải lên)**: chưa kiểm tra bằng lần tải thật. Tải 1 bài có chọn giờ, sau khoảng 5 phút bài phải nằm ở "Sắp đăng".
3. Nên nhờ anh Duy thêm trường `tao_luc` (thời gian tạo) vào `danh_sach_bai` để sắp xếp chắc chắn.
4. Nên nhờ anh Duy đổi tên kênh trong n8n / Upload-Post cho khớp tên trang mới (Chuyện Của Nha Sĩ MAS Standard / Chuyện Nha Sĩ - MAS Standard). Khi đổi xong thì xóa mục tương ứng trong `REAL_NAME`.
5. Video "Làm đúng ngay từ đầu để không bị tiêu xương hàm…" đang nằm ở cả thư mục Nha Khoa lẫn Việt Kiều. Trong kho chỉ có bản Việt Kiều → cần quyết định đăng ở tuyến nào.
6. Danh sách 10 việc gửi anh Duy (đã xong 1, 2, 3, 5, 6, 7, 8, 9): https://claude.ai/artifact/DCEYqdTMTcBXxTLmusZr9A

## Quy ước làm việc với người dùng

- Trả lời bằng tiếng Việt, ngắn, dễ hiểu, không thuật ngữ kỹ thuật.
- Hạn chế làm phiền anh Duy: gom việc phía n8n thành một danh sách.
- Hỏi trước khi chuyển / xóa file Drive của người khác.
- Caption: không hứa kết quả, không dùng từ cấm (tuyệt đối, 100%, vĩnh viễn, không đau, cam kết…), không nêu tên / thông tin khách.
