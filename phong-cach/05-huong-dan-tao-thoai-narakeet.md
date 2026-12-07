# 🎙️ HƯỚNG DẪN TẠO THOẠI RI — NARAKEET & VBEE (đã kiểm tra trực tiếp trang web)

> Cập nhật: kiểm tra trang Narakeet ngày làm video Bài 1. Free: **20 file tạo thật, không cần đăng ký**.
> Nút **Preview nghe thử MIỄN PHÍ, không tắt hạn mức** → nghe thả ga, chỉ bấm "Create Audio" khi đã ưng.
>
> **Đang dùng: Phương án B — Vbee** (giọng trẻ em tiếng Việt bản địa, xem ở cuối file).

---

## Bước 0 — Mở trang

Vào: **https://www.narakeet.com/languages/text-to-speech-vietnamese/**

Trang có sẵn khung tạo thử: ô nhập text + danh sách giọng + nút **Create Audio**.

## Bước 1 — Chọn giọng cho chú Rồng Ri

Giọng tiếng Việt bản địa có 6 cái (dropdown trên trang):

| Giọng | Loại | Đoán trước khi thử |
|---|---|---|
| **Minh (Male)** | Nam | ⭐ Ứng viên số 1 — giọng nam chuẩn, hợp "chú rồng vui tính" |
| **Quang (Male)** | Nam | Ứng viên số 2 |
| **Nam (Male)** | Nam | Ứng viên số 3 |
| Nga (Female) | Nữ | Dự phòng (giọng bà kể chuyện trong cảnh Trạm 5?) |
| Hoa (Female) | Nữ | Dự phòng |
| Trinh (Female) | Nữ | Dự phòng |

Ngoài ra có giọng **Polyglot** (đa ngôn ngữ, đọc được tiếng Việt) — trong đó có **giọng trẻ em: Shuang (Child, Female), Mengyao (Child, Female)**. Giọng trẻ em có thể bị "l accents" nhẹ khi đọc Việt, nhưng nếu đọc ổn thì RẤT hợp linh vật cho trẻ.

**Cách chọn (nghe thử miễn phí):**
1. Dán câu `p01` vào ô text: `Các bạn ơi, HÔM QUA của tụi mình... MẤU TIÊU RỒI!`
2. Chọn **Minh (Male)** → bấm nút tạo nghe thử (nút preview/không tải file thì không mất lượt)
3. Đổi giọng **Quang** → nghe → đổi **Nam** → nghe
4. Cuối cùng thử **Shuang** hoặc **Mengyao** (giọng trẻ em) → nghe kỹ chỗ dấu: "máu tiêu", "tụi mình"
5. Chọn 1 giọng → **dùng nguyên giọng đó cho cả 30 câu** (không đổi giữa chừng)

## Bước 2 — Tạo 30 câu (để vừa hạn mức 20 file)

Hạn mức free là **20 file tạo thật** mà ta cần 30 câu → làm theo **cảnh** (5 file lớn), mỗi file gom các câu của cảnh đó:

1. Mở file `bai-1-lop-4/am-thanh/loi-thoat-tts.md`
2. Copy **toàn bộ phần "Bản TTS" của 1 cảnh** (các câu, xuống dòng bình thường, không kèm tên file p01... và không kèm cột "giọng điệu")
3. Dán vào Narakeet → chọn giọng đã chốt ở Bước 1
4. **Format: chọn `mp3`** (dropdown format: m4a / mp3 / wav — mp3 tiện dựng nhất)
5. Bấm **Create Audio** → chờ vài giây → **tải file về**
6. Đặt tên file theo cảnh, lưu vào `bai-1-lop-4/am-thanh/`:

| Tên file tải về đặt lại | Nội dung | Số câu |
|---|---|---|
| `phan-canh-1.mp3` | p01–p03 (Hook) | 3 |
| `phan-canh-2.mp3` | p04–p08 (Lịch sử là gì) | 5 |
| `phan-canh-3.mp3` | p09–p18 (5 cỗ máy thời gian) | 10 |
| `phan-canh-4.mp3` | p19–p24 (Dòng thời gian) | 6 |
| `phan-canh-5.mp3` | p25–p30 (Ghi nhớ & kết) | 6 |

