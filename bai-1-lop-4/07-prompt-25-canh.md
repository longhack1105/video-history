# 🎨 TẬP 0 — DANH SÁCH SẢN XUẤT 28 CẢNH (PROMPT ĐÃ ĐẦY ĐỦ — DÁN LÀ CHẠY) · BẢN D01

> **Bản chất file:** mỗi ô = 1 cảnh trong video cuối: **Prompt ảnh** (tab Image) + **Prompt chuyển động** (tab Video, chỉ ô 🎬).
>
> **Mỗi prompt ảnh bên dưới ĐÃ GỘP SẴN 3 lớp:**
> ① Nội dung cảnh ② Nhân vật + **chống nhầm sheet nhiều hướng = 1 nhân vật** ③ Phong cách cố định + 16:9 (+ chữ tiếng Việt **NƯỚNG SẴN TRONG ẢNH** cho các cảnh có chữ)
>
> ⚠️ **QUY TẮC CHỮ NƯỚNG TRONG ẢNH:** sau khi sinh xong, **SOÁT CHÍNH TẢ từng ký tự tiếng Việt** (dấu ê, Ế, Ỷ…). Sai một chữ → regenerate ngay. AI rất hay gõ sai dấu tiếng Việt.
> → Dán nguyên dòng là chạy, không cần ghép thêm gì.
>
> ⚠️ **Mọi ô có cảnh Ri đều phải tải `ri-sheet.png` vào ô "+ Reference"** (trừ ô bảng chữ/trống không có Ri).
>
> ⚠️ **QUY TẮC NỀN:** mỗi prompt đều có câu mô tả nền rõ ràng (nếu thiếu → ảnh ra nền giấy trắng). Nền phải **nét căng, cùng outline dày và màu pastel bão hoà với nhân vật** — cấm mờ/haze/fade trắng. Nếu ảnh ra thiếu nền → dùng chế độ Edit: *"keep character unchanged, add a background of..."*.
> ⏱️ **Mỗi cảnh đã có THỜI LƯỢNG** ngay trên tiêu đề: `**4s** · 0:00–0:04` — cảnh đó phải chiếm đúng ngần ấy giây trên sóng. Cộng 28 cảnh = **3:16 (196s)** — bản D01, xem `09-todo-can-sua.md §D01`.
>
> 🔊 **MiniMax H3 tự sinh tiếng, không tắt được** — đừng viết "no speech" vào prompt, càng nhắc càng nhép miệng. Xem mục **🔊 ÂM THANH** ngay dưới.

---

## 🔊 ÂM THANH — MINIMAX H3 TỰ SINH TIẾNG, VÀ CÁCH CHẶN

**Đây là gốc rễ chuyện "nhân vật cứ nói tiếng nước ngoài":** MiniMax **H3 (kể cả H3 Max) sinh tiếng cùng lúc với hình** — vừa dựng hình vừa lồng tiếng và khớp khẩu hình. Model này **không có tham số bật/tắt tiếng**: âm thanh là mặc định, không request nào tắt được.

**Vậy nên làm NGƯỢC với phản xạ thường gặp: đừng viết "no speech / no dialogue / no talking" vào prompt.** H3 đọc prompt để quyết định cảnh này có lời thoại hay không. Prompt càng nhắc nhiều chữ *speech, dialogue, talking, narration, voiceover* thì nó càng chắc đây là cảnh có người nói → càng lồng tiếng và càng nhép miệng. Prompt cũ của file này có tới 6 chữ đó trong một câu — chính là nguyên nhân.

> ✅ **Đã xoá sạch mọi câu "no voice…" khỏi cả 28 prompt.** Giờ prompt chỉ tả hành động, không nhắc gì tới lời nói.

**Nếu vẫn ra tiếng, xử lý theo thứ tự:**

| # | Cách | Khi nào dùng |
|:---:|---|---|
| 1 | Cuối prompt thêm **một câu mô tả tích cực**, không dùng chữ "no": `Audio: soft wind and gentle cartoon ambience only.` | thử trước, rẻ nhất |
| 2 | Cho **miệng khép** trong ảnh gốc (thêm `mouth closed` vào prompt ảnh) — H3 nhép miệng theo khung miệng của ảnh | cảnh Ri không thoại mà vẫn thấy nhép miệng |
| 3 | Về CapCut: chuột phải clip → **Detach Audio** → **Delete**. Xong trong 2 giây/clip | luôn đúng, không bao giờ thất bại |
| 4 | Đổi sang **Hailuo 2.3** (bản không có tiếng) cho các cảnh Ri diễn | khi không muốn dọn tiếng từng clip |

**Quan trọng:** H3 có lỡ lồng tiếng thì cũng **không ảnh hưởng video cuối** — Detach Audio rồi xoá là xong, lời thoại thật do NaRaReet thu và ghép sau. **Đừng regenerate chỉ vì clip có tiếng.**

> 💡 Prompt **ẢNH** không cần câu âm thanh nào — ảnh không có tiếng.

---

## ⏱️ THỜI LƯỢNG — MỖI CẢNH NẰM TRÊN SÓNG BAO LÂU

Mỗi tiêu đề cảnh bên dưới đã ghi sẵn **số giây** và **timecode vào → ra**, khớp **bảng cuối file** và `timeline-dung.md`.

**Độ dài clip theo model** (chọn ở bước chọn model):

