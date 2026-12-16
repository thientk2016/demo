# Phần mềm chấm công — bản mẫu "Công ty DEMO"

Bản sao **y nguyên cách chạy của app chấm công KVMB**, đã ẩn danh để trình diễn / đào tạo:
10 nhân sự tên giả (Trần Văn A … Bùi Thị M), 8 địa điểm làm việc đặt tại trụ sở UBND các phường lớn ở Hà Nội,
mọi quy tắc tính công giữ nguyên như KVMB.

App chấm công trên điện thoại. Mỗi lần bấm chấm sẽ **chụp ảnh khuôn mặt, lấy định vị và lấy giờ máy chủ**,
rồi ghi thẳng vào Google Sheets **`Cham_cong_DEMO_App_2026`**
(My Drive ▸ *1 Trợ lý AI cho Sếp* ▸ *Chấm công demo*).

## Thư mục này có gì

| Tệp | Đưa lên đâu |
|---|---|
| `index.html` | **GitHub** — repo `demo`, thư mục `cham_cong_demo_github/` (GitHub Pages phục vụ app) |
| `README.md` | GitHub (cùng thư mục) — tài liệu này |
| `apps-script/Code.gs` | **Apps Script** của file `Cham_cong_DEMO_App_2026` (bản lưu trên GitHub để tham khảo) |
| `apps-script/appsscript.json` | Apps Script (tệp kê khai — múi giờ Việt Nam) |

Link Drive:
- Thư mục dữ liệu: https://drive.google.com/drive/folders/1aSV0WLVLP8Bn5_ZzSJI6yKHpu5BsTeIN
- File Sheet: https://docs.google.com/spreadsheets/d/16rsD5xShi7UZlMfEINXAkvxXHuGnKgvTKQ-cyW8JMxA/edit

## Dữ liệu chạy thế nào

```
Điện thoại (index.html trên GitHub Pages)
   │  CHẤM VÀO / CHẤM RA  →  ảnh khuôn mặt + GPS
   │  Xin nghỉ / Sửa công →  đơn mẫu 5 dòng
   ▼
Apps Script (apps-script/Code.gs) — lấy GIỜ MÁY CHỦ, so vị trí với "Danh mục dự án", lưu ảnh vào Drive
   ▼
Google Sheets "Cham_cong_DEMO_App_2026"   (My Drive ▸ 1 Trợ lý AI cho Sếp ▸ Chấm công demo)
   ├─ Cấu hình              giờ chuẩn 08:30–17:30, T7 đến 12:00, bật/tắt bắt buộc ảnh, B11 = ID thư mục ảnh
   ├─ Danh mục NS           10 người; cột I, J = giờ riêng (Đặng Thị L ca 08:20–17:20)
   ├─ Danh mục dự án        8 địa điểm + bán kính 300–500 m
   ├─ Nhật ký chấm công     app ghi: Ngày, Họ tên, Phòng, Giờ vào, Giờ ra, Địa điểm, link ảnh
   │                        tự tính: Giờ công, Trạng thái, Công ngày (có chấm = 1; T7 = 0,5)
   ├─ Bảng chấm công tháng  lưới công theo ngày + tổng công, đi muộn/về sớm/thiếu chấm, phép năm
   ├─ Theo dõi phép         phép tích luỹ, đã dùng, còn lại
   ├─ Đơn từ app            HCNS chọn "Đã duyệt" → đơn TỰ ghi vào Nhật ký; hoặc admin duyệt trên app
   └─ App - PIN (ẩn)        PIN cá nhân, chống chấm hộ
```

## Danh sách mẫu

**Nhân sự (10):**

