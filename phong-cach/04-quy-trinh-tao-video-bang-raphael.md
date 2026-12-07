# 🖥️ QUY TRÌNH TẠO VIDEO BẰNG RAPHAEL.APP — CHO DỰ ÁN LỊCH SỬ CẤP 1

> **Raphael.app là gì?** Bộ công cụ AI chạy trên trình duyệt (không cần cài):
> - **Tạo ảnh từ chữ** (text-to-image): Nano Banana, GPT Image, Seedream...
> - **Sửa ảnh** (image editor), **tách nền**, **kéo dài ảnh** (uncrop)
> - **Tạo video** từ chữ hoặc từ ảnh (image-to-video): Kling, Veo, Seedance, Hailuo — mỗi clip **3–30 giây**
>
> ⚠️ **Điểm quan trọng nhất phải hiểu trước:** Raphael tạo ra **các clip ngắn**, không tạo được video 4–5 phút liền mạch. Công thức đúng là:
>
> **Ảnh các cảnh → Clip ngắn 5–10 giây → Ghép lại + thu giọng + nhạc trong CapCut/Premiere**

---

## SƠ ĐỒ TỔNG QUAN

```
Kịch bản (đã có) ─► Tạo ảnh từng cảnh ─► Biến ảnh thành clip động ─► Ghép + âm thanh ─► Xuất bản
     (Bước 0)           (Bước 1-2)              (Bước 3)                (Bước 4)          (Bước 5)
```

---

## BƯỚC 0 — CHUẨN BỊ TRƯỚC KHI MỞ RAPHAEL

1. Mở kịch bản `bai-1-lop-4/03-kich-ban-video.md`, chuyển bảng 2 cột thành **danh sách cảnh** — mỗi dòng = 1 ảnh/clip. Video 4,5 phút cần khoảng **20–25 cảnh**.
2. Lập bảng phân cảnh (tự làm trong file `04-tu-lieu-can-thu-thap.md` hoặc bảng tính):
   | # | Cảnh | Loại (ảnh tĩnh / clip động) | Thời lượng |
   |---|---|---|---|
   | 1 | Logo mở đầu | clip | 5s |
   | 2 | Ri nói "HÔM QUA MẤU TIÊU" | clip | 8s |
   | ... | | | |
3. **Thu giọng trước** (giọng Ri đọc toàn bộ thoại) — làm ở ngoài Raphael. Có giọng rồi mới biết mỗi cảnh cần bao lâu → tiết kiệm rất nhiều lượt tạo video.

---

## BƯỚC 1 — TẠO "GIẤY NHÂN VẬT" CHO RỒNG RI (làm 1 lần, dùng suốt series)

Mục tiêu: **Ri phải giống nhau trong mọi cảnh, mọi tập**. AI dễ vẽ nhân vật khác đi mỗi lần → phải có ảnh "chuẩn mực" làm tham chiếu.

1. Vào **raphael.app → Text-to-Image**.
2. Tạo prompt "nhân vật chuẩn", ví dụ:
   > *"Chibi cartoon dragon mascot, small cute green dragon with big round eyes, small pilot goggles on head, tiny wings, friendly smile, full body, standing pose, clean flat 2D animation style, thick outlines, solid pastel colors, white background, character sheet"*
3. Dùng **model hỗ trợ tham chiếu** (GPT Image / Nano Banana) và tạo thêm **3–5 tư thế**: chào tay, chớp mắt, gãi đầu, hoảng sợ, vẫy tay bay lên.
4. **Chọn 1 ảnh đẹp nhất làm "ảnh gốc"** → lưu vào `bai-1-lop-4/tu-lieu/nhan-vat/`. Tập nào cũng dùng ảnh này làm tham chiếu (image-to-image / reference) để giữ mặt mũi, màu sắc nhất quán.
5. Tạo luôn **logo series** + **nhạc hiệu** prompt: *"funny cartoon logo banner, title 'LỊCH SỬ CÓ GÌ VUI?', ..."* — nhớ chữ tiếng Việt AI hay vẽ sai, tốt nhất **chỉ để khoảng trống, chèn chữ sau trong CapCut**.

---

## BƯỚC 2 — TẠO ẢNH TỪNG CẢNH (text-to-image)

Cho từng dòng trong bảng phân cảnh:

1. **Công thức prompt 4 phần** (dùng cho mọi cảnh):
   ```
   [Nội dung cảnh — theo kịch bản] + [Nhân vật: the small green dragon mascot Ri, wearing goggles]
   + [Phong cách cố định: flat 2D cartoon, thick outlines, pastel colors, clean background, 16:9]
   + [Góc máy: wide shot / close-up / side view...]
   ```
   Ví dụ cảnh phân cảnh 2:
   > *"Cute small green dragon mascot looking shocked with wide eyes, giant pencil drawing scribbles on classroom desk, flat 2D cartoon style, thick outlines, pastel colors, wide shot, 16:9"*
2. **Tạo 2–4 biến thể** mỗi cảnh, chọn tốt nhất.
3. **Khuyết điểm hay gặp & cách sửa**:
   - Chữ tiếng Việt trong ảnh sai → không yêu cầu chữ trong prompt; chèn chữ sau khi dựng
   - Chi tiết sai (rồng có 5 chân...) → dùng **Image Editor**: mô tả chỗ cần sửa ("remove the extra leg")
   - Ảnh đẹp nhưng hơi chật → dùng **Uncrop** kéo dài viền 16:9
   - Nhân vật cần tách khỏi nền để bay qua lại → **Background Remover**, lưu bản PNG trong suốt
4. Đặt tên file rõ ràng: `c07-tram1-ditich-v1.png` (số cảnh + nội dung + phiên bản) — lưu vào thư mục `bai-1-lop-4/tu-lieu/anh/`.

---

## BƯỚC 3 — BIẾN ẢNH THÀNH CLIP ĐỘNG (image-to-video)

Không phải cảnh nào cũng cần chuyển động mạnh — chia làm 3 loại để tiết kiệm lượt tạo:

| Loại cảnh | Xử lý | Cách làm |
|---|---|---|
| Cảnh **tĩnh** (bảng chữ, biểu tượng, tư liệu) | Không cần tạo video | Dùng ảnh tĩnh, cho trượt/zoom nhẹ khi dựng — rẻ và chắc chắn |
| Cảnh **chuyển động nhẹ** (Ri nói chuyện, gãi đầu) | Clip 5–8 giây | Upload ảnh Ri → prompt mô tả chuyển động |
| Cảnh **chuyển động mạnh** (cỗ máy bay, nổ vui, pháo hoa) | Clip 8–15 giây | Upload ảnh + prompt cặn kẽ hơn |

1. Vào **raphael.app → Image-to-Video**, upload ảnh cảnh.
2. Công thức prompt chuyển động:
   ```
   [Chủ thể làm gì] + [camera: slow zoom in / pan left / static] + [giữ gì: keep the character's face and colors unchanged]
   ```
   Ví dụ: *"The small green dragon happily waves its arms and spins in a circle, camera slowly zooms in, keep character face and colors unchanged, cartoon animation style"*
   - Cụm **"keep ... unchanged"** rất quan trọng — giữ nhân vật không bị AI "vẽ lại" làm khác mặt.
3. **Chọn model**: bắt đầu bằng model rẻ/nhanh (Hailuo Turbo, Kling Flash) để thử; cảnh quan trọng mới dùng Veo/Kling bản mạnh. Độ phân giải 720p đủ dùng cho YouTube 1080p khi dựng.
4. Cảnh nào ra không ưng → tạo lại với prompt rõ hơn, hoặc thử model khác.
5. Lưu clip: `c07-tram1-ditich.mp4` vào `bai-1-lop-4/tu-lieu/clip/`.

---

## BƯỚC 2.5 — LÀM TRÊN GIAO DIỆN RAPHAEL: TỪ ẢNH → VIDEO (2 tab)

### A. Tab IMAGE — tạo ảnh cảnh
1. Chọn **tab Image**, đổi tỉ lệ **1:1 → 16:9** (nút cạnh số lượng ảnh).
2. Bấm **"+ Reference"** (tối đa 6 ảnh) → tải ảnh Ri chuẩn + ảnh bối cảnh cần giữ.
3. Dán prompt cảnh (công thức 4 phần ở Bước 2). Model **Seedream 3.5 Pro** mặc định là ổn cho cartoon; khó nhất quán nhân vật thì thử GPT Image.
4. **Generate** → chọn bản ưng → **tải về** (nút download) → đặt tên `c07-tram1-ditich.png`.

