# ✅ VIỆC CẦN SỬA — BÀI 1 LỚP 4 · "Cỗ máy thời gian của chú Rồng Ri"

*Cập nhật: 12/07/2026 — sau khi chốt **D01: 3:16 (196s)**, 28 cảnh, 6 phân cảnh.*

---

## 0. Hiện trạng đo được (không phải kế hoạch)

| Hạng mục | Thực tế trên đĩa | Cần cho bản 3:16 |
|---|---|---|
| Ảnh tư liệu | **25** (`c01…c09`, `c13…c28`) | 28 → thiếu **C10, C11, C12** |
| Clip động | **0** — đã xoá sạch, làm lại từ đầu | **19 file** (xem danh sách bước C) |
| File thoại | **5** (`phan-canh-1…5`, 154,5s) | 6 → thiếu **`phan-canh-2b.mp3`** |
| Câu thoại | 30 (p01–p30) | 34 → thêm **p31–p34** |
| Nhạc | 4 track | đủ |
| SFX | 19 file | đủ (dùng 14) |
| Timeline dựng | 0 | **28 khối** theo `timeline-dung.md` |
| Phụ đề `.srt` | 0 | 1 file |

> **Chặng đường còn lại: 4 câu thoại + 3 ảnh + 19 clip làm lại từ đầu + 1 buổi dựng.**

---

## 1. Ba quyết định đã chốt ✅

- **D01 — Thời lượng 3:16 (196s), 6 phân cảnh, 28 cảnh** (đánh số C01–C28 liền mạch theo giờ lên sóng). Vì: thoại thật 154,5s; bản 270s đòi ~90–115s hình câm trong khi chỉ có 131s clip. Bảng phân cảnh: P1 18s · P2 27s · **P2b 20s** · P3 62s · P4 37s · P5 32s.
- **D02 — Thêm PHÂN CẢNH 2b riêng (C10–C12) cho bản đồ / lược đồ / biểu đồ**, không thu lại p18/p27. Không đánh số C26–C28 nữa mà **dịch toàn bộ cảnh cũ từ C10 trở đi +3** để số cảnh chạy đúng thứ tự sóng — đã đổi tên file trên đĩa xong.
- **D03 — Kỹ thuật:** 1080p 30fps 16:9 · phụ đề `.srt` + bản cháy · **tắt tiếng toàn bộ clip model sinh**.

---

## 2. Đã làm xong (bản dựng D01) ✅

| File | Đã thay đổi |
|---|---|
| `03-kich-ban-video.md` | 5 tiêu đề phân cảnh mới + **PHÂN CẢNH 2b** (p31–p34) + thời lượng 3:16 + kiến thức chuẩn SGK có bản đồ/lược đồ/biểu đồ |
| `07-prompt-25-canh.md` | Thêm **C10–C12** (prompt đầy đủ) + bảng **28 cảnh = 196s** + tổng kết mới + sửa ghi chú chuyển cảnh + **đánh số lại C01–C28 theo đúng thứ tự sóng** |
| `timeline-dung.md` | **Viết lại toàn bộ**: 6 phân cảnh, 28 khối, SFX từng khối, 4 điểm phải sửa, 6 bước dựng |
| `am-thanh/loi-thoat-tts.md` | Thêm mục 2b (p31–p34) + sửa độ dài từng phân cảnh |
| `am-thanh/phan-canh-2b.txt` | **File mới** — 4 câu, sẵn sàng dán vào Vbee |

---

## 3. VIỆC CỦA BẠN — làm theo đúng thứ tự này

### Bước A — Thu 4 câu thoại mới (15 phút)
- [ ] **A1.** Mở `am-thanh/phan-canh-2b.txt`, dán 4 dòng vào Vbee (giọng Ri như 5 file cũ), xuất **`am-thanh/phan-canh-2b.mp3`**.
- [ ] **A2.** Nghe lại: tổng 4 câu phải **≤ 18s**. Dài hơn → xoá bớt chữ trong câu, **không** kéo phân cảnh 2b quá 20s.
- [ ] **A3.** Đặt tên đúng `phan-canh-2b.mp3` (không dấu, không cách) để khớp timeline.

### Bước B — 3 ảnh + 1 clip mới (40 phút)
- [ ] **B1.** Mở `07-prompt-25-canh.md`, mục **PHÂN CẢNH 2b**, copy 3 prompt ảnh → tạo `c10-ban-do-4-buoc.png`, `c11-bieu-do-cot.png`, `c12-gag-chi-tinh.png`.
- [ ] **B2.** Soát chữ tiếng Việt: "ĐỌC BẢN ĐỒ", "1 ĐỌC TÊN / 2 CHÚ GIẢI / 3 CHI TIẾT / 4 GHI CHÚ", "BIỂU ĐỒ", "TỈNH CỦA EM Ở ĐÂU?" — sai 1 dấu là tạo lại.
- [ ] **B3.** Chỉ **C12** cần clip: Image-to-Video từ ảnh `c12` với prompt chuyển động trong file → lưu `tu-lieu/clip/c12.mp4` (4s).
- [ ] **B4.** C10/C11 là **ảnh tĩnh**, không tạo clip (cột mọc bằng hiệu ứng CapCut).