| # | Họ tên | Vị trí | Phòng | Đặc điểm để demo |
|---|---|---|---|---|
| 1 | Trần Văn A | PGĐ Điều hành | BGĐ | người duyệt đơn |
| 2 | Nguyễn Thị B | Giám đốc – NĐDPL | BGĐ | MIỄN chấm công |
| 3 | Lê Minh C | PGĐ Vận hành và Cải tiến | BGĐ | đơn Công tác 09/12 |
| 4 | Văn Đức D | Chủ tịch kiêm TP Nguồn | Nguồn | quy chế riêng, không bắt buộc chấm |
| 5 | Ngô Văn E | TP KD & VHDA | KD-VHDA | đi muộn không phép 3 lần + 1 lần có phép |
| 6 | Võ Quang G | TP Xây dựng | Xây dựng | quên chấm tan ca 08/12, đơn đang **Chờ duyệt** |
| 7 | Phạm Thị H | CV Pháp chế | Pháp chế | thử việc; xin về sớm 10/12; nghỉ không lương sáng T7 12/12 |
| 8 | Hoàng Văn K | NV Xây dựng | Xây dựng | về sớm không phép; 1 lần chấm ngoài phạm vi |
| 9 | Đặng Thị L | NV HCNS | HCNS | ca riêng 08:20–17:20; 1 ảnh chụp lệch 7 phút |
| 10 | Bùi Thị M | Kế toán trưởng | Kế toán | phép năm 04/12 |

**Địa điểm (8)** — toạ độ ước lượng, admin cập nhật bằng GPS tại chỗ trên app:
Trụ sở / VP DEMO (UBND phường Cầu Giấy), DA Ngọc Hà, DA Hoàn Kiếm, DA Hai Bà Trưng, DA Tây Hồ,
DA Hoàng Mai, DA Long Biên, DA Đống Đa (đều đặt tại trụ sở UBND phường cùng tên).

**Nhật ký mẫu:** 105 dòng, 01/12 – 14/12/2026 (ngày 14/12 mới có giờ vào). Không có ảnh thật: cột O, P để trống.
Muốn chạy "sạch" thì xoá các dòng từ 3 trở xuống ở cột A–F, I–J, L–P của *Nhật ký chấm công*
(**không xoá G, H, K** — đó là công thức) và xoá dòng 2 trở xuống ở *Đơn từ app*.

## Quy tắc ghi (giữ nguyên như KVMB)
- Mỗi người **1 dòng/ngày**. Chấm VÀO lần 2 → giữ giờ vào đầu tiên. Chấm RA nhiều lần → lấy lần **muộn nhất**.
- **Đi muộn / về sớm KHÔNG trừ công**, có hay không xin phép. Có chấm trong ngày = 1 công (Thứ Bảy 0,5).
  Chỉ trừ công khi xin **nghỉ không lương**. Đi muộn / về sớm chỉ ghi chuyên cần.
- Thiếu giờ vào hoặc giờ ra nhưng có đi làm → vẫn đủ công, đếm ở cột *Thiếu chấm*.
- Ngoài bán kính dự án → cột Địa điểm ghi `⚠ Ngoài phạm vi dự án — gần nhất: … Xm`.
- Đơn được duyệt tự xử lý: *Quên chấm vào/tan ca* → điền giờ đề nghị; *Phép năm* → ghi ngày phép (0,5 hoặc 1);
  *Nghỉ không lương / ốm* → công 0 (nửa ngày thường = 0,5; nửa ngày T7 = 0); *Công tác* → điền giờ hoặc đủ công;
  *OT* → chỉ ghi chú; *Xin đi muộn / Xin về sớm* → "có phép", không tính vi phạm.

## Cài đặt (khoảng 10 phút, chủ tài khoản Google tự bấm)

### Bước 1 — Đưa app lên GitHub (repo `demo` dùng chung cho nhiều app demo)
1. Mở github.com/thientk2016/demo ▸ **Add file ▸ Upload files** ▸ kéo **cả thư mục `cham_cong_demo_github`** vào ▸ Commit.
2. **Settings ▸ Pages** ▸ Source: *Deploy from a branch* ▸ Branch `main` / `(root)` ▸ Save (làm 1 lần cho cả repo).
   GitHub Pages của tài khoản miễn phí chỉ chạy với repo **Public**. Đổi tại Settings ▸ General ▸ Danger Zone ▸ Change visibility.
   Code không chứa mã bí mật nên để public được.
3. Sau 1–2 phút app chạy ở `https://thientk2016.github.io/demo/cham_cong_demo_github/`.
   App demo khác về sau cũng làm như vậy: mỗi app một thư mục riêng trong repo `demo`.

