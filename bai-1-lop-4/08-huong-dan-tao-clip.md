# 🎬 HƯỚNG DẪN TẠO CLIP TRÊN RAPHAEL.APP — TẬP 0 (Bài 1, Lớp 4)

> Áp dụng cho **19 cảnh 🎬** trong `07-prompt-25-canh.md`. Ảnh cảnh đã xong trong `tu-lieu/anh/`.
> Mở: **https://raphael.app/?mode=video** → chế độ **Image to Video**.
> **Nguyên tắc vàng:** mỗi clip chỉ mô tả CHUYỂNG ĐỘNG — nội dung cảnh đã nằm trong ảnh rồi. Ảnh là khung đầu (Start), AI tự diễn nốt.

---

## 1. GIAO DIỆN TAB VIDEO CỦA RAPHAEL — NHẬN DIỆN CÁC CHẾ ĐỘ

Vào `raphael.app/?mode=video`, có 3 kiểu nhập ảnh:

| Kiểu trên UI | Ý nghĩa | Khi nào dùng |
|---|---|---|
| **1 ảnh (Image / First frame)** | Ảnh cảnh = khung đầu, AI tự nghĩ chuyển động giữa | **90% cảnh** — Ri diễn thoại, gag, chuyển động khớp lời đọc |
| **Start pic + End pic (First + Last frame)** | 2 ảnh làm khung đầu & cuối, AI nội suy giữa | Chỉ các cặp **chuyển cảnh không thoại** (bảng dưới) |
| **Text-to-Video (không ảnh)** | AI tự vẽ từ đầu | ❌ **KHÔNG dùng** — Ri sẽ khác mặt giữa các cảnh |

**Cặp Start/End để nối cảnh mượt** (ảnh cuối của clip này chính là ảnh đầu của clip kế):

```
C01→C02 · C05→C06 · C06→C07 · C09→C10 · C13→C14 · C15→C16 · C24→C25
```

Cách làm cho 1 cặp: **Start pic = ảnh cảnh hiện tại, End pic = ảnh cảnh kế tiếp**, prompt ngắn kiểu:
`the scene smoothly transitions from the first frame to the last frame, gentle camera move, keep characters unchanged`

## 2. CÀI ĐẶT TRƯỚC KHI BẤM GENERATE (kiểm tra MỖI lần tạo)

| Cài đặt | Giá trị | Ghi chú |
|---|---|---|
| **Aspect ratio / Tỉ lệ** | **16:9** ⚠️ | Quên đổi là clip dọc 9:16, hỏng cả lượt |
| **Resolution** | **720p** | Đủ để dựng 1080p; chọn 1080p nếu gói cho phép |
| **Duration** | **5s hoặc 8s** theo bảng phân cảnh (Raphael tối đa **8s**) | Dựng sẽ cắt theo giọng đọc — 8s là đủ cho mọi cảnh thoại |
| **Model** | Bắt đầu bằng bản **rẻ/nhanh** (Hailuo Turbo, Kling Flash, Seedance Lite) | Cảnh chủ chốt lỗi nhiều mới lên Veo/Kling bản mạnh |

## 3. CÔNG THỨC PROMPT CHUYỂN ĐỘNG

Prompt cho từng cảnh **đã viết sẵn** trong `07-prompt-25-canh.md` (dòng *"Chuyển động:"* dưới mỗi ô) — copy dán là chạy.

Cấu trúc (để tự viết thêm khi cần):
```
[chủ thể làm gì] + [camera: static / slow zoom in / pan left] +
keep the character's face, colors and composition unchanged
```
- **"keep ... unchanged"** là câu sống còn — thiếu nó là AI vẽ lại mặt Ri giữa clip.
- **Chỉ 1–2 chuyển động chính** mỗi clip. Nhiều hành động → rối + méo.
- **Không yêu cầu thêm chữ/số** — chữ đã nướng trong ảnh; thêm là AI vẽ méo chữ.
- Cảnh có chữ, thêm phòng hờ: `keep all text on the image completely unchanged, do not redraw any text`

## 4. QUY TRÌNH 6 BƯỚC CHO 1 CẢNH (lặp lại C01→C25)

1. **raphael.app/?mode=video** → chế độ Image-to-Video → kiểm tra 16:9 / 720p / thời lượng theo bảng.
2. **Upload 1 ảnh** (`tu-lieu/anh/cXX-...png`) vào ô Start (hoặc First frame).
3. **Dán prompt chuyển động** từ dòng *Chuyển động:* của cảnh đó trong file `07`.
4. **Generate** → chờ (thường 1–3 phút tuỳ model).
5. **Soi 3 điểm:**
   - Ri không méo mặt / đổi màu / mọc thêm chi tiết?
   - Chuyển động đúng hướng đúng ý prompt?
   - Chữ trên ảnh không bị vẽ méo khi động?
   - Không ưng → sửa prompt (giảm chuyển động, thêm `camera static`) → Generate lại. Thường 1–2 lần là ưng.
6. **Tải về ngay** → lưu `bai-1-lop-4/tu-lieu/clip/` với tên **y hệt ảnh**, chỉ đổi đuôi: `c05-co-may-khoi-dong.png` → `c05-co-may-khoi-dong.mp4`.

**Làm theo cụm:** ảnh cảnh xong → video cảnh đó → sang cảnh kế. Đặt tên ngay khi tải về.