| Model | 1 clip dài | Có tiếng? |
|---|---|---|
| MiniMax **H3 / H3 Max** | 4–15s, có Start/End frame | 🔴 có, **không tắt được** |
| MiniMax **Hailuo 2.3** | 6s hoặc 10s | 🟢 không có tiếng |

→ Với **H3**: gần như cảnh nào cũng vừa trong 1 clip (cảnh động dài nhất là C21/C28 = 11s → 1 clip 8s + giữ khung 3s). Không phải kéo giãn gì cả.

- Cảnh dài hơn clip tối đa → nối 2 clip liên tiếp, lấy khung cuối clip trước làm Start của clip sau.
- ⚠️ **Không kéo chậm quá 130%** — hình sẽ giật, trẻ xem bị chóng mặt.
- 🖼️ 8 ô tĩnh (C07, C09, C10, C11, C14, C16, C18, C25) không cần clip: ảnh + zoom/pan nhẹ là đủ.
- 🎙️ Thời lượng trên tiêu đề là **thời gian trên sóng**, không phải độ dài clip AI.
- 🔁 Mỗi cặp chuyển cảnh là **4s** và **đã nằm trong** thời lượng cảnh — xem mục **🔁 CHUYỂN CẢNH** bên dưới.

Bảng đầy đủ 28 cảnh ở **cuối file** (mục ⏱️ BẢNG THỜI LƯỢNG 28 CẢNH).

---

## PHÂN CẢNH 1 — HOOK (5 ô)

**C01 · Logo mở đầu** 🎬 · **5s** · 0:00–0:05 *(ảnh logo dùng lại mọi tập — chữ đã nướng sẵn; clip 4s là cặp C01→C02)*
- Ảnh:
```
a colorful cartoon series logo badge with golden stars and sparkles, with the Vietnamese title "LỊCH SỬ CÓ GÌ VUI?" written in the center in big bold playful rounded letters with correct Vietnamese diacritics, the small cute chibi green dragon mascot Ri from the reference image peeking from the corner. The badge sits on a soft pastel radial background from light yellow to light blue filled with tiny stars and sparkles, drawn completely sharp. Render the text EXACTLY as written, spelled correctly, no other text. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- 🔁 **Cặp Start/End C01→C02 (4s — trọn trong 5s của C01: logo sống 4s + tan 1s):** Start = `c01-logo.png`, End = `c02-lop-trong.png`, prompt: `the logo badge stays sharp with tiny stars twinkling while the little dragon peeks out and claps its paws, then during the last part of the clip the whole image gently dissolves into the empty classroom, the title text stays completely unchanged until the dissolve starts.`
  - Đây là **clip duy nhất** của C01 — nhạc hiệu 4s khớp đúng độ dài clip; khung cuối trùng khít `c02-ri-trong-lop.png` nên C02 vào hình không giật.
  - ⚠️ AI tan quá sớm/quá muộn → tạo clip logo **tĩnh** 4s rồi cắt **0.4s tan** bằng hiệu ứng *Dissolve* trong CapCut (ăn chắc hơn, vẫn đúng nhịp nhạc hiệu).

**C02 · Ri trong lớp trống** 🎬 · **5s** · 0:05–0:10 *(khung đầu = khung cuối của cặp C01→C02 — không cần chuyển cảnh riêng)*
- Ảnh:
```
the small cute green dragon mascot Ri from the reference image, wearing pilot goggles, stands on the wooden floor in the middle of an empty classroom looking around curiously with big wide eyes. The background is a full bright classroom interior: wooden desks in rows, a green chalkboard, a big sunny window and a potted plant, drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, wide shot, 16:9
```
- Chuyển động: `the dragon slowly turns its head looking around the empty classroom, camera slow zoom in, keep the character's face, colors and composition unchanged.`

**C03 · Bóng bay chữ "HÔM QUA"** 🎬 · **3s** · 0:10–0:13 *(chữ nướng trong ảnh — soát chính tả từng ký tự trước khi dùng)*
- Ảnh:
```
a giant shiny balloon with the Vietnamese word "HÔM QUA" written in big bold playful rounded letters on the balloon, floating up into a bright sunny blue sky with a few soft rounded clouds above a schoolyard, the small cute green dragon mascot Ri from the reference image jumping high trying to grab the balloon string in a funny comic pose. The sky and a small part of the school rooftop below are drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động: `the balloon floats upward slowly and the dragon leaps and swings from its string, keep the text on the balloon unchanged, keep character face and colors unchanged.`

**C04 · Chân chạy thành bánh xe** 🎬 · **2s** · 0:13–0:15 *(cần hướng bên — trong prompt chỉ định SIDE view)*
- Ảnh:
```
the small cute green dragon mascot Ri from the reference image runs super fast with legs spinning into a blurry wheel shape, sweat drops flying, motion lines behind. He runs along a bright school hallway with a wooden floor, doors and sunny windows drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only the SIDE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, side view composition, 16:9
```
- Chuyển động: `the dragon's legs spin fast like a wheel, body bouncing with each step, camera follows gently from the side, keep face and colors unchanged.`

