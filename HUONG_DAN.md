# Sổ Tay Lệnh, Cách Dùng & Tái Sử Dụng Bộ Khung Roleplay

Lưu file này cùng file nén `roleplay-engine-starter.zip` làm **bộ khung gốc sạch**. Mỗi khi muốn mở một bộ truyện mới (nhân vật khác, cốt truyện tự nghĩ, hoặc một bộ anime khác), bạn chỉ cần giải nén ra thư mục mới là có ngay toàn bộ hệ thống.

---

## 1. `[setup]` Hoạt Động Như Thế Nào? (Dán Nguyên Wiki Cũng Được!)
Bạn **không cần tự ngồi lọc hay tự copy vào từng file**. Sau khi mở thư mục truyện mới làm Workspace, bạn chỉ cần gõ **`[setup]`** rồi ném thẳng vào khung chat bất kỳ thứ gì bạn có:
- **Dán nguyên trang Wiki / Fandom dài ngoằng** (tiếng Việt hay tiếng Anh đều được, kể cả dán nhiều bài Wiki nối tiếp nhau).
- **Kéo thả file `.txt` / `.md` / `.pdf`** chứa lore hoặc hồ sơ nhân vật.
- **Viết tóm tắt tự do** (tên anime + mốc thời gian + chỉnh sửa AU riêng của bạn).

**AI sẽ tự động làm sạch và phân bổ 100% không sót ý:**
1. **Lọc bỏ rác ngoài truyện trên Wiki** (diễn viên lồng tiếng, số chú thích `[1][2]`, ngày phát hành chương truyện, menu trang web...), nhưng **giữ nguyên vẹn 100% chi tiết trong truyện** (tính cách, ngoại hình, chiêu thức, điểm yếu, bí mật, mối quan hệ, vật phẩm, địa điểm).
2. **Tách chống spoil theo mốc thời gian:** Nếu bạn ghi rõ mốc bắt đầu (ví dụ *"bắt đầu trước Arc Tàu Vô Tận"*), các sự kiện tương lai trong Wiki sẽ được đánh dấu tách riêng thành `[Chưa xảy ra tại mốc bắt đầu]` để nhân vật không tự spoil tương lai.
3. **Chia chuẩn vào đúng từng file:** `world_build.md`, `char_main.md`, `user.md`, tạo file riêng cho **từng NPC** (`database/npcs/<ten>.md` + `index.md`), đồng thời khởi tạo `memory/timeline.md`, `current_scene.md`, `relationships.md`, `memory/npcs/<ten>.md`.
4. **Rà soát đối chiếu lại 1 lượt** để chắc chắn không bỏ sót chi tiết nào rồi báo cho bạn kiểm tra trước khi vào cảnh 1.

---

## 2. Danh Sách Đầy Đủ Các Lệnh & Cú Pháp

### A. Lệnh Khởi Tạo, Mở Rộng & Thêm Luật Bổ Sung
| Lệnh | Tác dụng | Mẫu dùng nhanh |
| :--- | :--- | :--- |
| `[setup]` hoặc `[khởi tạo]` | Ném nguyên bài Wiki / file lore / thông tin thế giới & nhân vật vào → AI tự lọc rác ngoài truyện, tích hợp **đầy đủ 100% không sót ý** vào đúng từng file `database/` và `memory/`. | `[setup]` *(xuống dòng rồi dán nguyên bài Wiki hoặc thông tin)* |
| `[thêm]` hoặc `[add]` | Thêm NPC mới, địa điểm mới, chiêu thức hoặc dán thêm bài Wiki của nhân vật phụ **khi truyện đang chạy** mà không ghi đè ký ức cũ. | `[thêm]` *(dán trang Wiki của NPC mới)* |
| `[luật]` / `[prompt]` / `[hệ thống]` | Thêm **prompt quy định riêng** cho bộ truyện vào `database/auxiliary_rules.md` (VD: Hệ thống xuyên không, bảng chỉ số HP/MP/Skill, cơ chế tung xúc xắc, luật văn phong riêng). **Nếu xung đột với `GEMINI.md` hoặc luật cũ → AI BẮT BUỘC dừng lại và hỏi bạn ngay lập tức trước khi ghi!** | `[luật] Thêm Hệ Thống Xuyên Không có bảng chỉ số nhiệm vụ và điểm kinh nghiệm...` |