**Mẹo:** giữa các câu, cách nhau **1 dòng trống** → Narakeet sẽ ngắt nghỉ tự nhiên giữa câu (kịp SFX "ding" giữa các trạm).

## Bước 3 — Nghe kiểm & tạo lại câu sai (quan trọng!)

Mở từng file `phan-canh-*.mp3` nghe cả đoạn:

- ✅ **Sai dấu ở câu nào** → quay lại Narakeet, tạo **riêng câu đó** (1 lượt), cắt ra và thay vào khi dựng
- ⚠️ Câu hay sai nhất dự đoán: `p21` (số năm), `p23`, `p24` (số năm 1945/1901/2000), `p17` ("chống Mỹ"), `p10` ("Đền Đô")
- Nếu câu số bị đọc lơ lớ → thử viết lại theo bảng gợi ý trong `loi-thoat-tts.md` (đã viết số bằng chữ sẵn)

**Còn dư lượt tạo (20 − 5 = 15 lượt)?** Dùng để tạo lại các câu sai dấu, hoặc tạo riêng những câu cần **đọc nhịp chậm** cho trẻ đọc theo:
- `p18` (DI TÍCH – HIỆN VẬT – ...) tạo riêng, chậm
- `p26`, `p27`, `p28` (3 viên ngọc) tạo riêng, chậm rõ từng chữ

## Bước 4 — Chỉnh tốc độ (nếu cần)

Khung tạo nhanh trên trang tiếng Việt **không có tuỳ chọn tốc độ**. Nếu cả bài đọc quá nhanh/quá chậm:
1. Vào **https://www.narakeet.com/create/text-to-audio.html** (công cụ đầy đủ, cần dùng trong trang, vẫn free trong hạn mức)
2. Ở đây có tuỳ chọn **tốc độ, âm lượng, định dạng**
3. Hoặc chỉnh tốc độ về sau trong phần mềm dựng (CapCut/Premiere) — tiện hơn

## Bước 5 — Xong

Checklist thu âm xong:
- [ ] 5 file `phan-canh-1.mp3` → `phan-canh-5.mp3` trong `bai-1-lop-4/am-thanh/`
- [ ] Đã nghe toàn bộ, ghi lại câu sai dấu (nếu có) vào cuối file này
- [ ] Đã tạo riêng các câu cần chậm/rõ (p18, p26–p28)
- [ ] Đã nghe thử giọng trẻ em (Shuang/Mengyao) và quyết định dùng/bỏ

> 📌 **Ghi lỗi thực tế khi tạo:** _(ghi vào đây, ví dụ: "p21 đọc 'hai không hai lẻ năm' thành '2020 lẻ 5' — đã tạo lại ngày...")_

---

# 🅱️ PHƯƠNG ÁN B — VBEE (ưu tiên dùng, giọng Việt bản địa + có giọng trẻ em)

## Vì sao Vbee hợp hơn cho video này
- Công ty Việt, AI được huấn luyện riêng cho tiếng Việt (6 thanh điệu, 200+ giọng ba miền) → đọc dấu chuẩn hơn Narakeet
- Có hẳn **giọng trẻ em tiếng Việt**: **bé Việt Bách** (năng động, hứng khởi) và **bé Ngân Hà** (nhẹ nhàng, ngọt ngào) — đúng chất linh vật kể chuyện
- Bản quyền tiếng Việt rõ ràng, có giấy phép thương mại khi cần
- Free: **3.000 điểm/ngày (≈ 3.000 ký tự ≈ 4 phút giọng đọc)**, mỗi lần chuyển tối đa 3.000 ký tự — đủ tạo cả bài 1 trong 1 ngày
- Điểm free reset mỗi ngày → không cần đăng ký mới, chỉ cần quay lại hôm sau nếu hết