**C05 · Cỗ máy thời gian khởi động** 🎬 · **3s** · 0:15–0:18
- Ảnh:
```
a cute small cartoon TIME MACHINE vehicle shaped like an oval pod covered with overlapping green dragon-scale plates, with a round glass porthole window on the front, a tiny antenna on top, two small exhaust pipes puffing green smoke clouds, and a little hover glow under it, shaking and vibrating with puffs of green smoke, the small cute chibi green dragon mascot Ri from the reference image sitting on top gripping tight. The scene takes place in a green schoolyard IN FRONT of a colorful pastel primary school building with a gate and trees, blue sky with small clouds — NO ancient ruins, NO temples, NO pillars in the background. All drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động (clip đơn 4s): `the pod time machine shakes and vibrates with smoke puffs puffing out, the dragon holds on tight bouncing, camera static, keep character unchanged.`
- 🔁 **Cặp Start/End C05→C06 (cắt 2s đầu clip 4s — nằm trong C06, C06 còn 6s):** Start = `c05-co-may-khoi-dong.png`, End = `c06-bay-qua-truong.png`, prompt: `the scene smoothly transitions from the first frame to the last frame, gentle camera move, keep characters unchanged.`

---

## PHÂN CẢNH 2 — LỊCH SỬ LÀ GÌ? (4 ô · C06–C09)

**C06 · Ri bay qua trường học** 🎬 · **8s** · 0:18–0:26
- Ảnh:
```
the small cute green dragon mascot Ri from the reference image flies past a small colorful primary school building with a signboard above the gate. Around the school is a bright pastel blue sky with a few soft rounded clouds, green trees and a small road below, all drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, wide shot, 16:9
```
- 🔁 **C06 dùng `c05-c07.mp4` (12s = 2s cặp C05→C06 + 8s bay qua trường + 2s cặp C06→C07) — cắt lấy 8s:** 2s chuyển cảnh + 6s bay. C06 cũng là Start của cặp C06→C07:
  - Cặp C05→C06 (2s đầu của C06): Start = `c05-co-may-khoi-dong.png`, End = `c06-bay-qua-truong.png`, prompt: `the scene smoothly transitions from the first frame to the last frame, gentle camera move, keep characters unchanged.`
  - Cặp C06→C07 (2s đầu của C07 — C07 còn 3s zoom mặt ghế): Start = `c06-bay-qua-truong.png`, End = `c07-mat-ghe-ve-loang-ngoang.png`, cùng prompt trên

**C07 · Mặt ghế vẽ loằng ngoằng** 🖼️ · **5s** · 0:26–0:31 *(2s đầu là cặp C06→C07 — 3s còn lại zoom chậm trên mặt ghế)*
- Ảnh:
```
close-up of a wooden classroom chair seat covered with funny childish doodle scribbles, tiny cartoon airplanes and hearts drawn in pen, the small cute green dragon mascot Ri from the reference image leaning in shocked at the side. The chair fills most of the frame; behind it a small slice of the classroom with a pastel wall and a colorful poster is visible, drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```

**C08 · "KHÔNG TỒN TẠI?!" + rùng mình** 🎬 · **8s** · 0:31–0:39 *(2 nhịp thoại dùng chung ô này)*
- Ảnh:
```
the small cute green dragon mascot Ri from the reference image screaming in shock with spiky hair standing up, eyes huge, a cute shadow of a baby floating behind him, comic style. The scene takes place inside the bright classroom: wooden desks, a green chalkboard and a sunny window behind him, drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động: `the dragon jumps back scared and shivers with tiny motion shakes, camera static, keep face and colors unchanged.`

**C09 · Bảng định nghĩa LỊCH SỬ** 🖼️ · **6s** · 0:39–0:45 *(chữ đã nướng trong ảnh)*
- Ảnh:
```
a big wooden school board framed with golden trim in the center of the screen, with the Vietnamese sentence "LỊCH SỬ = câu chuyện của quá khứ" written on it in big bold playful rounded chalk-style letters with correct Vietnamese diacritics, "LỊCH SỬ" on the first line larger, "= câu chuyện của quá khứ" on the second line, small sparkles and a tiny book icon at the corner, the small cute green dragon mascot Ri from the reference image pointing at the board proudly from the side. Render the text EXACTLY as written, spelled correctly, no other text anywhere. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```

- 🔁 **C09 là Start của cặp C09→C13 (cắt 2s đầu clip 4s — nằm trong C13, C13 còn 3s):** Start = `c09-bang-dinh-nghia.png`, End = `c13-ri-dem-5-ngon.png`, prompt: `the scene smoothly transitions from the first frame to the last frame, gentle camera move, keep characters unchanged.`

---

## PHÂN CẢNH 2b — BẢN ĐỒ, LƯỢC ĐỒ, BIỂU ĐỒ (3 ô · C10–C12 · 0:45–1:05) 🆕

> Chèn giữa P2 và P3, **20 giây** · thoại `p31–p34` (tổng ~53 chữ — cố ý ngắn). Đánh số theo đúng thứ tự sóng, nên toàn bộ cảnh cũ từ C10 trở đi đã dịch **+3** (xem bảng cuối file).