> Đổi tên thư mục / repo thì sửa dòng `LINK_APP` gần đầu `Code.gs` cho khớp.
> Bản DEMO lưu cài đặt trên điện thoại bằng khoá riêng (`democc_…`), nên mở cả app KVMB và app DEMO
> trên cùng một máy cũng **không ghi đè link của nhau**.

### Bước 2 — Dán mã Apps Script
1. Mở `Cham_cong_DEMO_App_2026` ▸ **Tiện ích mở rộng ▸ Apps Script**.
   (File được sao chép từ bản KVMB nên có thể đã có sẵn mã cũ: xoá hết.)
2. Dán toàn bộ `apps-script/Code.gs` ▸ **Lưu** (Ctrl+S).
3. ⚙ Cài đặt dự án ▸ tick *Hiển thị tệp kê khai appsscript.json* ▸ dán nội dung `apps-script/appsscript.json` ▸ Lưu.

### Bước 3 — Triển khai (cấp quyền 1 lần)
1. **Triển khai ▸ Tuỳ chọn triển khai mới** ▸ bánh răng ▸ **Ứng dụng web**.
2. *Thực thi với tư cách*: **Tôi**. *Người có quyền truy cập*: **Bất kỳ ai** ▸ **Triển khai**.
3. Google hỏi quyền ▸ chọn tài khoản ▸ *Nâng cao* ▸ *Đi tới … (không an toàn)* ▸ **Cho phép**.

### Bước 4 — Chạy `caiDat`
1. Chọn hàm **`caiDat`** ▸ **Chạy**.
2. Nhật ký thực thi in ra:
   - **Link gửi nhân sự** (cũng ghi vào *Cấu hình*!B13) — mở trên điện thoại ▸ *Thêm vào màn hình chính*.
   - **Mã quản trị** — dùng cho Cài đặt ▸ Quản trị trên app (sửa toạ độ dự án, duyệt đơn).

`caiDat` tạo mã bí mật riêng cho bản DEMO (mã kết nối bắt đầu bằng `demo-`). Nếu file sao chép mang theo
mã của KVMB thì lần chạy đầu sẽ **tự thay bằng mã mới** — bản DEMO không dùng chung mã với KVMB.
Mã nằm trong *Thuộc tính tập lệnh*, không nằm trong code, nên đưa code lên GitHub công khai không lộ mã.

**Sửa code về sau:** dán code mới ▸ **Triển khai ▸ Quản lý triển khai** ▸ bút chì ▸ *Phiên bản: Mới* ▸ Triển khai.

Chưa nhập link thì app chạy **chế độ Thử nghiệm** (dữ liệu mẫu, lưu trên máy, không ghi vào Sheet).

## Camera và khung ảnh (16/12/2026)
- **Camera trong app:** bấm Chấm vào/ra sẽ mở camera ngay trong trang (gọi thẳng phần cứng như Timemark; mặc định cam sau,
  có nút 🔄 Đổi cam, máy tự nhớ lựa chọn), không qua app Máy ảnh của điện thoại → máy có app Máy ảnh bị lỗi vẫn chụp được,
  và không chọn được ảnh cũ trong thư viện. Không mở được thì có nút "Dùng máy ảnh của điện thoại". Lần đầu trình duyệt hỏi quyền camera → Cho phép.
- **Ảnh nét hơn:** camera xin 1920×1080, ảnh gửi đi cạnh dài 1600px, JPEG chất lượng 0,88, có làm nét nhẹ (khoảng 200–500 KB/ảnh).
- **Khung thông tin kiểu Timemark** ở góc dưới-trái ảnh: nhãn DEMO + nhãn **VÀO CA** (nền vàng) / **TAN CA** (nền cam),
  giờ chữ lớn, vạch màu, ngày – thứ, họ tên · phòng, địa điểm (dự án gần nhất hoặc "Ngoài phạm vi"), toạ độ ±sai số, mã ảnh.
  Font Roboto Condensed / Roboto (Google Fonts, đủ dấu tiếng Việt). Giờ trên ảnh là giờ điện thoại; giờ tính công vẫn là giờ máy chủ.