## 5. BẢNG PHÂN CẢNH — CHẾ ĐỘ & THỜI LƯỢNG GỢI Ý

| Cảnh | Nội dung | Chế độ | Thời lượng | Vị trí trong video |
|---|---|---|---|---|
| C01 | Logo mở đầu | 1 ảnh | 5s | 0:00–0:05 |
| C02 | Ri trong lớp trống | 1 ảnh | 8s | 0:05–0:13 |
| C03 | Bóng bay "HÔM QUA" | 1 ảnh | 8s | 0:13–0:21 |
| C04 | Chân chạy bánh xe | 1 ảnh | 5s | 0:25–0:30 |
| C05 | Cỗ máy khởi động | 1 ảnh | 5s | 0:30–0:35 |
| C06 | Bay qua trường | Start C06 → End C07 | 5s | 0:35–0:40 |
| C07 | Ghế vẽ loằng ngoằng | 🖼️ TĨNH — không cần clip | — | dùng ảnh + zoom khi dựng |
| C08 | "KHÔNG TỒN TẠI?!" | 1 ảnh | 8s | 1:10–1:18 |
| C09 | Bảng định nghĩa | 🖼️ TĨNH — không cần clip | — | dùng ảnh |
| C10 | Ri đếm 5 ngón | 1 ảnh | 8s | 1:20–1:28 |
| C11 | Tháp di tích | 🖼️ TĨNH — không cần clip | — | dùng ảnh |
| C12 | Gag không chạm | 1 ảnh | 5s | 1:35–1:40 |
| C13 | Tủ kính bảo tàng | 🖼️ TĨNH — không cần clip | — | dùng ảnh |
| C14 | Gag cắn dao đá | 1 ảnh | 5s | 1:45–1:50 |
| C15 | Dải ảnh phim | 🖼️ TĨNH — không cần clip | — | dùng ảnh |
| C16 | Sách mở, chim bay | Start C16 → End C17 | 5s | 2:10–2:15 |
| C17 | Gag lăn tròn | 1 ảnh | 5s | 2:15–2:20 |
| C18 | Bà kể chuyện | 1 ảnh | 8s | 2:30–2:38 |
| C19 | 2 biển TRƯỚC/SAU | 1 ảnh | 5s | 2:50–2:55 |
| C20 | Cầu thời gian | 1 ảnh | 8s | 3:00–3:08 |
| C21 | 100 năm → THẾ KỈ | 1 ảnh | 5s | 3:15–3:20 |
| C22 | Đồng hồ 1945 | 🖼️ TĨNH — không cần clip | — | dùng ảnh + zoom |
| C23 | 3 viên ngọc | 1 ảnh | 8s | 3:40–3:48 |
| C24 | Đền Hùng hiện lên | Start C24 → End C25 | 5s | 4:00–4:05 |
| C25 | Ri bay đi — kết | 1 ảnh | 8s | 4:05–4:13 |

> ⏱️ Con số trên chỉ để tạo clip đủ dài — khi dựng sẽ cắt đúng nhịp giọng đã thu.

## 6. LỖI THƯỜNG GẶP & CÁCH SỬA

| Lỗi | Nguyên nhân | Sửa |
|---|---|---|
| Ri méo mặt giữa clip | Chuyển động quá mạnh | Thêm `camera static`, giảm hành động, hoặc đổi model mạnh hơn |
| Chữ bị vẽ méo khi động | AI vẽ lại vùng chữ | Thêm `keep all text completely unchanged, do not redraw any text` |
| Clip ra dọc 9:16 | Quên đổi tỉ lệ | Đổi 16:9 TRƯỚC khi Generate |
| Ri xuất hiện 2 con rồng | AI nhầm ảnh nhiều hướng | Dùng ảnh chỉ có 1 Ri; vẫn lỗi thì đổi ảnh hoặc thêm `only one dragon in the scene` |
| Chuyển động nhảy/bứt | Prompt động quá nhiều | Tách 2 clip ngắn rồi ghép |
| Clip có tiếng/ồn lạ | Model sinh audio sẵn | **Mute khi dựng** — âm thanh sẽ dùng giọng thu + SFX tự thêm |
| Start/End nội suy méo giữa chừng | Đặc tính Frames-to-Video | Chỉ dùng cho cảnh không thoại — cảnh có thoại quay lại 1 ảnh |

## 7. TIẾN ĐỘ GỢI Ý (1 buổi ≈ 8–10 clip)

- **Buổi 1:** test 3 cảnh dễ trước (C02, C15, C19) làm quen UI → chạy C01→C09.
- **Buổi 2:** C10→C21 (gồm 3 cảnh mới của phân cảnh 2b).
- **Buổi 3:** C22→C28 + cảnh lỗi.
- Dự phòng **x2 lượt**: trung bình 2 lần tạo mới ưng 1 cảnh → 19 cảnh ≈ 40 lượt video.

## 8. KIỂM TRA TRƯỚC KHI SANG BƯỚC DỰNG

- [ ] **19 clip** trong `tu-lieu/clip/`, tên đúng `cXX...mp4` — danh sách đầy đủ ở `09-todo-can-sua.md` bước C
- [ ] Mỗi clip: Ri không méo, chữ không hỏng, đúng hướng chuyển động
- [ ] 8 ảnh tĩnh (C07, C09, C10, C11, C14, C16, C18, C25) để dành cho dựng — không nằm trong danh sách clip
- [ ] Cập nhật `05-quy-trinh-tien-do.md`