## Các bước (5 phút)
1. Vào **vbee.vn** → đăng ký tài khoản (email/SĐT, miễn phí)
2. Chọn mục **"Chuyển văn bản"**
3. Bấm **"Chọn giọng đọc"** → bộ lọc: Ngôn ngữ = Tiếng Việt, Loại giọng = **trẻ em** → chọn **bé Việt Bách** (nghe thử mẫu audio bên cạnh giọng trước) — nếu thấy quá nhí thì thử lọc giọng nam miền Bắc/Nam có phong cách "kể chuyện"
4. Copy khối "Bản TTS" của **1 cảnh** trong `bai-1-lop-4/am-thanh/loi-thoat-tts.md` (mỗi câu 1 dòng, cách 1 dòng trống) → dán vào ô văn bản
5. Bấm chuyển đổi → nghe → tải về MP3 → đặt tên `phan-canh-1.mp3`… `phan-canh-5.mp3` vào `bai-1-lop-4/am-thanh/`

## Quản lý 3.000 điểm/ngày
- Toàn bộ ~30 câu chỉ ≈ 1.800–2.200 ký tự → tạo đủ 5 cảnh + dư ~800 ký tự cho tạo lại
- **Mỗi lần chuyển đổi đều tốn điểm** → nghe kỹ trước khi bấm lại; câu nào sai dấu tạo riêng câu đó (rẻ, vài chục ký tự)
- Hết điểm → quay lại hôm sau (reset mỗi ngày) hoặc dùng nốt Narakeet (còn 15 lượt Create Audio)

## So sánh nhanh để quyết
| | Narakeet | Vbee |
|---|---|---|
| Giọng trẻ em tiếng Việt | Chỉ giọng polyglot (dễ l accents) | ✅ Bé Việt Bách, bé Ngân Hà bản địa |
| Hạn mức free | 20 file (tổng) | 3.000 ký tự/ngày (reset hằng ngày) |
| Đọc dấu tiếng Việt | Thỉnh thoảng sai | Chuẩn hơn (huấn luyện riêng cho Việt) |
| Bản quyền kênh YouTube | ❗ Chưa rõ ở free | ✅ Rõ ràng |

---

## ⚠️ Lưu ý bản quyền (ĐÃ XÁC MINH qua điều khoản chính thức)

**Narakeet — free KHÔNG được dùng thương mại (nói rõ):**
- Điều khoản chính thức (narakeet.com/docs/usage-rights-copyright): *"Commercial use is not allowed for any content created using a free account. You can only use such materials for personal and evaluation purposes."* → file tạo bằng tài khoản free **không được đăng lên kênh YouTube kiếm tiền / kiếm tiền từ mạng xã hội**.
- Bản quyền thương mại chỉ có khi **mua gói trả phí** — Narakeet tính **một lần** theo phút (gói nhỏ nhất 30 phút audio, không phải thuê bao hằng tháng).
- → Dùng free Narakeet cho: nghe thử giọng, làm bản nháp/test trước khi dựng. Muốn đăng chính thức → mua gói nhỏ nhất hoặc chuyển sang Vbee.

**Vbee — free cũng chưa được cấp quyền thương mại rõ ràng:**
- Điều khoản (policy.vbee.vn) chỉ cấp quyền thương mại khi dùng **gói trả phí** (Tiêu chuẩn/Đặc biệt/VIP/VIP+); tài khoản free thuộc dạng dùng thử.
- Vbee còn có hệ thống giám sát tự động phát hiện lạm dụng "sử dụng quá mức cho mục đích thương mại" trên tài khoản free.
- → Cách an toàn: tạo/ngh试 free để chọn giọng + dựng nháp; trước khi **đăng chính thức lên kênh** (đặc biệt khi bật kiếm tiền) thì mua gói Tiêu chuẩn nhỏ nhất của Vbee rồi tạo lại 5 file từ bản chữ đã chuẩn (chỉ mất 10 phút).

**Kết luận thực tế cho dự án:**
- Kênh đang xây, chưa bật kiếm tiền: dùng free Vbee tạo và đăng — rủi ro thấp, nhưng kỹ thuật là vi phạm điều khoản nếu bị soi.
- Muốn sạch hoàn toàn: mua gói nhỏ nhất một lần rồi tạo lại toàn bộ lời kể từ `loi-thoat-tts.md` — chi phí một tập chỉ vài chục nghìn đồng.
- Bản chữ đã chuẩn sẵn → đổi nền tảng bất cứ lúc nào mà không phải làm lại nội dung.