### B. Tab VIDEO — biến ảnh thành clip
1. Chuyển sang **tab Video**, chọn chế độ **Image-to-Video** (không phải Text-to-Video).
2. **Upload ảnh vừa tạo** vào.
3. Viết **prompt chuyển động** — chỉ mô tả CHUYỂNG ĐỘNG (ảnh đã chứa nội dung rồi):
   ```
   [chủ thể làm gì] + [camera: slow zoom in / static / pan left] +
   keep the character's face, colors and composition unchanged
   ```
4. Chọn model video: bắt đầu bằng bản rẻ/nhanh (Hailuo Turbo, Kling Flash); cảnh chủ chốt mới dùng Veo/Kling bản mạnh. Chọn **720p** là đủ để dựng.
5. Đặt **thời lượng 5–10 giây** tùy nhịp thoại đã thu.
6. **Generate** → xem kết quả → không ưng thì tạo lại với prompt rõ hơn → ưng thì **tải về**, đặt tên `c07-tram1-ditich.mp4`.

### C. Mẹo làm nhanh trên UI
- **Tab Video có lượt Free** — dùng lượt free cho các cảnh test trước.
- Gặp lỗi nhân vật bị "vẽ lại" → thêm cụm *keep unchanged* và giảm chuyển động (camera static).
- Cảnh tĩnh (bảng chữ, banner) → **bỏ qua tab Video**, dùng ảnh tĩnh + zoom khi dựng — tiết kiệm lượt.
- Làm theo cụm: ảnh của cảnh xong ngay → video cảnh đó → sang cảnh kế. Đặt tên file ngay khi tải về.

---

## BƯỚC 4 — DỰNG VIDEO HOÀN CHỈNH (ngoài Raphael — CapCut miễn phí)

1. **Nhập** giọng đã thu + toàn bộ ảnh/clip + nhạc SFX (nguồn trong `phong-cach/03-am-thanh-va-hinh-anh.md`).
2. **Đặt giọng đọc làm xương sống** trên timeline trước, rồi ráp cảnh theo từng câu thoại.
3. Cảnh tĩnh: thêm hiệu ứng **zoom/trượt nhẹ** cho đỡ chết.
4. **Chèn chữ tiếng Việt** (từ khóa to đậm, phụ đề) — làm ở bước này, không nhờ AI vẽ.
5. **Rắc SFX theo gag** (đã đánh dấu *(SFX)* trong kịch bản): xì hơi, boing, pháo hoa...
6. Nhạc nền: 1 bài phiêu lưu nhẹ, giảm 20% âm lượng khi có lời đọc.
7. Xuất **1080p, 30fps**.

---

## BƯỚC 5 — KIỂM TRA & XUẤT BẢN
- Xem lại đối chiếu `02-yeu-cau-can-dat.md` (đủ 5 phương tiện chưa?)
- Xem cả video 1 lần với tai nghe: đứt âm nào, chen chữ nào chưa?
- Cập nhật `05-quy-trinh-tien-do.md`.

---

## ⚠️ LƯU Ý QUAN TRỌNG KHI DÙNG RAPHAEL

1. **Nhất quán là ưu tiên số 1** — luôn kèm ảnh gốc Ri làm tham chiếu và cụm "keep unchanged". Màu chữ, phong cách phải y hệt mọi tập.
2. **Không nhờ AI vẽ chữ tiếng Việt** — gần như chắc chắn sai chính tả; chữ làm trong phần dựng.
3. **Chi phí/lượt tạo**: các model mạnh tốn lượt/thời gian chờ — thử prompt bằng model rẻ, chỉ "đổ tiền" vào cảnh chủ chốt (mở đầu, kết).
4. **Kiểm tra điều khoản sử dụng** ảnh/video tạo ra trước khi thương mại hóa kênh.
5. **Giữ thư mục tên file chuẩn** từ đầu — đến tập 5 bạn sẽ có hàng trăm file, đặt tên bừa sẽ tìm không ra.
6. AI tạo hình có thể lệch lịch sử (trang phục, di tích) → **so với SGK/tư liệu thật** trước khi duyệt cảnh.

## 📊 TÓM TẮT SỐ LƯỢNG CHO 1 TẬP (4,5 phút)
| Thành phần | Số lượng |
|---|---|
| Ảnh cần tạo | ~20–25 (tính cả bản dự phòng) |
| Clip động cần tạo | ~10–15 (còn lại dùng ảnh tĩnh) |
| Lượt tạo video dự phòng | x2 (trung bình tạo 2 lần mới ưng) |
| Thời gian làm hết 1 tập (đã quen tay) | ~2–3 buổi làm việc |