### B. Lệnh Trong Lúc Chơi & Lưu Ký Ức
| Lệnh / Cú pháp | Tác dụng | Ví dụ |
| :--- | :--- | :--- |
| `[save]` hoặc `((save))` | Lưu toàn bộ checkpoint ngay lập tức (thời gian, cảnh dừng, quan hệ, nhật ký, sự kiện riêng từng NPC). | `[save]` |
| `[check]` hoặc `[đối chiếu]` | Ép AI đọc lại hồ sơ gốc (`char_main.md`, `relationships.md`, `timeline.md`, `style_anchors.md`) để sửa ngay mọi lỗi OOC, trượt xưng hô hoặc nhớ nhầm chi tiết. *(Cũng tự động kích hoạt khi bạn phàn nàn/bắt lỗi, khi qua ngày mới/Time Skip, hoặc khi NPC vắng mặt lâu quay lại cảnh).* | `[check]` |
| `[sync]` hoặc `[bắt nhịp]` | **Tạm thời (không ghi file):** Dùng ngay sau khi bạn đổi model (VD: Claude → Carbon). Gõ riêng hoặc gắn ngay đầu lượt tiếp theo — AI lặng lẽ cảm nhận tự nhiên vài lượt gần nhất rồi viết tiếp hồn nhiên, liền mạch mà không gò bó khuôn mẫu. | `[sync]` *(xuống dòng rồi viết tiếp hành động)* |
| `[sync save]` | **Lưu cứng vào file:** Lưu hẳn 1–2 đoạn văn đỉnh nhất vừa qua vào `memory/style_anchors.md` để mang theo vĩnh viễn qua `/compact`, mở chat mới hay chuyển tài khoản qua GitHub. | `[sync save]` |
| `[export]` / `[download]` / `[đóng gói]` | Nén **toàn bộ Workspace hiện tại** (gồm cả `.agents/`, `database/` và file save `memory/`) thành 1 file `.zip` trong `exports/` và trả link bấm trực tiếp để tải/lưu dự phòng/chuyển máy. | `[download]` |
| `[export mẫu]` / `[export share]` | Đóng gói **bản mẫu sạch để share cho bạn bè**: giữ nguyên toàn bộ thế giới, nhân vật & luật (`database/`, `GEMINI.md`, `.agents/`) nhưng xóa lịch sử chơi cá nhân trong `memory/` để người nhận chơi mới từ Ngày 1. | `[export share]` |
| `[export truyện]` / `[export story]` | Xuất riêng **biên niên sử câu chuyện** (gộp `timeline.md`, `relationships.md`, `story_log.md`) thành 1 file `.md` sạch trong `exports/` để đọc lại hoặc chia sẻ. | `[export truyện]` |
| `Tiếp tục` *(ở đoạn chat mới)* | **"Chuyển sinh" sang chat mới:** AI tự đọc `database/` (gồm cả `auxiliary_rules.md`) + `memory/` + `style_anchors.md` và nối tiếp đúng giọng văn & cảnh đang dang dở. | `Tiếp tục` |
| `((OOC: ...))` hoặc `((...))` | Chỉ đạo ngoài vai với AI (chỉnh nhịp, tua cảnh, đổi hướng cốt truyện) mà không làm đứt mạch nhập vai. | `((OOC: cho NPC B xuất hiện bất ngờ lúc trời đổ mưa))` |
| `((OOC: ngắn))` / `((OOC: dài))` | Đổi độ dài mỗi lượt trả lời ngay lập tức (mặc định linh hoạt theo nhịp cảnh: 120–380 chữ, không bôi chữ tả thừa). | `((OOC: cảnh đánh nhau này viết ngắn gọn, dồn dập nhé))` |
| `@ten_file` | Nhắc đích danh 1 file cụ thể nếu muốn AI chắc chắn mở đọc ở lượt đó. | `@database/npcs/rengoku.md` |

