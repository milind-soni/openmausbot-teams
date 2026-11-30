---
name: reel-remake-v2v
description: Dựng video dọc 9:16 (1080x1920) từ voiceover tiếng Anh (~1 phút) và kịch bản remake theo phong cách hoạt hình 2D stickman cartoon sitcom của reel-remake, kết hợp phụ đề Loại 1 word-by-word font Bangers 120, chuyển cảnh cắt cứng + tối đa 1–2 xfade chuẩn voice-to-video (hỗ trợ hblur), render 1 pass và kiểm duyệt QC PASS.
---

# Reel Remake V2V — Siêu Clone Video Dọc 9:16

Hợp nhất 2 quy trình **`reel-remake`** (phong cách hình ảnh hoạt hình 2D stickman cartoon sitcom, giữ nhân vật/bối cảnh nhất quán, tuyệt đối không dùng tiếng gốc AI) và **`voice-to-video`** (pipeline 1-pass `ffmpeg`, chia cảnh 4–8 giây khớp ranh giới khối lời, phụ đề Loại 1 word-by-word font Bangers 120, chuyển cảnh chuẩn có bù mốc lời, kiểm duyệt QC tự động).

Thứ tự bắt buộc: **Nhận voiceover + kịch bản → Prep & chép lời/cắt quảng cáo → Chia cảnh & viết prompt stickman sitcom → Sinh cảnh song song & kiểm 1 contact sheet → Render 1 pass + cháy phụ đề Loại 1 → QC PASS & bàn giao `.mp4` + `.srt`.**

## Tiết kiệm token (bắt buộc)

- Đọc `SKILL.md` 1 lần khi mở đầu việc/lô; không đọc lại ở các lượt nối tiếp.
- Đọc `BATCH.md` 1 lần cho cả lô; đọc `phrases.json` đúng 1 lần cho mỗi video; `whisper.json` chỉ mở khi cần đối chiếu cụm lỗi.
- Không liệt kê lại thư mục khi đã biết đường dẫn; kiểm cảnh chỉ nhìn **1 contact sheet** (`scenes_check/sheet.png`), kiểm thành phẩm chỉ nhìn **1 contact sheet QC** (`final_check/`); tin kết quả `qc.py` PASS; không mang ảnh/ghi chú video trước sang video sau.

## Quy tắc cứng

1. **Phong cách hình ảnh mặc định (`reel-remake`):**
   - Hoạt hình **2D stickman cartoon sitcom**: nét đen đậm sắc nét, màu phẳng có cel shading nhẹ (`Light-hearted family-friendly 2D stickman cartoon sitcom. Clean bold black outlines, flat colors with soft cel shading.`), khung hình dọc **9:16**.
   - Nếu lệnh giao việc có chỉ định phong cách riêng khác mặc định, dùng nguyên văn phong cách của lệnh đó cho đúng video/lô đó.
   - **Cấm tuyệt đối trên hình ảnh:** mọi chữ, chữ cái, số, biển hiệu, áp phích, phụ đề tự sinh, bong bóng thoại, logo, watermark; cấm photorealism hoặc 3D CGI; cấm thừa chi/nhân đôi nhân vật; cấm cảnh tay vẽ/nét phác thảo xuất hiện dần (mọi thứ phải hoàn thiện và chuyển động thời gian thực ngay từ khung đầu).
   - **Nhất quán nhân vật & bối cảnh:** Lặp lại **đầy đủ** mô tả ngoại hình nhân vật chính, nhân vật phụ và không gian bối cảnh trong **mọi prompt cảnh** (không trông chờ mô hình tự nhớ từ cảnh trước). Nếu người dùng cung cấp ảnh tham chiếu nhân vật hoặc bảng đổi vai, gắn và giữ nguyên đặc điểm nhận diện xuyên suốt mọi cảnh.
   - **Từ cấm dễ bị bộ lọc chính sách chặn:** TUYỆT ĐỐI KHÔNG dùng `shout`, `scold`, `angry vein`, `ruler thrust`, `slap`. Thay bằng `annoyed`, `frowning`, `exasperated`, `comic steam puff`, `sweat drop`, `wide-eyed shocked`.