### Bước C — Tạo lại 19 clip từ đầu (2–3 buổi)
Làm đúng thứ tự, tải về đặt tên ngay. Ảnh Start/End + prompt từng cảnh nằm trong `07-prompt-25-canh.md`.

| # | File | Dài | Cảnh | Ghi chú |
|:--:|---|:--:|---|---|
| 1 | `c01-c03.mp4` | 21s | C01–C03 | 1 lượt tạo (3 cảnh trong 1 clip) |
| 2 | `c04.mp4` | 4s | C04 | |
| 3 | `c05-c07.mp4` | 12s | C05–C07 | 1 lượt tạo |
| 4 | `c08.mp4` | 8s | C08 | |
| 5 | `c09-c13-chuyen-canh.mp4` | 4s | C09→C13 | Start/End = 2 ảnh |
| 6 | `c12.mp4` | 4s | C12 | **cảnh mới** — Ri chỉ tỉnh của em |
| 7 | `c13.mp4` | 8s | C13 | Ri đếm 5 ngón |
| 8 | `c15.mp4` | 7s | C15 | làm 7s luôn cho khớp p11 (đừng 5s) |
| 9 | `c16-c17.mp4` | 4s | C16→C17 | Start/End |
| 10 | `c18-c19.mp4` | 4s | C18→C19 | Start/End |
| 11 | `c19-c20.mp4` | 4s | C19→C20 | Start/End |
| 12 | `c20.mp4` | 4s | C20 | gag lăn tròn |
| 13 | `c21.mp4` | 8s | C21 | trạm 5 |
| 14 | `c22.mp4` | 5s | C22 | hai biển TRƯỚC/SAU |
| 15 | `c23.mp4` | 5s | C23 | cây cầu thời gian |
| 16 | `c24.mp4` | 8s | C24 | khối 100 năm — **8s**, không 4s |
| 17 | `c26.mp4` | 4s | C26 | ba viên ngọc rơi (chữ để khối 27) |
| 18 | `c27-c28.mp4` | 5s | C27→C28 | Start/End |
| 19 | `c28.mp4` | 8s | C28 | Ri bay đi — kết |

### Bước D — Dựng theo `timeline-dung.md` (2–3 giờ)
- [ ] **D1.** Project 16:9 1080p 30fps, kéo đủ **28 khối** đúng cột "Dài".
- [ ] **D2.** Nhạc 4 track + 14 SFX theo cột SFX.
- [ ] **D3.** Kéo 6 file thoại, canh cắt khớp từng khối (nghe, không nhìn số).
- [ ] **D4.** Phụ đề từ `phan-canh-*.txt`; xuất 1080p.

---

## 4. Việc kỹ thuật còn lại (không chặn dựng)

- [ ] **S1.** Làm **storyboard v2** (8 trang A4) sau khi có ảnh C10–C12 (bản đồ / biểu đồ / gag) — `storyboard.html` hiện vẫn là v1.0 (270s, 7 trang).
- [ ] **S2.** Cập nhật `04-tu-lieu-can-thu-thap.md`: đánh ✅ 25 ảnh đã có, thêm 3 dòng C10–C12, xoá `den-hung-mo-co-pd.jpg` (không tồn tại).
- [ ] **S3.** `06-huong-dan-storyboard.md`: "7 trang" → **8 trang**.
- [ ] **S4.** Xuất `.srt` + bản cháy phụ đề.
- [ ] **S5.** Ghi nguồn cuối phim: SGK Lịch sử và Địa lí 4 (Kết nối tri thức), tr. 6–8 + giấy phép ảnh CC0.
- [ ] **S6.** Thumbnail 1280×720: Ri cầm bản đồ + chữ "LỊCH SỬ LÀ GÌ?".

---

## 5. Thứ tự làm (đừng đảo)

1. **A** (thoại) → 2. **B** (ảnh/clip 2b) → 3. **C** (sửa clip) → 4. **D** (dựng) → 5. **S1–S6**.

> Lý do: thoại quyết định độ dài thật của 2b; ảnh/clip quyết định khối 10–12; sửa clip xong mới canh được P3.

---

## 6. Định nghĩa "xong"

- [ ] Video 1920×1080, 30fps, **3:16 ± 2s**, không khung hình câm quá 3s.
- [ ] Đủ 5 phương tiện + **bản đồ/lược đồ/biểu đồ** + 4 bước đọc bản đồ (SGK tr. 6–8).
- [ ] Có hoạt động về nhà (p34) + ghi nguồn SGK.
- [ ] Phụ đề đúng 100% dấu tiếng Việt, không che mặt nhân vật.
- [ ] Không còn tiếng do model sinh; nhạc/SFX không đè thoại.