**C10 · Bản đồ Việt Nam + 4 bước đọc bản đồ** 🖼️ · **11s** · 0:45–0:56 *(chữ nướng trong ảnh — soát kỹ 4 nhãn)*
- Ảnh:
```
a big colorful cartoon map of Vietnam unrolled flat across a wooden classroom desk, the S-shaped country drawn in pastel green and pale yellow with a small red star in the north, tiny landmark icons and a small compass rose printed on it, the map has thick clean outlines and slightly raised edges like a thick paper mat, the small cute green dragon mascot Ri from the reference image standing on the corner of the map and pointing at it proudly with big curious eyes. Above the map floats a big title "ĐỌC BẢN ĐỒ" in bold playful rounded letters with correct Vietnamese diacritics, and four rounded pill labels in one row along the bottom read "1 ĐỌC TÊN", "2 CHÚ GIẢI", "3 CHI TIẾT", "4 GHI CHÚ", all with correct Vietnamese diacritics. Background is a bright pastel classroom wall with a sunny window and a chalkboard edge, drawn completely sharp with the SAME thick clean outlines and saturated pastel palette as the character. Render all the text EXACTLY as written, spelled correctly, no other text. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- 🖼️ **Ảnh tĩnh**: zoom chậm từ mép bản đồ vào giữa; 4 nhãn "1 ĐỌC TÊN → 4 GHI CHÚ" bật lần lượt bằng thẻ chữ CapCut (~1s/nhãn, khớp p32).
**C11 · Biểu đồ cột** 🖼️ · **5s** · 0:56–1:01 *(chữ nướng "BIỂU ĐỒ")*
- Ảnh:
```
a big cartoon bar chart standing on a wooden classroom desk like a cardboard standee, five tall pastel-colored bars of different heights with a small number written on top of each bar, a wide title "BIỂU ĐỒ" in bold playful rounded letters with correct Vietnamese diacritics floating above the bars, the small cute green dragon mascot Ri from the reference image riding a giant wooden ruler and sliding along the tops of the bars with a funny excited face. Bright pastel classroom wall with a sunny window, a small pinboard and a potted plant behind, all drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. Render the text EXACTLY as written, spelled correctly, no other text anywhere. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- 🖼️ **Ảnh tĩnh**: 5 cột cho hiệu ứng *Rise Up* so le để "cột mọc lên" — không cần tạo clip.
**C12 · Gag chỉ tỉnh của em** 🎬 · **4s** · 1:01–1:05 *(hoạt động về nhà — chữ "TỈNH CỦA EM Ở ĐÂU?")*
- Ảnh (dùng làm Start):
```
the small cute green dragon mascot Ri from the reference image standing on a wooden classroom desk next to the big colorful cartoon map of Vietnam, pointing with one claw at a single province on the map that is circled by a thick glowing yellow outline with tiny sparkles, a cartoon camera flash sparkle bursting near the circled province, a rounded sign above reads "TỈNH CỦA EM Ở ĐÂU?" in bold playful rounded letters with correct Vietnamese diacritics. Bright pastel classroom wall, sunny window, a small plant, all drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. Render the text EXACTLY as written, spelled correctly, no other text. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động: `the little dragon taps the glowing province with its claw and looks at the camera, tiny sparkles pop from the outline, camera slow zoom in, keep all text completely unchanged, do not redraw any text.`

---

## PHÂN CẢNH 3 — 5 CỖ MÁY THỜI GIAN (9 ô · C13–C21 · 1:05–2:07)

**C13 · Ri đếm 5 ngón** 🎬 · **5s** · 1:05–1:10
- Ảnh:
```
the small cute chibi green dragon mascot Ri from the reference image stands on the wooden floor of a bright cheerful classroom and raises one SMALL paw up beside its head, pointing with one little claw. Five SMALL glowing cartoon icons float in a neat horizontal row ABOVE the dragon's head: a temple, an ancient pot, a framed photo, an open book, a kind old person. The background is a bright cheerful classroom interior drawn with the SAME thick clean outlines, full detail and saturated pastel palette as the character, and it must be COMPLETELY SHARP: no blur, no haze, no depth-of-field, no fading to white anywhere in the image. Keep the background simple so it stays crisp: wooden school desks with chairs neatly arranged, a green chalkboard on the wall behind with a small chalk drawing of a sun, a big window showing sunny sky, a potted plant in the corner — every element drawn at full sharpness with the same line weight as the character. The paw is tiny and simple with soft rounded cartoon claws, matching the chibi body proportions, NOT a large human hand, fingers not spread wide. The icons are small, evenly spaced in one row, each glowing softly. Render no text, no letters, no numbers anywhere in the image. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động (clip 8s → kéo nhẹ lên 10s ở CapCut): `camera static, fixed shot. EXACTLY five small icons stay in their fixed positions in one row, left to right: temple, pot, photo, book, old person — they never move, never disappear, never change shape, no icon is added or removed. One by one from LEFT to RIGHT each icon glows brighter and then keeps glowing. The dragon only slowly raises its little paw and points from left to right. Nothing else moves. Keep the character and all five icons completely unchanged.`

**C14 · Trạm 1 — DI TÍCH** 🖼️ · **8s** · 1:10–1:18 *(không có Ri — không cần Reference)*
- Ảnh:
```
a fun stack of famous Vietnamese heritage buildings stacked like a tower of cards: a temple on stilts, an ancient pagoda with curved roof, an old citadel gate, standing on a green grassy hill under a bright pastel sky with a few soft clouds, all drawn sharp with thick outlines and saturated pastel colors, NO TEXT, no letters, no words anywhere in the image. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```