2. **Âm thanh (Voiceover):**
   - **TUYỆT ĐỐI KHÔNG giữ giọng nói gốc từ clip AI sinh ra.** Mọi clip cảnh đều bị tách bỏ tiếng (`-an`), chỉ giữ duy nhất file voiceover tiếng Anh sạch đã kiểm định.
   - Không thêm nhạc nền trừ khi lệnh giao việc đính kèm file nhạc hoặc yêu cầu rõ.
   - Nếu phát hiện quảng cáo/credit bên thứ ba ở đầu/giữa/cuối file audio: tự cắt trước khi chia cảnh/tăng tốc; nếu cắt giữa file thì dịch lại toàn bộ mốc thời gian phía sau.
3. **Phụ đề mặc định — Loại 1 (`voice-to-video`):**
   - **Loại 1 (mặc định cho Siêu clone):** từng chữ một (**word-by-word**), font **Bangers** cỡ **120** (`fonts/Bangers-Regular.ttf`), đứng thẳng, viết hoa toàn bộ, bỏ mọi dấu câu, chuẩn hóa NFC, chữ trắng viền đen **9**, căn giữa dưới `MarginV 405` trên khung 1080x1920. Xuất đồng thời `.ass` (cháy cứng) và `.srt` rời.
   - Chỉ dùng Loại 2 (`Baloo 2 ExtraBold 78`, cụm tối đa 6 chữ, chữ đang đọc hồng `#FF57C5`, `MarginV 390`) khi người dùng hoặc lệnh giao việc yêu cầu rõ `--type 2`.
4. **Chuyển cảnh (`voice-to-video` + whip-pan `reel-remake`):**
   - Mặc định ghi `"transition": "cut"` ở mọi ranh giới cảnh (cắt cứng chính xác tại ranh giới khối lời; hai cảnh match-cut cũng là `cut`).
   - Chỉ dùng `xfade` ở **tối đa 1–2 điểm chuyển mềm** trong toàn bộ video, chọn từ menu đã hỗ trợ trong `scripts/render.py`: `fadeblack` (0.15s), `dissolve` (0.25s), `wipeleft` (0.20s), `circleopen` (0.30s), `slideleft` (0.25s), `radial` (0.30s), `fadewhite` (0.12s), hoặc `hblur` (0.30s cho whip-pan / chuyển ngày kiểu `reel-remake`). Không lặp 1 kiểu quá 2 lần liền. `render.py` tự bù thời lượng để mốc cảnh khớp tuyệt đối mốc lời.
5. **Thông số kỹ thuật xuất file:**
   - Chuẩn hóa từng cảnh: `720x1280`, `30fps`, `yuv420p`, không âm thanh.
   - Thành phẩm cuối: **`1080x1920`**, `30fps`, `libx264 crf 17`, upscale `lanczos` ngay trước khi cháy phụ đề, AAC `160k`, `+faststart`.
   - Tốc độ mặc định `--speed 1.10` (áp đồng thời `setpts` + `atempo`), hoặc `--speed 1.00` nếu lệnh giao việc chỉ định giữ nguyên nhịp gốc 1 phút.
   - Đóng băng khung cuối `0.4s` kèm tiếng im lặng, cộng sau khi chia tốc độ. Thời lượng cuối = `nội dung / speed + 0.4s`, sai số tối đa `0.1s`.

## Bước 1 — Nhận việc & chuẩn bị môi trường

- Chạy `scripts/check_env.py` ở dự án đầu tiên trên máy hoặc sau khi môi trường thay đổi. Nếu thiếu gói Python, tạo 1 venv dùng chung tại `~/workspace/.venvs/voice-to-video` và cài từ `requirements.txt` cạnh skill (không tạo venv riêng mỗi video).
- Tạo thư mục dự án `~/workspace/video_edit<N>_<slug>` (N tăng dần không trùng). Toàn bộ file trung gian nằm trong thư mục này.
- Nếu làm lô (từ 2 voiceover trở lên hoặc ghi rõ lô): tạo `BATCH.md` ngay từ đầu và prep toàn bộ file trong 1 lượt.

## Bước 2 — Chép lời, căn mốc từ & kiểm tra sạch tiếng

