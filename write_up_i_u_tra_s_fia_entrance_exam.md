# WRITE-UP: Kết quả điều tra số (Forensics)

## I. TỔNG QUAN

| Thuộc tính | Chi tiết |
| :--- | :--- |
| **1. Case ID:** | kkkkkk |
| **2. Đề bài:** | Điều tra ổ cứng máy tính `fia_member_47` |
| **3. PIC:** | Lê Tuấn Kiệt |
| **4. HĐH:** | Window 11 |
| **5. Thời gian tiếp nhận yêu cầu:** | 10:30 ngày 09 tháng 12 năm 2026 |
| **6. Thời gian tiến hành điều tra:** | 13:00 ngày 09 tháng 12 năm 2026 |

### 1. Tóm tắt bối cảnh vụ việc
Tiến hành điều tra một máy tính của nghi phạm đột nhập vào CLB FPT Information Assurance.

### 2. Mục tiêu và phạm vi điều tra
*(Chưa có nội dung)*

---

## II. DANH MỤC CHỨNG CỨ SỐ VÀ CHUỖI HÀNH TRÌNH VẬT CHỨNG

### 1. Danh sách vật chứng, dữ liệu tiếp nhận

| STT | Mã vật chứng | Tên thiết bị / Nguồn dữ liệu | Nhãn hiệu / Model / Số sê-ri | Dung lượng | Tình trạng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | FIA PC07 | `Evidence_back.ad1` | X | 307 MB | OK |

---

## III. TÓM TẮT KẾT QUẢ ĐIỀU TRA

Tìm được đoạn thoại VoIP chứa thông tin `{control_is_an_illusion}`, hình ảnh sau khi khôi phục về đúng định dạng `y0u_g0t_th3_0c34n` và flag cuối nằm trong repo github `FIA{you_find_this_flag_congratulations_you_are_now_FIA_member}`.

---

## IV. PHÂN TÍCH CHI TIẾT VÀ BẰNG CHỨNG KỸ THUẬT

Nhìn chung về các dữ liệu trong ổ cứng có nhiều folder. Bước kiểm tra sơ bộ thì có thể thấy folder `Documents`, `Downloads`, `Pictures` chứa các hình ảnh, file ghi chú. Còn `AppData` chứa rất nhiều folder nhỏ nên tạm gác sau.

*(Hình ảnh: Giao diện cây thư mục bằng chứng trong FTK Imager hiển thị các tệp trong thư mục người dùng `fia_member47` như `Microsoft Edge.lnk` và `FIA_Entrance_Exam_Leaked.rar`)*

### 1.1.1. Thư mục Documents

* **Nhận diện tệp và phần mở rộng:** Tệp `matcha_recipe.txt` có tên khá không liên quan đến folder và mang phần mở rộng `.txt`, tuy nhiên qua kiểm tra chữ ký nhị phân (magic bytes) thì phát hiện chunk `IHDR` $\rightarrow$ Đây là dấu hiệu cho thấy đây là file PNG nhưng 8 bytes đầu bị chỉnh thành `00`.

*(Hình ảnh: Hex dump của tệp `matcha_recipe.txt` cho thấy 8 byte đầu là `00 00 00 00 00 00 00 00` theo sau là `00 00 00 0D 49 48 44 52` - IHDR)*

* **Khôi phục:** Sử dụng HxD chỉnh sửa 8 bytes đầu thành chuẩn header của PNG: `89 50 4E 47 0D 0A 1A 0A`.

*(Hình ảnh: Hex dump sau khi đã sửa lại 8 byte đầu bằng HxD)*

* **Kết quả thu được part 2 flag:** `you_g0t_th3_0c34n` *(Ghi chú: trong bản gốc ghi là `you_got_th3_0c34n`)*.

### 1.1.2. Phân tích AppData

Tìm trong folder có file gói tin, history, log bất thường không thì hữu duyên tìm thấy 1 file thu thập gói tin mang tên `conversation.pcapng`. Tiến hành sử dụng Wireshark để phân tích. Sau khi sử dụng *Protocol Hierarchy*, có hơn 90% là VoIP.

Lọc thử `sip` được 3 cuộc gọi (2 completed, 1 rejected):

| Start Time | Stop Time | Initial Speaker | From | To | Protocol | Duration | Packets | State | Comments |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 309.600000 | 347.723500 | 192.168.10.107 | "FIAgent007" `<sip:107@192.168.10.5>` | "Matcha Heaven" `<sip:0283999@192.168.10.5>` | SIP | 00:00:38 | 7 | COMPLETED | INVITE 200 |
| 1329.600000 | 1336.682000 | 192.168.10.107 | "FIAgent007" `<sip:107@192.168.10.5>` | "Mr. Robot" `<sip:1337@192.168.10.5>` | SIP | 00:00:07 | 5 | REJECTED | INVITE 486 |
| 1379.600000 | 1518.353875 | 192.168.10.107 | "FIAgent007" `<sip:107@192.168.10.5>` | "Mr. Robot" `<sip:1337@192.168.10.5>` | SIP | 00:02:18 | 7 | COMPLETED | INVITE 200 |

