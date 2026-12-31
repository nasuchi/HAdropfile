<p align="center"><img src="images/icon.png" width="112" alt="HAdropfile"></p>

<h1 align="center">HAdropfile</h1>

<p align="center">
Kệ tạm để gom file trên Mac: kéo file, lắc chuột, thả vào kệ, sang chỗ khác rồi kéo ra.<br>
<b><a href="https://github.com/nasuchi/HAdropfile/raw/main/HAdropfile.dmg">Tải HAdropfile.dmg</a></b> · 610 KB · bản 0.6.4<br>
Tác giả: <b>HuuAnh + Claude</b><br>
<a href="#english">English below</a>
</p>

![Kéo file và lắc chuột, thả vào kệ, kéo từ kệ ra thư mục khác](images/three-steps.png)

## Cách dùng

1. **Kéo và lắc:** đang kéo file thì lắc chuột qua lại 2–3 nhịp. Kệ hiện ra cạnh con trỏ.
2. **Thả vào kệ:** kệ luôn nổi khi bạn chuyển thư mục hay chuyển app.
3. **Kéo từ kệ ra:** kéo cả chồng để lấy hết, hoặc mở danh sách để kéo từng file. Kéo hết file ra thì kệ tự đóng.

> **Lưu ý:** thả vào Finder trong cùng ổ đĩa là **di chuyển** file gốc, giống như Finder. Muốn giữ bản gốc, giữ phím Option khi thả, hoặc bật **Luôn copy** trong Cài đặt.

## Có gì trong app

- **Nhận nhiều thứ:** file, thư mục, ảnh, link, đoạn chữ.
- **Nhiều kệ cùng lúc:** các kệ tự xếp cạnh nhau. Ghim kệ để dùng lại nhiều lần.
- **Mở lại kệ cũ:** app nhớ 10 kệ gần nhất, kể cả sau khi khởi động lại.
- **Thao tác ngay trên kệ:** xem nhanh, chia sẻ qua AirDrop, đổi tên, nén ZIP, đổi cỡ ảnh, copy chữ trong ảnh.
- **Phím tắt:** ⌥⇧Space mở kệ mới, ⌥⇧A mở kệ từ clipboard.
- **Tiếng Việt và tiếng Anh.**

App chỉ giữ đường dẫn tới file bạn thả vào, không copy và không xoá file gốc. App không kết nối mạng và không xin quyền Trợ năng (Accessibility).

## Cài đặt

Cần Mac chip Apple (M1 trở lên) và macOS 15 trở lên.

1. Mở `HAdropfile.dmg`, kéo HAdropfile vào thư mục Applications.
2. Mở app. Máy sẽ chặn ở lần đầu: bấm **Done** (Xong), đừng bấm Move to Trash.
3. Vào **System Settings → Privacy & Security**, kéo xuống mục Security, bấm **Open Anyway** (Vẫn mở) rồi nhập mật khẩu máy.
4. Tìm biểu tượng khay ở góc trên bên phải màn hình. App không hiện dưới Dock.

**Vì sao máy cảnh báo?** App chưa đăng ký với Apple nên Apple chưa kiểm tra nó. Chỉ mở khi bạn tin nguồn tải này.

<details>
<summary>Xem hướng dẫn bằng ảnh</summary>

![Hướng dẫn cài HAdropfile](images/cai-dat.png)

![Hướng dẫn dùng HAdropfile](images/cach-dung.png)

</details>

## Mã nguồn

Tải [HAdropfile-source.zip](https://github.com/nasuchi/HAdropfile/raw/main/HAdropfile-source.zip), gồm toàn bộ mã nguồn của bản 0.6.4. Để tự build, cài Command Line Tools (`xcode-select --install`), giải nén rồi chạy `build.command`. Không cần Xcode. Script này sẽ cài bản vừa build đè lên HAdropfile trong Applications.

## Làm lại app bằng AI

Đưa file [Huong dan AI lam HAdropfile.md](<Huong dan AI lam HAdropfile.md>) cho AI viết code. Trong đó có đủ tính năng, các đoạn mã khó và những lỗi cần tránh.

## Giấy phép

[MIT](LICENSE). Bạn được dùng, sửa và chia sẻ lại, miễn là giữ dòng bản quyền HuuAnh + Claude.

---

<a id="english"></a>

## English

**HAdropfile is a temporary shelf for files on your Mac.** Drag files, shake the mouse, drop them on the shelf, go somewhere else and drag them out.

**[Download HAdropfile.dmg](https://github.com/nasuchi/HAdropfile/raw/main/HAdropfile.dmg)** · 610 KB · version 0.6.4

Made by **HuuAnh + Claude**

### How to use it

1. **Drag and shake:** while dragging files, shake the mouse back and forth 2–3 times. A shelf appears next to the pointer.
2. **Drop on the shelf:** it stays on top while you switch folders or apps.
3. **Drag out:** drag the stack to take everything, or open the list to drag single files. The shelf closes once it is empty.

> **Note:** dropping in Finder on the same disk **moves** the originals, just like Finder. To keep them, hold Option while dropping, or turn on **Always copy** in Settings.

### Features

- Accepts files, folders, images, links and text.
- Several shelves at once, arranged side by side. Pin a shelf to reuse it.
- Remembers your 10 most recent shelves, even after a restart.
- Quick Look, sharing through AirDrop, rename, ZIP, resize images, and copy text from images.
- Shortcuts: ⌥⇧Space for a new shelf, ⌥⇧A for a shelf from the clipboard.
- Vietnamese and English.

The app keeps only the paths of the files you drop on it. It doesn't copy or delete your originals, doesn't use the network, and doesn't ask for Accessibility permission.

### Install

Requires an Apple silicon Mac (M1 or later) with macOS 15 or later.

1. Open `HAdropfile.dmg` and drag HAdropfile to Applications.
2. Open the app. macOS blocks it the first time: click **Done**, not Move to Trash.
3. Go to **System Settings → Privacy & Security**, scroll to Security, click **Open Anyway** and enter your password.
4. Look for the tray icon at the top right of your screen. The app doesn't appear in the Dock.

**Why the warning?** The app isn't notarized, so Apple hasn't checked it. Open it only if you trust this source.

### Source code

Download [HAdropfile-source.zip](https://github.com/nasuchi/HAdropfile/raw/main/HAdropfile-source.zip) for the full source of version 0.6.4. To build it, install Command Line Tools (`xcode-select --install`), unzip, and run `build.command`. Xcode isn't needed. The script installs the new build over HAdropfile in Applications.

### Rebuild it with AI

Give [AI guide - rebuild HAdropfile.md](<AI guide - rebuild HAdropfile.md>) to a coding AI. It covers every feature, the hard parts of the code, and the pitfalls to avoid.

### License

[MIT](LICENSE). You may use, change and share it, as long as you keep the HuuAnh + Claude copyright notice.