- Chạy 1 lệnh bằng Python của venv dùng chung:
  `scripts/build_one.py prep <voice_file> <thư_mục_dự_án>`
  Script tự chuyển `voice16k.wav`, chạy STT cụm lời (`phrases_raw.json`) và Whisper mốc từng từ (`whisper.json`), in tóm tắt gọn (thời lượng, số cụm/từ, 2 cụm cuối).
- **Kịch bản gốc từ Scribe/người dùng là chuẩn nội dung & phụ đề:** Dùng văn bản kịch bản chuẩn để ghi đè phần chữ vào `phrases.json`, chỉ lấy mốc thời gian từ bản chép lời và kiểm tra xem có quảng cáo/credit sót không. Cụm `"ok": false` hoặc rỗng phải xử lý triệt để, không để lọt lỗi vào phụ đề.
- Nếu cần cắt quảng cáo cuối/đầu/giữa file, cắt audio ra `content.wav` và cập nhật mốc thời gian trong `phrases.json`. Thời lượng `content.wav` là mốc chuẩn cho mọi bước sau.

## Bước 3 — Chia cảnh & viết prompt chuẩn `reel-remake` + `voice-to-video`

- Chia cảnh theo đoạn ý của kịch bản/voiceover trong `phrases.json`:
  - Ranh giới cảnh luôn trùng ranh giới khối lời hoặc ranh giới câu; không cắt bỏ hay tóm tắt lời.
  - Nhịp chuẩn: **4–8 giây/cảnh**. Video ~1 phút (~55–65s) chia **8–10 cảnh**; video 30–40s chia 5–7 cảnh; dưới 30s chia 4–5 cảnh. Không kéo 1 cảnh quá 8s chỉ để giảm số cảnh; không cắt vụn dưới 4s khi ý chưa hết.
  - Cảnh nào chuyển động bị chậm có thể tăng tốc riêng bằng `"speed": 1.25` đến `1.5` trong `scenes.json` (vẫn khớp đúng slot lời).
- Ghi cấu trúc cảnh vào `scenes.json`:
  ```json
  [
    {"file": "scenes/s01.mp4", "duration": 5.80, "transition": "cut"},
    {"file": "scenes/s02.mp4", "duration": 6.20, "transition": "hblur", "transition_duration": 0.30}
  ]
  ```
- **Cấu trúc bắt buộc của mỗi prompt sinh cảnh (viết bằng tiếng Anh):**
  1. Phong cách: `"Light-hearted family-friendly 2D stickman cartoon sitcom. Clean bold black outlines, flat colors with soft cel shading."` (hoặc nguyên văn phong cách lệnh giao việc).
  2. Khung hình & cỡ cảnh: `"9:16 vertical"`, mở đầu bằng **cận cảnh (close-up hook)**, các cảnh sau luân phiên **toàn cảnh sitcom (wide sitcom shot) / trung cảnh (medium) / cận cảnh biểu cảm (close-up)**; cảnh kết có biểu cảm chốt/hành động kết rõ ràng.
  3. Bối cảnh & nhân vật đầy đủ (lặp nguyên vẹn trong mọi cảnh để không lệch tạo hình).
  4. 1–2 câu tiếng Anh mô tả hành động/biểu cảm thời gian thực ngay từ khung đầu (không dùng từ bị cấm chính sách).
  5. Câu cấm chữ/lỗi hình: `"Avoid: any visible words, letters, numbers, signs, banners, posters, captions, subtitles, speech bubbles, logos or watermarks; photorealism or 3D CGI; extra limbs; duplicated characters; hand-drawing or sketch-in-progress."`
  6. Câu khóa máy nguyên văn (không sửa):
     `"locked-off static camera, absolutely no zoom in, no zoom out, no pan, no tilt, no camera movement at all; the subject stays at a constant scale from the first frame to the last frame, fully inside the frame with safe margins on all sides"`

## Bước 4 — Sinh cảnh song song & kiểm cảnh qua 1 contact sheet

- Gọi `media.generate_video` song song theo khối (tối đa **6 video AI mỗi lượt**). Video 8–10 cảnh sinh thành 2 lượt liên tiếp, không dừng ngang giữa chừng.
- Kiểm tra toàn bộ cảnh bằng đúng **1 ảnh contact sheet**:
  `scripts/build_one.py sheet <thư_mục_dự_án>` → xem `scenes_check/sheet.png` (3 khung đầu/giữa/cuối mỗi cảnh).