Sử dụng AI để chuyển từ âm thanh sang text ta được:

* **Cuộc gọi 1 (`309.60...`) $\rightarrow$ Bình thường:**
  > Hi, Matcha Heaven. How can I help you today?
  > Hi. Can I get one large iced coconut matcha, 50% sugar, for pickup?
  > One large coconut matcha, half sweet. Anything else?
  > Add one extra shot of espresso on top. I need to stay awake tonight.
  > Sure. Can I have a name for the cup?
  > Just write 007.
  > Okay, 007. It will be ready in 10 minutes.
  > Awesome. See you soon. Bye.

* **Cuộc gọi 3 (`1379.60...`):**
  > **Male:** Yeah, you are late. Did anyone see you leave the lab?
  > **Female:** Hey, Mr. Robot. Relax. The hallway cameras near room 023 were lagging, and the seniors went downstairs for dinner.
  > **Male:** Good. What about the entrance exam archive? Did you get the whole package?
  > **Female:** Every single folder. 13 challenges, 6 hours of testing material. I locked the archive with a three-part master key and uploaded it.
  > **Male:** Did you wipe the workstation logs before locking the door?
  > **Female:** Mostly, but one of the club admins walked back toward room 023 early, so I had to pull my drive out and leave the machine running.
  > **Male:** That is sloppy. If their forensics team images that disk, they will trace your account fast. Give me the final key segment now.
  > **Female:** All right, grab a pen. At first, I set the third part to "Now you are one of us."
  > **Male:** Wait. "Now you are one of us"? Are you kidding me? That is the exact same phrase you used on the test server last month. They will guess that in five seconds.
  > **Female:** Yeah, I realized that 10 minutes ago, so I re-encrypted the archive. Scratch that old one. Do not use it.
  > **Male:** Thank goodness. Then what is the real third part?
  > **Female:** Listen closely. The real final part is "control is an illusion." All lowercase, underscores between words.
  > **Male:** Hold on, there is static on the line. Spell it out letter by letter.
  > **Female:** C-O-N-T-R-O-L, underscore, I-S, underscore, A-N, underscore, I-L-L-U-S-I-O-N.
  > **Male:** Let me read that back. control is an illusion. Got it.
  > **Female:** Exact match. Shut down the SIP relay once you unlock it. Bye.

Như vậy tìm được thêm 1 flag đó là `{control_is_an_illustion}` *(Ghi chú: chính tả đúng là `illusion`)*.

### 1.1.3. Quan sát các hình ảnh (Không có kết quả)

Trong các hình ảnh trong folder `Pictures` thì file `FIA_Secrets.jpg` có vẻ bí ẩn nhất, nhưng chỉ có phần *Special Comment* đặc biệt, đây là `FBMD`, loại mã hóa riêng của Facebook không thể giải mã được, đọc thông điệp trong các tấm ảnh cũng không có gì đáng nghi ngờ. EXIF các file còn lại thì bình thường.

**Suy đoán (không được):**
`FBMD0a000a39020000d625000035530000c55800006d5f0000d08a000047d9000027e200006fe600000eeb0000643e0100`

<details>
<summary>Nhấn để xem toàn bộ kết quả kiểm tra ExifTool của 6 tệp (bald.jpg, conversations.pcapng, FIA_Secrets.jpg, honghieuchonao.jpg, japanese.mp3, the_truth.jpg)</summary>