**C15 · Gag cạm bẫy "KHÔNG CHẠM"** 🎬 · **7s** · 1:18–1:25
- Ảnh:
```
the small cute green dragon mascot Ri from the reference image reaching toward a temple but suddenly stopped mid-air tangled in thin ropes like a trap, funny surprised face. The scene takes place at ancient temple grounds: an old stone temple gate behind him, green trees and a stone path, drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động: `the dragon stretches its arm then gets pulled back slightly by the ropes, wobbling like elastic, funny bounce, camera static, keep face unchanged.`

**C16 · Trạm 2 — HIỆN VẬT bảo tàng** 🖼️ · **8s** · 1:25–1:33 *(không có Ri — không cần Reference)*
- Ảnh:
```
a glass museum display case glowing softly, inside an ancient bronze drum and stone age tools on a velvet cushion, with a polished wooden museum floor and a warm pastel wall behind the case, everything drawn sharp with the same thick outlines and saturated pastel palette, NO TEXT, no letters, no words anywhere in the image. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```

- 🔁 **C16 là Start của cặp C16→C17 (cắt 2s đầu — nằm trong C17, C17 còn 4s):** Start = `c16-tram-2-hien-vat.png`, End = `c17-gag-can-dao-da.png`, prompt: `the scene smoothly transitions from the first frame to the last frame, gentle camera move, keep characters unchanged.`

**C17 · Gag cắn dao đá** 🎬 · **6s** · 1:33–1:39
- Ảnh:
```
the small cute chibi green dragon mascot Ri from the reference image biting an ancient stone axe, two small teeth falling off with bounce marks, dizzy swirly eyes, comic style. The background is a bright museum display hall drawn with the SAME thick clean outlines, full detail and saturated pastel palette as the character, completely sharp: a glass display case behind him glowing softly with an ancient bronze drum and stone tools on a velvet cushion, polished wooden museum floor, plain warm wall — no blur, no haze, no depth-of-field. Render no text, no letters, no words anywhere in the image. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động: `the teeth pop out and bounce on the floor, the dragon's eyes swirl dizzy, small impact stars, camera static, keep character unchanged.`

**C18 · Trạm 3 — TRANH ẢNH PHIM** 🖼️ · **6s** · 1:39–1:45 *(không có Ri — không cần Reference)*
- Ảnh:
```
a film strip with floating old sepia photographs and a vintage movie camera, photos sliding along the film strip like a slideshow, set on a warm cream background decorated with faint film-strip frames and small sparkles, all drawn sharp, NO TEXT, no letters, no words anywhere in the image. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```

- 🔁 **C18 là Start của cặp C18→C19 (cắt 2s đầu — nằm trong C19, C19 còn 4s):** Start = `c18-tram-3-tranh-anh.png`, End = `c19-tram-4-sach-bao.png`, prompt: `the scene smoothly transitions from the first frame to the last frame, gentle camera move, keep characters unchanged.`

**C19 · Trạm 4 — SÁCH BÁO BÀI HÁT** 🎬 · **6s** · 1:45–1:51
- Ảnh:
```
a giant open book standing like a doorway, small musical notes and tiny songbirds flying out of the pages, newspapers stacked beside. The scene takes place in a cozy library corner: wooden bookshelves full of colorful books and warm light behind, drawn sharp with the SAME thick clean outlines and saturated pastel palette. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- 🔁 **Cặp Start/End C19→C20 (cắt 2s đầu — nằm trong C20, C20 còn 3s):** Start = `c19-tram-4-sach-bao.png`, End = `c20-gag-lan-tron.png`, prompt: `the scene smoothly transitions from the first frame to the last frame, gentle camera move, keep characters unchanged.`

**C20 · Gag lăn tròn ôm trang sách** 🎬 · **5s** · 1:51–1:56
- Ảnh:
```
the small cute green dragon mascot Ri from the reference image hugging a giant loose book page and rolling on the floor giggling, page wrapped around like a blanket. He rolls on the wooden classroom floor with desks and a chalkboard visible behind, drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động: `the dragon rolls in place while hugging the page, giggling with squeezed happy eyes, camera static, keep face unchanged.`

**C21 · Trạm 5 — NGƯỜI KỂ CHUYỆN** 🎬 · **11s** · 1:56–2:07
- Ảnh:
```
the small cute green dragon mascot Ri from the reference image sits cross-legged next to a kind smiling grandmother in traditional clothes telling a story, glowing stars and story bubbles floating around. The scene takes place inside a cozy traditional Vietnamese house at dusk: bamboo walls, a warm glowing lantern and a wooden floor, drawn sharp with the SAME thick clean outlines and saturated pastel palette as the characters. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động: `story bubbles and stars float up around the grandmother and the dragon, the dragon listens nodding excitedly, camera slow zoom in, keep faces and colors unchanged.`

---

## PHÂN CẢNH 4 — DÒNG THỜI GIAN (4 ô)


**C22 · Hai biển TRƯỚC / SAU** 🎬 · **5s** · 2:07–2:12 *(chữ đã nướng trong ảnh)*
- Ảnh:
```
the small cute green dragon mascot Ri from the reference image stands scratching its head between two wooden signposts pointing opposite directions, the left signpost shows the Vietnamese word "TRƯỚC" and the right signpost shows the Vietnamese word "SAU", both in big bold playful letters with correct Vietnamese diacritics, confused funny pose. The scene takes place on a simple bright path under a pastel sky with a few soft clouds, drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. Render both words EXACTLY as written, spelled correctly, no other text anywhere. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động: `the dragon scratches its head then shrugs with both paws up, camera static, keep character unchanged.`