## Bảng công tháng theo mẫu HCNS, mã NV, đơn quên chấm cả 2 (16/12/2026)
- **Bảng chấm công tháng** dựng đúng mẫu file gửi HCNS tính lương (mẫu MISA): STT · Mã nhân viên · Tên · ký hiệu từng ngày ·
  Số công hưởng 100% lương · Số công không hưởng 100% lương · Đi muộn (buổi) · Về sớm (buổi) · Ghi chú tự viết; nhóm theo phòng,
  có dòng Cộng nhóm và Tổng cộng, khối "Người chấm công". Kèm sheet **Chi tiết theo ngày** (giờ vào/ra) và **Quy ước ký hiệu**.
- Ký hiệu: `+` đủ công · `-` nửa công (T7) · `KL` nghỉ không lương · `-;KL ½` làm nửa ngày + nghỉ KL nửa ngày · `P` phép năm ·
  `-;P ½` · `L` nghỉ lễ · `?` chưa có dữ liệu (chưa tính công, cần xác nhận). Thứ Bảy làm bù (sheet **Lịch nghỉ lễ**) = 1 công.
- **Không ghi cứng năm/tháng:** ô C5 (tháng), C6 (năm) để trống = tháng hiện tại, sang tháng mới tự nhảy; gõ số để xem tháng cũ.
  Bảng tự tính lại khi đổi C5/C6 và mỗi giờ (trình kích hoạt do `caiDat` tạo). Menu **Chấm công ▸ Xuất file bảng công tháng gửi HCNS**
  tách ra file riêng trong thư mục *Bảng tính lương* (tải về Excel được). Sheet "Theo dõi phép" tự lấy năm hiện tại.
- **Danh mục NS:** cột A là **Mã NV** dạng `NS0001` (tự cấp khi gõ họ tên ở dòng trống cuối, sửa tay được; sai dạng/trùng bị chặn).
  Trùng họ tên → máy tự thêm mã NV vào sau tên người mới và báo. Cột K = phép đã nghỉ trước khi có app, L = ghi chú phép.
  Người nghỉ việc: đổi Trạng thái, KHÔNG xoá dòng. File để khu vực Việt Nam: ngày gõ ngày/tháng/năm.
- **Đơn "Quên chấm cả vào và ra":** dòng 4 ghi đủ 2 giờ (`Vào 08:30 – Ra 17:30`); duyệt xong tự điền cả giờ vào và giờ ra.
- Sửa `Code.gs` này xong cần: Lưu ▸ chạy `caiDat` 1 lần (cấp quyền mới: trình kích hoạt + menu) ▸ Triển khai ▸ Quản lý triển khai ▸ Phiên bản mới.

## Ảnh chấm công lưu ở đâu
- **My Drive ▸ 1 Trợ lý AI cho Sếp ▸ Chấm công demo ▸ `2026` ▸ `Tháng 12`** (tự tạo khi có ảnh đầu tiên;
  ID thư mục gốc ở *Cấu hình*!B11 — để trống thì lưu cạnh file Sheet).
- Tên ảnh: `2026-12-14_08h25_Trần Văn A_VAO.jpg` (giờ máy chủ). Cột O, P của Nhật ký là link mở ảnh.
- Mô tả mỗi ảnh (Drive ▸ chuột phải ▸ *Thông tin tệp*): họ tên, giờ máy chủ, giờ chụp, GPS, số dòng Nhật ký.
- Ảnh chụp lệch quá 5 phút so với lúc bấm → cột Ghi chú ghi `⚠ Ảnh … chụp lệch X phút`.

## Giới hạn cần biết
- GPS trên trình duyệt có thể bị làm giả; ảnh khuôn mặt giúp phát hiện chấm hộ nhưng không có nhận diện tự động.
- Sửa `Code.gs` xong phải tạo **Phiên bản mới** trong *Quản lý triển khai* mới có hiệu lực.
- Không đổi tên sheet, không chèn cột ở *Nhật ký chấm công*: app ghi theo vị trí cột.
- "Bất kỳ ai" có link đều gọi được máy chủ, nên mới cần mã bí mật và PIN. Không đăng link kèm mã lên chỗ công khai.