```text
======== C:/Users/ADMIN/Desktop/CTF/FIA_TUYEN_DAU_VAO/tu_lieu/bald.jpg
ExifTool Version Number         : 13.67
File Name                       : bald.jpg
File Size                       : 72 kB
File Modification Date/Time     : 2026:10:27 20:54:50+07:00
File Type                       : JPEG
Image Width                     : 1200
Image Height                    : 675
Title                           : B || únh meme - anh-meme-12
Ads Created                     : 2024-01-26
Ads Ext Id                      : 67aa52ad-6755-4587-aa92-bc416657b503
Ads Fb Id                       : 525265914179580
Author                          : Nguyen Hong
Creator Tool                    : Canva

======== C:/Users/ADMIN/Desktop/CTF/FIA_TUYEN_DAU_VAO/tu_lieu/conversations.pcapng
ExifTool Version Number         : 13.67
File Name                       : conversations.pcapng
File Size                       : 4.8 MB
File Modification Date/Time     : 2026:10:28 00:01:53+07:00
File Type                       : PCAPNG
Hardware                        : Intel(R) Core(TM) i5-1235U (with SSE4.2)
Operating System                : 64-bit Windows 10 (22H2), build 19045
User Application                : Dumpcap (Wireshark) 4.2.5 (v4.2.5-0-g4aa814ac25a1)

======== C:/Users/ADMIN/Desktop/CTF/FIA_TUYEN_DAU_VAO/tu_lieu/FIA_Secrets.jpg
ExifTool Version Number         : 13.67
File Name                       : FIA_Secrets.jpg
File Size                       : 82 kB
File Modification Date/Time     : 2026:10:27 22:12:04+07:00
File Type                       : JPEG
Image Width                     : 940
Image Height                    : 788
Special Instructions            : FBMD0a000a39020000d625000035530000c55800006d5f0000d08a000047d9000027e200006fe600000eeb0000643e0100

======== C:/Users/ADMIN/Desktop/CTF/FIA_TUYEN_DAU_VAO/tu_lieu/honghieuchonao.jpg
ExifTool Version Number         : 13.67
File Name                       : honghieuchonao.jpg
File Size                       : 75 kB
File Modification Date/Time     : 2026:10:27 20:57:36+07:00
File Type                       : JPEG
Image Size                      : 800x800
Title                           : anh-meme - anh-meme-52
Author                          : Nguyen Hong
Creator Tool                    : Canva

======== C:/Users/ADMIN/Desktop/CTF/FIA_TUYEN_DAU_VAO/tu_lieu/japanese.mp3
ExifTool Version Number         : 13.67
File Name                       : japanese.mp3
File Size                       : 98 kB
File Modification Date/Time     : 2026:10:27 23:50:03+07:00
File Type                       : MP3
Audio Bitrate                   : 128 kbps
Sample Rate                     : 44100
Fishaudio Task                  : 565fbb44f40d4cfeba5d5298f78bc0d2
Duration                        : 6.11 s (approx)

======== C:/Users/ADMIN/Desktop/CTF/FIA_TUYEN_DAU_VAO/tu_lieu/the_truth.jpg
ExifTool Version Number         : 13.67
File Name                       : the_truth.jpg
File Size                       : 53 kB
File Modification Date/Time     : 2026:10:27 20:55:32+07:00
File Type                       : JPEG
Image Size                      : 800x800
Title                           : anh-meme - anh-meme-42
Author                          : Nguyen Hong
Creator Tool                    : Canva
```
</details>

**Kết luận:** Tạm bỏ qua folder này do không tìm được thêm thông tin hữu ích.

### 1.1.4. Phân tích lịch sử trình duyệt (Microsoft Edge History)

Tiếp đó, thử suy nghĩ đến các file âm thanh trong tệp (tóm tắt: toàn là các file troll). Tuy nhiên thấy file history trong AppData trống $\rightarrow$ gợi ý có thể truy log web chẳng hạn. Sử dụng gợi ý từ AI, log web thường nằm trong `/Local/Microsoft/Edge/User Data/Default/History`.

Chạy PowerShell / Command Prompt (sau khi xuất ra folder riêng + sao chép tệp để backup):

```powershell
Copy-Item "C:\Users\ADMIN\Desktop\CTF\FIA_TUYEN_DAU_VAO\appdata\AppData\Local\Microsoft\Edge\User Data\Default\History" "$HOME\h.db"

sqlite3 "$HOME\h.db" "select datetime(last_visit_time/1000000-11644473600,'unixepoch'), title, url from urls order by last_visit_time desc limit 60;"
```

Lấy 60 đường dẫn truy cập gần nhất cùng tiêu đề trang:

| Thời gian (UTC) | Tiêu đề trang | URL |
| :--- | :--- | :--- |
| 2026-10-27 11:29:43 | FIAgent007 / Repositories · GitHub | `https://github.com/FIAgent007?tab=repositories` |
| 2026-10-27 11:29:42 | FIAgent007 · GitHub | `https://github.com/FIAgent007` |
| 2026-10-27 11:29:39 | FIAgent007/todolist · todolist/5things.md at main · GitHub | `https://github.com/FIAgent007/todolist/blob/main/5things.md` |
| 2026-10-27 11:29:31 | todolist/5things.md at main · FIAgent007/todolist · GitHub | `https://github.com/FIAgent007/todolist/blob/main/5things.md?plain=1` |
| 2026-10-27 11:29:26 | FIAgent007/todolist · GitHub | `https://github.com/FIAgent007/todolist` |
| 2026-10-27 11:28:52 | fia agent AI university - Search | `https://www.bing.com/search?q=fia%20agent%20A1%20university...` |
| 2026-10-27 11:28:46 | fia agent AI - Search | `https://www.bing.com/search?pglt=2083&q=fia+agent+AI...` |
| 2026-10-27 11:28:23 | FIA (FPT Information Assurance Club) · GitHub | `https://github.com/FIA-FPT-Information-Assurance-Club/` |

*(Hình ảnh: Trang cá nhân GitHub của `FIAgent007` hiển thị các repository công khai: `todolist`, `flag_leak`, `notes`)*

* **Flag cuối cùng:** `FIA{you_find_this_flag_congratulations_you_are_now_FIA_member}`

---

## V. KẾT LUẬN

### 1. Kết luận
*(Chưa có nội dung)*