### C. Lệnh Hệ Thống Antigravity (Slash Commands)
| Lệnh | Tác dụng | Khi nào nên dùng |
| :--- | :--- | :--- |
| `/compact` | Nén ngữ cảnh cũ để giải phóng bộ nhớ context ngay trong cuộc chat hiện tại. | Khi chat bắt đầu dài nhưng bạn vẫn muốn chơi tiếp ở cửa sổ cũ. |
| `/learn` | Ghi nhớ lâu dài một chỉnh sửa hoặc thói quen bạn vừa góp ý cho AI. | Khi bạn vừa sửa lỗi nhỏ và muốn AI giữ thói quen đó về sau. |
| `/theme` | Tùy biến bảng màu giao diện Antigravity. | Khi muốn đổi màu nền/chữ đọc lâu không mỏi mắt. |

---

## 3. Cơ Chế Chống Xung Đột Khi Dùng `[luật]` / `[prompt]` / `[hệ thống]`
Khi bạn thêm một prompt bổ sung (ví dụ: *"Cuối mỗi lượt phải hiện khung `[BẢNG HỆ THỐNG: HP / Nhiệm Vụ]`"* — điều này mâu thuẫn với luật *"không in khung cuối lượt"* trong `GEMINI.md`), AI sẽ **tự phát hiện xung đột, dừng lại ngay** và trình bày rõ 2 vế cho bạn chọn:
1. **Ưu tiên luật mới** *(ghi đè luật cũ riêng cho bộ truyện này)*
2. **Giữ luật cũ** *(bỏ phần đụng nhau, chỉ lấy phần hợp lệ của luật mới)*
3. **Dung hòa / kết hợp** *(VD: chỉ hiện `[BẢNG HỆ THỐNG]` khi có nhiệm vụ mới hoặc chỉ số thay đổi, không spam ở mọi lượt)*

Sau khi bạn chốt chọn, AI mới ghi vào `database/auxiliary_rules.md` — đảm bảo không bao giờ bị loạn luật hay AI tự ý làm sai ý bạn.

---

## 4. Khi Nào AI Tự Động Ghi File Ký Ức & Tự Đối Chiếu (`[check]`)?

### A. Điều kiện tự động GHI file (`memory/`):
AI **không tự ghi file ở lượt đối thoại bình thường** để giữ nhịp mượt. AI chỉ tự động cập nhật `memory/` khi gặp đúng **1 trong 3 điều kiện**:
1. **End of Day:** Nhân vật đi ngủ / kết thúc ngày trong truyện.
2. **Time Skip:** Tua thời gian qua đêm, nhiều ngày, nhiều tuần hoặc nhiều tháng.
3. **Lệnh tay:** Bạn gõ `[save]` hoặc `((save))`.

Khi kích hoạt, AI tự cập nhật âm thầm:
- `memory/timeline.md` *(thời gian, địa điểm, sự kiện lớn, nút thắt & kế hoạch ngầm)*
- `memory/current_scene.md` *(ảnh chụp chính xác điểm dừng hiện tại)*
- `memory/relationships.md` *(mối quan hệ, bí mật, lời hứa & bảng khóa xưng hô)*
- `memory/story_log.md` *(dữ kiện cứng + 1 đoạn cảm nhận ngôi thứ nhất của `{{char}}`)*
- `memory/npcs/<ten>.md` *(ghi riêng sự kiện & thay đổi của từng NPC bị tác động)*

### B. Điều kiện tự động ĐỐI CHIẾU chống lệch (`rp-check`):
- **Tự động đối chiếu đầy đủ:**
  1. Khi bạn gõ **`[check]`** / **`[đối chiếu]`**.
  2. Khi bạn **phàn nàn / bắt lỗi OOC / chất vấn** (VD: *"sao nhân vật lại nói thế?"*, *"sai xưng hô!"*, *"nhớ nhầm rồi!"*) → AI lập tức mở file đối chiếu, xác nhận ngắn 1 dòng rồi **viết lại lượt sai chuẩn tính cách ngay**.
  3. Khi **Qua ngày mới (New Day) hoặc Time Skip** → âm thầm rà lại tính cách gốc, xưng hô và các nút thắt dài hạn trước khi vào ngày mới.