**C23 · Cây cầu thời gian** 🎬 · **5s** · 2:12–2:17
- Ảnh:
```
a long rainbow bridge stretching across the screen marked with small milestone flags, tiny cute clock icons floating above flags, the small cute green dragon mascot Ri from the reference image walking on the bridge. Below and around the bridge is a bright pastel sky with a few rounded clouds and tiny green hills far below, all drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. NO TEXT, no letters, no numbers anywhere in the image. Flat 2D cartoon style, thick clean outlines, pastel colors, wide shot, 16:9
```
- Chuyển động: `the dragon walks forward along the bridge, flags flutter, camera slowly pulls back showing the bridge getting longer, keep character unchanged.`

**C24 · Khối 100 năm → THẾ KỈ** 🎬 · **8s** · 2:17–2:25 *(chữ đã nướng trong ảnh)*
- Ảnh:
```
a big block made of many small glowing cubes labeled "100 NĂM" merging into one giant golden block labeled "1 THẾ KỈ", both Vietnamese labels in big bold playful letters with correct Vietnamese diacritics, the small cute green dragon mascot Ri from the reference image pushing the cubes together with effort. The scene takes place on a bright pastel background with soft sparkles and a few small clouds, drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. Render both labels EXACTLY as written, spelled correctly, no other text anywhere. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động: `the small cubes slide together and merge into one big golden block with a soft pop, the dragon celebrates with arms up, camera static, keep character unchanged.`

**C25 · Đồng hồ đếm ngược mini-game** 🖼️ · **19s** · 2:25–2:44 *(không có Ri — không cần Reference; chữ số nướng trong ảnh)*
- Ảnh:
```
a big round countdown clock with a colorful playful frame showing the big bold number "1945" on its face and a large question mark beside it, stars around, on a bright pastel orange background with radiating sunburst stripes like a game show, all drawn completely sharp, numbers rendered exactly as written, no other text. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```

---

## PHÂN CẢNH 5 — GHI NHỚ & KẾT (3 ô + tái dùng)

**C26 · Ba viên ngọc ghi nhớ** 🎬 · **13s** · 2:44–2:57 *(NGỌC TRỐNG CHỮ — chữ chèn bằng CapCut khi dựng, theo nhịp thoại từng viên)*
- Ảnh:
```
three big glossy empty gems falling and bouncing like rubber balls in front of the small cute chibi green dragon mascot Ri from the reference image catching them, sparkles around: a green gem on the left, a blue gem in the middle, a gold gem on the right. The gems are plain and glossy with NO text, no letters, no words, no engravings anywhere on them. The scene takes place inside the bright classroom with desks and a chalkboard behind, drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. Render no text, no letters, no numbers anywhere in the image. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động (clip 4s; 9 giây còn lại giữ khung + chèn chữ ở CapCut): `camera locked, no zoom, no pan. The scene stays almost identical to the first frame. The three gems DO NOT rotate, DO NOT flip, DO NOT turn — they stay facing the camera exactly like the first frame, only bouncing a tiny amount in place. All engraved text on the three gems must remain EXACTLY as in the first frame: same words, same letters, same Vietnamese diacritics, fully legible and unchanged — treat the text like a printed sticker that cannot be redrawn. EXACTLY three gems, never merge, never disappear, none added. One by one from LEFT to RIGHT each gem LIGHTS UP BRIGHTLY with a strong sparkling glow, small light rays and twinkling stars burst around it, then it keeps glowing brightly. The dragon barely moves, only small head nods. Nothing else changes except the glow.`
- ✍️ **Chèn bằng CapCut lúc dựng** (hiện từng viên theo lời thoại):
  1. Ngọc xanh lá (trái): **"Lịch sử là câu chuyện của quá khứ"**
  2. Ngọc xanh dương (giữa): **"Di tích – Hiện vật – Tranh ảnh – Sách báo – Người kể"**
  3. Ngọc vàng (phải): **"100 năm = 1 thế kỉ"**