- Tiêu chí duyệt cảnh:
  - Đúng phong cách stickman sitcom, đúng nhân vật, đúng bối cảnh, không dính chữ giả.
  - Zoom/lia rất nhẹ mà chủ thể vẫn nằm gọn trong khung, lệch tỉ lệ không quá ~20% → dùng luôn.
  - **Lỗi nặng** (cắt mất chủ thể, lệch quá ~20%, sai nhân vật, sai hành động, bị bộ lọc từ chối): **đổi hẳn ý tưởng cảnh mới** (bố cục đơn giản hơn, tránh yếu tố nhạy cảm) rồi sinh lại đúng cảnh đó. **TUYỆT ĐỐI KHÔNG tự gộp cảnh lỗi vào cảnh kề rồi kéo đứng hình cho xong.**
  - Chỉ dính chữ giả nhỏ ở góc/nền: che bằng `drawbox` đúng màu nền (đo tọa độ chính xác bằng ảnh crop, kiểm lại 3 khung).

## Bước 5 — Render 1 pass (phụ đề Loại 1 + chuyển cảnh + encode chuẩn)

- Chạy đúng 1 lệnh duy nhất:
  `scripts/build_one.py build <thư_mục_dự_án> --type 1 --out <ten_khong_dau>.mp4 --speed 1.1 --deliver default --title "<Tiêu đề có dấu>" --credit "<không quảng cáo / đã cắt tại Xs>" --tail 1`
  *(Đổi `--speed 1.0` nếu lệnh giao việc yêu cầu giữ nguyên tốc độ gốc).*
- Script tự thực hiện trọn chuỗi: `word_subs.py` (xuất `.ass` + `.srt` font Bangers 120, MarginV 405, viền đen 9) → `render.py` (chuẩn hóa 720x1280 30fps, nối cảnh `cut`/`xfade`/`hblur` bù mốc lời, áp tốc độ, đóng băng khung cuối 0.4s, upscale `lanczos` 1080x1920, cháy phụ đề, encode 1 pass `crf 17`) → `qc.py` → chép `<ten_khong_dau>.mp4` + `<ten_khong_dau>.srt` vào thư mục giao hàng → ghi `notes.md` → in 1 dòng `tail text` để đối chiếu đuôi audio.
- Không chạy rời từng bước thủ công và không tự viết lại chuỗi `ffmpeg` dài dòng.

## Bước 6 — Kiểm duyệt QC PASS & bàn giao

- Chỉ bàn giao khi `qc.py` báo **PASS** cả 3 mục: `duration` (lệch ≤ 0.1s), `size` (`1080x1920`), `streams` (1 video + 1 audio).
- Xem đúng **1 ảnh contact sheet QC** trong `final_check/` để xác nhận: thứ tự cảnh đúng, nhân vật nhất quán, phụ đề Loại 1 hiển thị đúng từng chữ font Bangers sắc nét, không đè hỏng bố cục.
- Đối chiếu dòng `tail text` khớp câu kết kịch bản, không sót quảng cáo/credit.
- Đặt tên file ngắn gọn, chữ thường, không dấu, nối gạch dưới (`<tieu_de>.mp4` và `<tieu_de>.srt`).
- Bàn giao gọn bằng tiếng Việt:
  - 1 dòng mô tả ngắn gọn + đính kèm `<tieu_de>.mp4` (và `.srt` đi kèm).
  - Nếu làm lô: cập nhật `BATCH.md` sau mỗi video, tự nối sang video tiếp theo ngay (lệnh nối ngắn ghi rõ *"Bạn được sinh tối đa 6 video AI trong lượt này"* và *"Đọc BATCH.md trong thư mục dự án, làm theo skill reel-remake-v2v"*); video lỗi đẩy xuống cuối lô để đổi ý tưởng cảnh và dựng cho đủ.

## Môi trường chạy trên AI Muse

- Không cần connector bên ngoài để dựng video: mọi bước chạy trực tiếp bằng `media.generate_video`, `muse.exec` với `ffmpeg`, Python venv dùng chung và các script có sẵn trong thư mục `scripts/` + `fonts/` đi kèm gói skill này.