- **Tự động đối chiếu mục tiêu nhẹ:** Khi một **NPC vắng mặt lâu đột ngột quay lại cảnh** → chỉ mở đọc đúng file hồ sơ & ký ức của NPC đó.
- **Không tải lại toàn bộ file khi chỉ đổi phòng / đổi địa điểm lặt vặt** trong cùng 1 cảnh để tránh nặng context và khựng nhịp chat.

---

## 5. Chuẩn Lưu Trữ Hybrid (Tối Ưu Context & Giữ Hồn Tiếng Việt)
Bạn cứ nhắn, chơi và dán thông tin vào `[setup]` bằng **Tiếng Việt bình thường** — AI luôn trả lời Roleplay bằng Tiếng Việt tự nhiên. Riêng phần file lưu ngầm trong `database/` và `memory/`, hệ thống tự động dùng **chuẩn Hybrid**:
- **Lưu bằng Tiếng Anh cô đọng** *(tiết kiệm 25–40% token context, AI tra cứu và suy luận nhân quả cực sắc)*: hồ sơ nhân vật, luật thế giới, `auxiliary_rules.md`, `timeline.md`, `current_scene.md`, dữ kiện cứng trong `story_log.md` và log từng NPC.
- **Khóa nguyên bản 100% Tiếng Việt** *(tuyệt đối không dịch sang tiếng Anh)*:
  1. `memory/style_anchors.md` *(mẫu giọng văn chuẩn gu)*
  2. Cặp đại từ xưng hô trong `memory/relationships.md` *(VD: `tôi -> cậu`, `ta -> ngươi`)*
  3. Tên chiêu thức, biệt danh, tổ chức Việt hóa & khẩu ngữ đặc trưng *(giữ nguyên hoặc ghi `EN ("VI")`)*
  4. Đoạn cảm nhận ngôi thứ nhất `Emotional Pulse` trong `memory/story_log.md`

---

## 6. Quy Trình "Chuyển Sinh", Chơi Cloud & Mẹo Hay
- **Mở truyện mới từ bản nén:** Giải nén `roleplay-engine-starter.zip` → đổi tên thư mục → mở làm Workspace → gõ `[setup]` + dán Wiki/thông tin (cần thêm Hệ thống/luật riêng thì gõ thêm `[luật]`).
- **Chuyển sang chat mới (trên Local PC):** Gõ `[save]` ở chat cũ → mở **New Conversation** trong cùng Project → gõ **`Tiếp tục`**.
- **Chơi trên Cloud (Remote Agents — tắt hẳn PC vẫn chơi được trên điện thoại):**
  - Đẩy thư mục truyện lên 1 **repo GitHub Private**, gắn vào **Remote Project** tại https://antigravity.google.
  - **Chuyển sinh tại chỗ (cùng 1 tài khoản, đỡ phải push GitHub liên tục):** Dùng combo **`[save]` → `/compact` → `[check] rồi viết tiếp cảnh hiện tại`**.
  - **Mở hẳn đoạn chat mới hoặc chuyển sang tài khoản khác trên Cloud:** Bắt buộc **`[save]`** (và **`[sync save]`** nếu muốn giữ mẫu văn mới nhất) **rồi Commit & Push lên GitHub** trước khi mở chat mới!
- **Mẹo chia Quota thông minh:** Dùng **Gemini Neon** chạy `[setup]`, `[save]`, `[check]` (nhanh, tiết kiệm quota); dùng **Claude** cho cảnh cao trào; khi đổi sang **Gemini Carbon** thì gắn **`[sync]`** ở đầu lượt để nối mạch tự nhiên.
- **Tạo nhiều Save Slot (Rẽ nhánh cốt truyện):** Trước một ngã rẽ quan trọng, nhắn `((OOC: copy thư mục memory thành memory_slot2 giúp mình))`. Vì ký ức từng NPC nằm ở `memory/npcs/`, toàn bộ thế giới sẽ rẽ nhánh sạch sẽ.
- **Chơi qua điện thoại bằng Remote Control (nếu vẫn chạy file Local trên PC):** Bật **Settings -> Application -> Enable Remote Control** (kèm **Keep computer awake** + **Run in background**), rồi mở https://antigravity.google trên điện thoại và chọn **Thêm vào Màn hình chính (Add to Home Screen)**.