**C27 · Đền Hùng hiện lên** 🎬 · **8s** · 2:57–3:05 *(không có Ri — không cần Reference)*
- Ảnh:
```
an ancient Vietnamese temple on a green hill slowly appearing through soft glowing rays of light, mysterious and majestic mood, silhouettes of mountains behind, NO TEXT, no letters, no words anywhere in the image. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- 🎬 **C27 dùng `c27-c28.mp4` (5s) + giữ khung cuối 3s = 8s** — khung cuối clip trùng khung đầu `c28` nên **C28 nối cắt cứng**, không cần cặp riêng.

**C28 · Ri bay đi — kết** 🎬 · **11s** · 3:05–3:16 *(tái dùng mọi tập)*
- Ảnh:
```
the small cute green dragon mascot Ri from the reference image waves goodbye and flies away into a rich pastel sunset sky with layered pink-orange clouds and a few small stars, leaving a heart-shaped smoke trail, all drawn sharp with the SAME thick clean outlines and saturated pastel palette as the character. The reference image is a character turnaround sheet showing the SAME single character in multiple views, not different characters — use only ONE view of this character, appearing ONLY ONCE in the scene. Flat 2D cartoon style, thick clean outlines, pastel colors, 16:9
```
- Chuyển động: `the dragon flies away into the sky waving one paw, the heart smoke trail expands gently, camera static, keep character unchanged.`

---

## 🔁 CHUYỂN CẢNH — 8 CẶP (C01→C02 = 4s, còn lại 2s)

Chuyển cảnh **có tốn thời gian trên sóng**, và 196s đã tính sẵn phần đó: **16s chuyển cảnh nằm trong tổng**, không cộng thêm giây nào.

| Cặp nối | Trên sóng | Nằm trong | Cảnh đích còn lại |
|---|:---:|---|---|
| C01→C02 | 4s | trọn trong 5s của C01 | C02 đủ 5s |
| C05→C06 | 2s | đầu C06 | C06 còn 6s |
| C06→C07 | 2s | đầu C07 | C07 còn 3s |
| C09→C13 | 2s | đầu C13 | C13 còn 3s |
| C16→C17 | 2s | đầu C17 | C17 còn 4s |
| C18→C19 | 2s | đầu C19 | C19 còn 4s |
| C19→C20 | 2s | đầu C20 | C20 còn 3s |
| C27→C28 | 0s | cắt cứng — `c27-c28.mp4` kết đúng khung đầu `c28` | C28 đủ 11s |

- **Các ranh giới còn lại cắt cứng 0s** (C02→C03, C03→C04, C04→C05, C07→C08, C08→C09, C13→C14, C14→C15, C15→C16, C17→C18, C20→C21, C21→C22, C22→C23, C23→C24, C24→C25, C25→C26, C26→C27) — cắt thẳng, không mất giây, không cần hiệu ứng.
- Cặp nối là **clip 4s có sẵn, chỉ cắt 2s** ở đầu cảnh đích (không thoại): hình tan dần từ khung đầu sang khung cuối, dùng đúng 2 ảnh có sẵn (không tạo ảnh mới).
- Khi dựng: đặt cặp nối ở **đầu cảnh đích** (riêng C01→C02 đặt ở C01), rồi canh phần nội dung còn lại theo bảng trên.
- Muốn tan chậm hơn ở chỗ khác? Rút từ chính cảnh đó, **đừng nới tổng** — giữ đúng 196s (3:16).

---

## 🔄 CHẾ ĐỘ START FRAME → END FRAME: CHỈ CẦN TẠO MỘT LOẠT ẢNH?

Raphael có chế độ đưa vào **2 ảnh (khung đầu – khung cuối)** và AI tự sinh chuyển động ở giữa. Với chế độ này, bạn có thể **chỉ tạo loạt ảnh rồi ghép chuỗi** — không cần tạo từng clip riêng:

**Cách làm:**
1. Tạo loạt ảnh C01→C28 như trên (bước tab Image không đổi).
2. Ở tab Video, chọn chế độ **Start/End Frame**: Start = ảnh cảnh này, End = ảnh cảnh kế tiếp.
3. Ghép chuỗi: **ảnh cuối của clip này = ảnh đầu của clip kế** → các cảnh tự nối mượt.

**⚠️ Ba điểm hạn chế phải biết trước khi chọn cách này:**
| Hạn chế | Ảnh hưởng | Giải pháp |
|---|---|---|
| AI **tự nội suy** chuyển động giữa 2 khung | Ri có thể "méo mặt", biến dạng giữa chừng | Chỉ dùng cho cảnh KHÔNG thoại / chuyển cảnh |
| **Độ dài clip do AI quyết** | Khó khớp nhịp giọng đọc đã thu | Cảnh có thoại → dùng Image-to-Video 1 ảnh |
| Tốn gấp đôi ảnh cho 1 clip | 20 cảnh động → ~30–35 ảnh | Tái dùng ảnh cuối làm ảnh đầu của cảnh kế |

**→ Khuyến nghị HYBRID cho tập 0:**
- 🎬 Cảnh **Ri diễn thoại / gag** (C02, C03, C04, C08, C13, C15, C17, C19–C21, C23, C26) → **Image-to-Video 1 ảnh** (prompt chuyển động ở trên — vì chuyển động phải khớp lời đọc)
- 🔄 Cảnh **chuyển cảnh / không thoại** (**8 cặp**: C01→C02, C05→C06, C06→C07, C09→C13, C16→C17, C18→C19, C19→C20, C27→C28) → **Start/End Frame** bằng 2 ảnh có sẵn
- 🖼️ 8 ô tĩnh (C07, C09, C10, C11, C14, C16, C18, C25) dùng ảnh tĩnh + zoom khi dựng

---

## ⏱️ BẢNG THỜI LƯỢNG 28 CẢNH (tổng 3:16 = 196s · bản D01)

> ✅ Khớp `timeline-dung.md` (28 khối) — bản D01 đã tính lại toàn bộ từ thoại thật. Ghi chú ở cột cuối là **chỗ ghép cặp Start/End** (2s, trừ C01→C02 là 4s) — phần đó đã nằm trong thời lượng cảnh, không cộng thêm.

| # | Cảnh | Trên sóng | Vào → Ra | Hình | Ghi chú |
|---:|---|:---:|:---:|:---:|---|
| C01 | Logo mở đầu | **5s** | 0:00 → 0:05 | 🎬 clip | 4s cặp C01→C02 + 1s giữ logo |
| C02 | Ri trong lớp trống | **5s** | 0:05 → 0:10 | 🎬 clip | — |
| C03 | Bóng bay chữ "HÔM QUA" | **3s** | 0:10 → 0:13 | 🎬 clip | — |
| C04 | Chân chạy thành bánh xe | **2s** | 0:13 → 0:15 | 🎬 clip | cắt 2s đầu c04 |
| C05 | Cỗ máy thời gian khởi động | **3s** | 0:15 → 0:18 | 🎬 clip | 3s riêng (cặp nối nằm ở đầu C06) |
| C06 | Ri bay qua trường học | **8s** | 0:18 → 0:26 | 🎬 clip | 2s cặp C05→C06 + 6s bay |
| C07 | Mặt ghế vẽ loằng ngoằng | **5s** | 0:26 → 0:31 | 🖼️ tĩnh | zoom chậm |
| C08 | "KHÔNG TỒN TẠI?!" + rùng mình | **8s** | 0:31 → 0:39 | 🎬 clip | p06 + p07 chung ô |
| C09 | Bảng định nghĩa LỊCH SỬ | **6s** | 0:39 → 0:45 | 🖼️ tĩnh | 4s tĩnh + 2s cặp C09→C13 |
| C10 | Bản đồ VN + 4 bước đọc bản đồ | **11s** | 0:45 → 0:56 | 🖼️ tĩnh | 🆕 2b — zoom từ mép vào giữa |
| C11 | Biểu đồ cột | **5s** | 0:56 → 1:01 | 🖼️ tĩnh | 🆕 2b — cột mọc bằng CapCut |
| C12 | Gag chỉ tỉnh của em | **4s** | 1:01 → 1:05 | 🎬 clip | 🆕 2b — hoạt động về nhà |
| C13 | Ri đếm 5 ngón | **5s** | 1:05 → 1:10 | 🎬 clip | — |
| C14 | Trạm 1 — DI TÍCH | **8s** | 1:10 → 1:18 | 🖼️ tĩnh | zoom tháp di tích |
| C15 | Gag cạm bẫy "KHÔNG CHẠM" | **7s** | 1:18 → 1:25 | 🎬 clip | tạo clip 7s cho khớp p11 |
| C16 | Trạm 2 — HIỆN VẬT bảo tàng | **8s** | 1:25 → 1:33 | 🖼️ tĩnh | — |
| C17 | Gag cắn dao đá | **6s** | 1:33 → 1:39 | 🎬 clip | 2s cặp C16→C17 + 4s gag |
| C18 | Trạm 3 — TRANH ẢNH PHIM | **6s** | 1:39 → 1:45 | 🖼️ tĩnh | — |
| C19 | Trạm 4 — SÁCH BÁO BÀI HÁT | **6s** | 1:45 → 1:51 | 🎬 clip | 2s cặp C18→C19 + 4s ảnh c19 |
| C20 | Gag lăn tròn ôm trang sách | **5s** | 1:51 → 1:56 | 🎬 clip | 2s cặp C19→C20 + 3s gag |
| C21 | Trạm 5 — NGƯỜI KỂ CHUYỆN | **11s** | 1:56 → 2:07 | 🎬 clip | c21 8s + 3s thẻ 5 từ (p18) |
| C22 | Hai biển TRƯỚC / SAU | **5s** | 2:07 → 2:12 | 🎬 clip | — |
| C23 | Cây cầu thời gian | **5s** | 2:12 → 2:17 | 🎬 clip | — |
| C24 | Khối 100 năm → THẾ KỈ | **8s** | 2:17 → 2:25 | 🎬 clip | làm đủ 8s |
| C25 | Đồng hồ đếm ngược mini-game | **19s** | 2:25 → 2:44 | 🖼️ tĩnh | có thẻ "3…2…1" + "CHÍNH XÁC!" |
| C26 | Ba viên ngọc ghi nhớ | **13s** | 2:44 → 2:57 | 🎬 clip | 5s ngọc rơi + 8s 3 thẻ ngọc |
| C27 | Đền Hùng hiện lên | **8s** | 2:57 → 3:05 | 🎬 clip | 5s cặp C27→C28 + 3s giữ |
| C28 | Ri bay đi — kết | **11s** | 3:05 → 3:16 | 🎬 clip | c28 8,2s + 3s giữ logo đóng |

**Cộng:** 28 cảnh = **196s = 3:16** — trong đó PHÂN CẢNH 2b (C10–C12) chiếm 20s (0:45–1:05).

---

## 📊 TỔNG KẾT
| | Số ô | Ghi chú |
|---|:---:|---|
| 🖼️ Ảnh tĩnh (không cần video) | 8 | C07, C09, C10, C11, C14, C16, C18, C25 |
| 🎬 Clip động | 20 | gom thành **19 file** (xem `09-todo-can-sua.md` bước C) |
| 🆕 Cảnh thêm theo D01 | 3 | C10–C12 · phân cảnh 2b · 20s |
| Tái dùng mọi tập | C01, C28 | + `ri-sheet.png` làm Reference |
| Chữ nướng trong ảnh | C01, C03, C09, C22, C24, C25, C26, **C10, C11, C12** | ⚠️ SOÁT CHÍNH TẢ từng chữ tiếng Việt, sai → regenerate |
| ⏱️ Tổng thời lượng | **3:16 (196s)** | khớp `timeline-dung.md` |
| 🔇 Tiếng do model sinh | mọi clip | **Detach Audio + Delete** ở CapCut — lời thoại do TTS thu |
| 🔁 Cặp chuyển cảnh | 8 | 4s/cặp, đã nằm trong thời lượng cảnh |

## ✅ VIỆC CẦN LÀM TRƯỚC KHI DÁN PROMPT
1. Đổi tỉ lệ **16:9** ngay từ đầu
2. Tải `ri-sheet.png` (trong `tai-nguyen-chung/nhan-vat/`) vào ô **"+ Reference"** cho mọi ô có Ri
3. Làm theo thứ tự C01→C28, tải file về ngay và đặt tên `cXX-ten.png` / `cXX-ten.mp4` vào `bai-1-lop-4/tu-lieu/anh|clip/`