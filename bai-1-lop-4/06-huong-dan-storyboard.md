# ✏️ BÀI 1 (LỚP 4) — HƯỚNG DẪN LÀM STORYBOARD

> **Storyboard là gì?** Tranh "phác thảo khung hình" — mỗi ô vẽ 1 cảnh của video, ghi kèm thoại/hiệu ứng. Nó là **bản thiết kế trước khi vào Raphael** — giúp bạn biết chính xác cần tạo ảnh nào, không tạo lãng phí.

---

## 1. NGUYÊN TẮC VÀNG: KHÔNG CẦN ĐẸP!

- Trẻ con vẽ que củi cũng đủ — chỉ cần **ai xem cũng hiểu**: ai đang ở đó, đang làm gì, ở đâu.
- Không vẽ đẹp = không tốn thời gian. Mỗi ô chỉ nên tốn **1–3 phút**.
- Storyboard chỉ sống 2 tuần rồi bỏ — nó là công cụ, không phải tác phẩm.

## 2. CÁCH LÀM (PHƯƠNG PHÁP VẼ TAY + CHỤP ẢNH)

**Bước chuẩn bị (5 phút):**
1. **Storyboard v1.0 (cũ):** mở `storyboard.html` → Ctrl+P để in (7 trang A4: 1 trang bìa + 6 trang 25 cảnh — **số cảnh và thời lượng đã cũ**; bản D01 cần **8 trang cho 28 cảnh**, mỗi ô đã có sẵn hình dung, thoại, SFX, thời lượng, tên file).
   Nếu muốn tự vẽ tay từ đầu thì in **template trắng** `storyboard-mau.html`: mỗi trang 6 ô, ô vẽ **tỉ lệ 16:9** (khung chữ nhật ngang).
2. Đặt kịch bản `03-kich-ban-video.md` bên cạnh.

**Với từng phân cảnh (5 khối phân cảnh của tập 0):**
1. **Chia nhỏ**: mỗi phân cảnh → 3–5 ô. Cứ mỗi lần có **thay đổi lớn trên màn hình** (chuyển cảnh, nhân vật xuất hiện, chữ nổ ra) = 1 ô mới. Tập 0 cần ~20–25 ô.
2. **Vẽ trong ô**: hình người/vật bằng hình khối đơn giản (tròn đầu, que tay). Vẽ mũi tên chỉ chuyển động: `→` di chuyển, `⤢` zoom to, `✱` nổ/hiệu ứng.
3. **Ghi dưới ô** (chỉ ghi tắt, không chép nguyên kịch bản):
   - Thoại quan trọng nhất của ô đó (1 câu)
   - SFX cần (boing, pháo hoa...)
   - Thời lượng (5s, 8s...)
4. **Đánh số ô** = số cảnh: `C01, C02...` — sau này ảnh/clip trên Raphael cũng đặt tên theo số này → không lạc trật tự.
5. Chụp ảnh từng trang, lưu vào `bai-1-lop-4/storyboard/anh-chup/`.

## 3. CÁCH NHANH HƠN: "NẶM TRẺM" TỪ BẢNG KỊCH BẢN

Vì kịch bản tập 0 đã có sẵn bảng 2 cột (thoại | hình ảnh), bạn chỉ cần:
- Đi từng dòng bảng, tự hỏi: *"dòng này cần 1 ô không?"* → tô đậm dòng nào cần
- Vẽ theo đúng mô tả cột phải — **cột phải của kịch bản chính là nội dung ô storyboard rồi!**

## 4. VÍ DỤ — PHÂN CẢNH 1 (HOOK) CỦA TẬP 0

| Ô | Hình vẽ (mô tả) | Ghi dưới ô |
|:---:|---|---|
| C01 | Logo chữ to giữa màn hình, rồng nhỏ nhảy múa dưới chân chữ | Nhạc hiệu mở · 5s |
| C02 | Ri đứng giữa lớp trống, nhìn quanh, tay chỉ lên trời | "HÔM QUA... MẤU TIÊU RỒI!" · SFX xì hơi · 8s |
| C03 | Quả bóng chữ "HÔM QUA" bay lên, Ri chạy theo nhảy níu | 6s |
| C04 | Ri chân quay tít thành bánh xe, mồ hôi bắn | "chạy bộ tới năm sau!" · 5s |
| C05 | Cỗ máy trấu rồng rung lắc, khói nổ xanh | SFX rùng rùng xe máy · 8s |

## 5. CÁCH 2 — TẠO STORYBOARD BẰNG RAPHAEL.APP (không cần vẽ tay)

Raphael tạo được storyboard trực tiếp. Quy trình:

### Chuẩn bị
1. **Đổi tỉ lệ 16:9** trước khi tạo (giao diện mặc định là 1:1 — storyboard phải đúng tỉ lệ video).
2. **Tạo ảnh tham chiếu nhân vật trước** (như Bước 1 trong `phong-cach/04`): tạo 1 ảnh Ri đẹp nhất, tải về máy.

### Tạo từng ô storyboard
1. Ở màn hình tạo ảnh, bấm **"+ Reference"** → tải ảnh Ri lên (tối đa 6 ảnh tham chiếu).
2. Dán prompt theo công thức:
   ```
   [nội dung cảnh Cxx theo kịch bản] + the small green dragon mascot Ri in the reference image +
   rough storyboard sketch style, simple pencil-like linework, monochrome with one accent color,
   wide 16:9 frame, character poses and expressions clear
   ```
   Ví dụ ô C02:
   > *"Storyboard sketch: a classroom, the small green dragon mascot Ri in the reference image looks around the empty room and points up at the sky, shocked expression, rough pencil sketch style, simple linework, 16:9, wide frame"*
3. **Bí quyết: dùng phong cách "phác thảo"** (rough sketch / storyboard sketch) thay vì phong cách hoàn thiện — storyboard không cần đẹp, AI ra nhanh và bạn cũng dễ thấy nó "nháp".
4. Đặt tên tải về: `sb-C01.png`, `sb-C02.png`... lưu vào `bai-1-lop-4/storyboard/`.

### Chọn đường đi nào?
| | Vẽ tay | Storyboard bằng Raphael |
|---|---|---|
| Chi phí lượt tạo | 0 | ~20–25 lượt ảnh |
| Sửa cảnh | Gạch đi vẽ lại ngay | Tạo lại, tốn lượt |
| Nhân vật nhất quán | Tự tay kiểm soát | Phải dùng Reference mỗi lần |
| Khả năng "hiểu ý mình" | 100% | AI có thể vẽ sai ý cần chỉnh prompt |
| Nhanh khi đã quen | Chậm hơn nếu không vẽ giỏi | **Nhanh hơn** |

**Gợi ý thực tế**: nếu bạn định dùng Raphael tạo ảnh hoàn thiện cho video rồi — thì **nối luôn 1 mạch**: tạo ô storyboard nháp để chốt bố cục (khả năng nhìn tổng thể nhanh), ưng ô nào thì tạo lại bản **đầy màu, không chữ sketch** làm ảnh chính của video. Một lần prompt, hai lần giá trị.