# Hướng dẫn cho AI: làm lại app HAdropfile

Tài liệu này đủ để một AI viết code làm ra app giống HAdropfile 0.6.4: đủ tính năng, nhẹ, nhanh, an toàn với file của người dùng.
Các khối mã được trích nguyên văn từ app đang chạy. Nếu bạn có kèm thư mục `Sources`, hãy ưu tiên đọc mã ở đó.

**Cách đọc:** làm theo thứ tự ở mục 11. Trước khi viết phần nào, đọc mục "Bẫy" (10) của phần đó. Khi xong, tự chấm theo mục 12.

---

## 1. App làm gì

Kệ tạm để gom file trên Mac. Người dùng đang kéo file thì lắc chuột, một ô nhỏ nổi lên cạnh con trỏ. Thả file vào, đi sang thư mục hay app khác, rồi kéo ra.
App chỉ nằm trên thanh menu, không có icon ở Dock.

- **Máy:** Mac chip Apple (arm64), macOS 15 trở lên.
- **Ngôn ngữ giao diện:** tiếng Việt và tiếng Anh, đổi được ngay không cần mở lại app.
- **Công cụ build:** chỉ cần Command Line Tools. Không cần Xcode, không thư viện ngoài.

### Ngân sách phải giữ

| Chỉ số | Giới hạn | Bản 0.6.4 đo được (M1 Pro, macOS 27.3) |
|---|---|---|
| Dung lượng app | dưới 1 MB | 661 KB |
| File cài `.dmg`, kèm 2 ảnh hướng dẫn | dưới 1 MB | 610 KB |
| RAM khi chạy nền | dưới 25 MB | 14 MB |
| CPU khi không kéo gì | gần 0 | 0,02 giây CPU trong 20 giây |
| Từ lúc bắt đầu lắc đến lúc nhận ra (mức Nhanh, dữ liệu mẫu) | dưới 0,25 giây | 0,18 giây |
| Tạo và hiện một kệ | dưới 60 ms | kệ đầu 47 ms, các kệ sau 17 ms |

---

## 2. Luật an toàn, không được phá

1. **Kệ chỉ giữ tham chiếu** (đường dẫn và bookmark). Không copy file người dùng thả vào, không bao giờ xoá file gốc.
2. **Khi nhận file, không bao giờ trả về `.move`.** Trả về `.move` là app nguồn được phép xoá file gốc.
3. **Đổi tên không ghi đè** file khác. Nén và đổi cỡ ảnh tạo file mới, giữ nguyên file gốc.
4. **Không xin quyền Accessibility.** Mọi tính năng dưới đây làm được mà không cần quyền đó.
5. **Không tự tải file iCloud** chưa có trên máy chỉ để vẽ hình thu nhỏ.
6. **Nhật ký (nếu có) chỉ ghi số lượng**, không ghi tên hay đường dẫn file.
7. **Không có mạng.** App không gửi gì ra ngoài. Đọc chữ trong ảnh chạy ngay trên máy.

---

## 3. Kiến trúc

Swift, AppKit cho kệ và menu. SwiftUI chỉ dùng cho cửa sổ Cài đặt.

| Target | Vai trò |
|---|---|
| `HAdropfileCore` | Logic thuần, không giao diện, kiểm tra được tự động |
| `HAdropfile` | App |
| `HAdropfileChecks` | Chương trình kiểm tra chạy bằng dòng lệnh, vì Command Line Tools không có XCTest |

| File trong Core | Việc |
|---|---|
| `ShakeDetector` | Nhận cú lắc từ chuỗi vị trí chuột |
| `ShelfStore` | `ShelfItem` và danh sách file: thêm, bỏ, kiểm tra lại, chống trùng |
| `ShelfArchive` | Bản ghi kệ, lưu ra đĩa, 10 kệ gần đây, thư mục file tạm |
| `ShelfNaming` | Tên kệ và cách đếm "5 video" |
| `ShelfRules` | Quy tắc đóng kệ, hành động nháy đúp, vị trí góc màn hình |
| `Placement` | Tính chỗ đặt kệ, lưới file khi kéo ra |
| `DroppedContent` | Ghi ảnh, link, chữ thành file |
| `FileActions` | Đổi tên, ZIP, đổi cỡ ảnh, đọc chữ |
| `Language` | `tr("tiếng Việt", "English")` |

| File trong App | Việc |
|---|---|
| `App`, `AppDelegate` | Khởi động, icon và menu trên thanh menu |
| `DragMonitor` | Theo dõi chuột toàn hệ thống |
| `HotKeys` | Phím tắt toàn hệ thống |
| `ShelfManager` | Danh sách các kệ, mở, mở lại, lưu |
| `ShelfController` | Vòng đời một kệ |
| `ShelfPanel`, `ShelfView` | Cửa sổ và giao diện kệ, nhận file |
| `DragOut`, `FileListView` | Kéo ra từ chồng file và từ danh sách |
| `DropReader` | Đọc nội dung thả vào |
| `ShelfActions`, `PreviewWindow` | Menu thao tác, xem nhanh |
| `Thumbnails`, `MenuImage` | Hình thu nhỏ |
| `Preferences`, `Settings`, `LoginItem` | Cài đặt |
| `Diagnostics`, `Bench` | Công cụ phát triển, **không có trong bản phát hành** |

### Package.swift

```swift
// swift-tools-version:6.0
import PackageDescription

// HADROPFILE_DEV=1: bản phát triển, có thêm nhật ký, chụp giao diện và đo tốc độ.
// Bản phát hành không chứa các phần đó.
let settings: [SwiftSetting] = Context.environment["HADROPFILE_DEV"] != nil ? [.define("DEV")] : []

let package = Package(
    name: "HAdropfile",
    platforms: [.macOS(.v15)],
    targets: [
        // Logic thuần, không đụng tới giao diện: test được độc lập.
        .target(name: "HAdropfileCore"),
        // App.
        .executableTarget(name: "HAdropfile", dependencies: ["HAdropfileCore"], swiftSettings: settings),
        // Bộ kiểm tra chạy bằng dòng lệnh (Command Line Tools không có XCTest).
        .executableTarget(name: "HAdropfileChecks", dependencies: ["HAdropfileCore"]),
    ],
    swiftLanguageModes: [.v5]
)
```

### Info.plist

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>CFBundleDevelopmentRegion</key><string>en</string>
	<key>CFBundleLocalizations</key><array><string>en</string><string>vi</string></array>
	<key>CFBundleDisplayName</key><string>HAdropfile</string>
	<key>CFBundleExecutable</key><string>HAdropfile</string>
	<key>CFBundleIconFile</key><string>AppIcon</string>
	<key>CFBundleIdentifier</key><string>local.hadropfile.app</string>
	<key>CFBundleInfoDictionaryVersion</key><string>6.0</string>
	<key>CFBundleName</key><string>HAdropfile</string>
	<key>CFBundlePackageType</key><string>APPL</string>
	<key>CFBundleShortVersionString</key><string>0.6.4</string>
	<key>CFBundleVersion</key><string>11</string>
	<key>LSArchitecturePriority</key><array><string>arm64</string></array>
	<key>LSMinimumSystemVersion</key><string>15.0</string>
	<key>LSRequiresNativeExecution</key><true/>
	<key>LSUIElement</key><true/>
</dict>
</plist>
```

`LSUIElement` làm app chỉ hiện trên thanh menu. Làm app tên khác thì đổi tên và `CFBundleIdentifier`.

---

## 4. Danh sách tính năng

Phải làm đủ. Mã trong ngoặc dùng để đối chiếu ở mục 12.

### Mở kệ
- **(M1) Lắc:** đang kéo thứ gì đó thì lắc trái–phải. Mỗi lần kéo chỉ mở một kệ. Nếu đang có kệ trống chưa ghim thì dùng lại kệ đó.
- **(M2) Shift:** nhấn Shift khi đang kéo cũng mở kệ. Tắt được.
- **(M3) Phím tắt:** ⌥⇧Space mở kệ mới, ⌥⇧A mở kệ từ clipboard. Tắt được.
- **(M4) Menu:** "Mở kệ mới" và "Mở kệ từ clipboard". Mục clipboard mờ đi khi clipboard không có gì dùng được.
- **(M5) Bỏ qua app:** danh sách app mà kéo từ đó thì kệ không phản ứng.

### Nhận
- **(N1)** File, thư mục, nhiều thứ một lúc. Thả lại file đã có thì không trùng.
- **(N2)** File hẹn giao (file promise) từ Photos, Mail, trình duyệt. Trong lúc chờ hiện "Đang tải file…".
- **(N3)** Ảnh thành `.png`/`.jpg`, link thành `.webloc`, chữ thành `.txt` lấy dòng đầu làm tên. Đoạn chữ chỉ gồm một địa chỉ http/https thì coi là link.
- **(N4)** Kéo được file từ kệ này sang kệ khác.

### Trên kệ
- **(K1)** Chồng 3 hình thu nhỏ, dòng đếm theo loại ("5 video", "3 ảnh", "7 file"), bấm vào để mở danh sách từng file.
- **(K2)** Danh sách: chọn nhiều bằng ⌘ hoặc ⇧, nút bỏ từng file, phím cách để xem nhanh.
- **(K3)** Nút đóng, nút ghim, nút ⋯. Nắm phần trống phía trên để di chuyển kệ.
- **(K4)** File gốc bị đổi tên hay di chuyển thì tự tìm lại. Mất hẳn thì mờ đi và ghi "không tìm thấy".
- **(K5)** Nháy đúp: xem nhanh (mặc định), hiện trong Finder, hoặc mở file. Áp dụng cho cả chồng và từng dòng.

### Kéo ra
- **(R1)** Kéo cả chồng lấy hết, hoặc kéo các dòng đang chọn. Khi thả vào Finder, file trải thành lưới chứ không chồng lên nhau.
- **(R2)** Trong cùng ổ đĩa là di chuyển, khác ổ là copy, giữ Option để ép copy, giống Finder. Có tuỳ chọn "Luôn copy".
- **(R3)** Quy tắc đóng sau khi kéo ra: *luôn đóng* (mặc định), *chỉ khi file được chuyển đi*, *không đóng*. Kệ đã ghim, hoặc giữ Shift lúc thả, thì file luôn ở lại.
- **(R4)** Nơi nhận không chấp nhận thì file ở nguyên trong kệ.

### Đóng kệ
- **(D1)** Kệ mở bằng cách lắc mà nhả chuột không thả gì vào: đóng sau 0,7 giây.
- **(D2)** Kệ mở bằng phím tắt hoặc menu mà trống: đóng sau 10 giây. Đang kéo dở thì đợi. Kệ ghim hoặc đã từng có file thì không áp dụng.

### Nhiều kệ
- **(V1)** Kệ mở bằng phím tắt hoặc menu xếp lần lượt xuống dưới kệ đầu tiên, hết cột sang cột bên phải, hết bên phải sang bên trái. Đóng một kệ ở giữa thì kệ mới lấp vào chỗ đó. Không bao giờ chồng lên nhau khi còn chỗ.
- **(V2)** Tuỳ chọn vị trí: cạnh con trỏ (mặc định) hoặc một trong 4 góc. Kệ mở bằng lắc luôn ở gần con trỏ, và né các kệ khác.
- **(V3)** Thoát rồi mở lại app: kệ đang mở hiện lại đúng chỗ. Nhớ 10 kệ đã đóng gần nhất và mọi kệ ghim.
- **(V4)** Tuỳ chọn cho kệ đi theo con trỏ sang màn hình khác.

### Thao tác (nút ⋯ hoặc chuột phải)
Có dòng đang chọn thì chỉ áp dụng cho dòng đó, không thì cho cả kệ.
- **(T1)** Xem nhanh: phím cách hoặc Esc để đóng, mũi tên trái phải để chuyển file.
- **(T2)** Mở (trên 10 file thì hỏi lại), Hiện trong Finder.
- **(T3)** Chia sẻ: bảng có sẵn của macOS (AirDrop, Mail, Messages…).
- **(T4)** Đổi tên file gốc, giữ nguyên đuôi, chặn trùng tên và tên không hợp lệ.
- **(T5)** Nén ZIP, thêm vào kệ.
- **(T6)** Đổi cỡ ảnh: cạnh dài 1920, 1080, 720 px hoặc 50%. Bỏ qua ảnh đã nhỏ hơn và ảnh động.
- **(T7)** Copy chữ trong ảnh, tiếng Việt và tiếng Anh.

### Menu trên thanh menu
- **(B1)** Tối đa 3 kệ ghim, 3 kệ gần đây, và mục "Tất cả kệ". Mỗi dòng có hình, tên kệ, dòng phụ "Hôm nay, 13:36 · 5 video".
- **(B2)** Tên kệ: một file thì lấy tên file; nhiều file cùng thư mục thì lấy tên thư mục; còn lại đếm theo loại. Bỏ qua thư mục có tên chung chung (Desktop, Documents, Downloads, Movies, Music, Pictures, Public, thư mục nhà, gốc ổ đĩa, thư mục tạm của app).
- **(B3)** Đóng tất cả kệ, xoá danh sách gần đây, bật tắt lắc, Cài đặt, Thoát.

### Cài đặt: 3 thẻ

| Thẻ | Mục | Mặc định |
|---|---|---|
| Mở kệ | Lắc chuột để mở kệ | Bật |
| | Tốc độ hiện kệ: Chậm, Vừa, Nhanh | Nhanh |
| | Độ nhạy: Thấp, Vừa, Cao | Vừa |
| | Nhấn Shift để mở kệ | Bật |
| | Phím tắt | Bật |
| | Vị trí kệ | Cạnh con trỏ |
| | App bị bỏ qua | Trống |
| Trên kệ | Đóng kệ khi kéo ra | Luôn đóng |
| | Luôn copy | Tắt |
| | Nháy đúp vào file | Xem nhanh |
| | Kệ đi theo con trỏ sang màn hình khác | Tắt |
| Chung | Ngôn ngữ: theo hệ thống, Tiếng Việt, English | Theo hệ thống |
| | Tự mở khi bật máy | Tắt |

---

## 5. Giao diện kệ

| Phần | Giá trị |
|---|---|
| Rộng × cao khi thu gọn | 220 × 200 |
| Thanh trên | cao 30: nút đóng bên trái, nút ghim và ⋯ bên phải |
| Chồng hình | cao 126, mỗi hình tối đa 92, xoay 0°, −7°, 7°, có bóng đổ |
| Dòng đếm | cao 24, chữ 13 đậm vừa, kèm mũi tên |
| Danh sách | mỗi dòng cao 36, tối đa 6 dòng rồi cuộn |
| Nền | `NSVisualEffectView`, `.popover`, bo góc 16, viền 1; viền 2,5 màu nhấn khi có file kéo vào |
| Kệ trống | khung nét đứt, icon khay, chữ "Thả file vào đây" |
| Hiện và ẩn | mờ dần 0,06 và 0,15 giây |

Khi mở danh sách, giữ nguyên mép trên và cho kệ dài xuống. Lưu vị trí kệ theo mép trên, vì kệ luôn mở lại ở dạng thu gọn.

---

## 6. Các phần khó, kèm mã

### 6.1 Biết người dùng đang kéo file

Không có API nào báo "đang có người kéo file ở app khác". Cách làm: nghe sự kiện chuột toàn hệ thống và so `changeCount` của pasteboard kéo thả với lúc nhấn chuột. Số đổi nghĩa là đang kéo nội dung thật, không phải bôi chữ hay kéo cửa sổ.

- Đọc vị trí ở **mỗi sự kiện chuột** để phản ứng sớm, **cộng thêm một timer**, vì không phải app nào cũng phát đủ sự kiện trong lúc kéo.
- Người dùng thường lắc ngay, trước khi app nguồn kịp ghi pasteboard. Phải nhớ cú lắc sớm đó trong 0,4 giây.
- `Log.write` là nhật ký chỉ có trong bản phát triển, bỏ đi cũng được.
- Nút chuột có thể nhả mà không có sự kiện, nên timer phải tự kiểm tra `NSEvent.pressedMouseButtons`.

```swift
private enum Phase {
    /// `idle`: đã kéo khá lâu mà không có nội dung, chắc là bôi chữ hoặc kéo cửa sổ.
    case waiting, idle, draggingContent, done

    /// Chỉ lấy mẫu dày khi có thể sắp có cú lắc, còn lại chạy thưa cho đỡ tốn pin.
    var interval: TimeInterval {
        switch self {
        case .waiting, .draggingContent: return 1.0 / 60
        case .idle: return 1.0 / 20
        case .done: return 1.0 / 10
        }
    }
}
private var phase = Phase.waiting
private var detector = ShakeDetector(config: ShakeSensitivity.medium.config(speed: .fast))
private var shiftWasDown = false
private var dragStart: TimeInterval = 0
/// Đã lắc trước khi app nguồn kịp báo là đang kéo nội dung gì.
private var earlyShake: TimeInterval?
private var recorded: [MouseSample] = [] // chỉ dùng khi bật nhật ký

init(preferences: Preferences) {
    self.preferences = preferences
    super.init()
}

func start() {
    baseline = dragPasteboard.changeCount
    eventMonitor = NSEvent.addGlobalMonitorForEvents(
        matching: [.leftMouseDown, .leftMouseDragged, .leftMouseUp]
    ) { [weak self] event in
        self?.handle(event)
    }
}

private func handle(_ event: NSEvent) {
    switch event.type {
    case .leftMouseDown:
        finish()
        baseline = dragPasteboard.changeCount
        pressPoint = NSEvent.mouseLocation
    case .leftMouseDragged:
        if timer == nil { beginTracking() }
        if phase == .waiting || phase == .draggingContent { tick() }
    case .leftMouseUp:
        finish()
    default:
        break
    }
}

private func beginTracking() {
    guard preferences.gestureEnabled || preferences.shiftOpens else { return }
    detector = ShakeDetector(config: preferences.sensitivity.config(speed: preferences.shakeSpeed))
    dragStart = ProcessInfo.processInfo.systemUptime
    earlyShake = nil
    rejected = nil
    enter(.waiting)
}

private func enter(_ newPhase: Phase) {
    phase = newPhase
    timer?.invalidate()
    let timer = Timer(timeInterval: newPhase.interval, target: self, selector: #selector(tick), userInfo: nil, repeats: true)
    timer.tolerance = newPhase.interval * 0.1
    RunLoop.main.add(timer, forMode: .common)
    self.timer = timer
}

private func finish() {
    guard let timer else { return }
    timer.invalidate()
    self.timer = nil
    let wasDraggingContent = phase == .draggingContent || phase == .done
    phase = .waiting
    baseline = dragPasteboard.changeCount
    if wasDraggingContent {
        let rhythm = ShakeDetector.rhythm(of: recorded)
        Log.write("nhả chuột; đổi hướng \(rhythm.turns) lần, 3 lần nhanh nhất trong "
            + (rhythm.fastestThree.map { String(format: "%.2f giây", $0) } ?? "(chưa đủ 3 lần)"))
        onDragEnded?()
    }
    recorded = []
}

@objc private func tick() {
    guard timer != nil else { return }
    guard NSEvent.pressedMouseButtons & 1 != 0 else {
        finish()
        return
    }
    let now = ProcessInfo.processInfo.systemUptime
    let point = NSEvent.mouseLocation
    let shiftDown = NSEvent.modifierFlags.contains(.shift)
    let shiftPressed = preferences.shiftOpens && shiftDown && !shiftWasDown
    shiftWasDown = shiftDown

    switch phase {
    case .waiting, .idle:
        if addSample(point, at: now) { earlyShake = now }
        let count = dragPasteboard.changeCount
        // Kéo lâu mà vẫn là thứ không nhận được thì thôi hỏi lại, đỡ tốn CPU của app đang dùng.
        if phase == .idle, count == rejected { return }
        guard count != baseline, DropReader.accepts(dragPasteboard.types ?? []) else {
            if count != baseline { rejected = count }
            if phase == .waiting, now - dragStart > 2 { enter(.idle) }
            return
        }
        guard !isSourceIgnored else {
            Log.write("kéo từ app bị bỏ qua")
            enter(.done)
            return
        }
        Log.write("phát hiện đang kéo nội dung, \(elapsed(now)) sau khi bắt đầu kéo")
        enter(.draggingContent)
        if let earlyShake, now - earlyShake < 0.4 { open(at: point, "nhận cú lắc sớm", now) }
    case .draggingContent:
        if addSample(point, at: now) {
            open(at: point, "nhận cú lắc", now)
        } else if shiftPressed {
            open(at: point, "nhận phím Shift", now)
        }
    case .done:
        break
    }
}
```

App nguồn khi cần bỏ qua: tìm cửa sổ lớp 0 nằm trên cùng tại điểm nhấn chuột bằng `CGWindowListCopyWindowInfo`, đổi PID ra bundle id. Không có cửa sổ nào thì là Finder (màn hình nền). Chỉ làm việc này khi danh sách bỏ qua không trống.

### 6.2 Nhận cú lắc

Một điểm chỉ là "đổi hướng" khi chuột đã quay ngược ít nhất `minSwing`, nhờ vậy rung tay vài px không bị tính.
`MouseSample` gồm `time`, `x`, `y`. `ShakeConfig` gồm `window`, `minReversals`, `minSwing`, `minSpeed`, lấy từ hai bảng bên dưới.

```swift
public struct ShakeDetector {
    public let config: ShakeConfig

    private var direction: Double = 0
    private var start: MouseSample?
    private var extreme: MouseSample?
    private var turns: [MouseSample] = []

    public init(config: ShakeConfig) {
        self.config = config
    }

    /// Thêm một mẫu. Trả về `true` đúng lúc nhận ra cú lắc.
    public mutating func add(_ sample: MouseSample) -> Bool {
        guard let first = start else {
            start = sample
            return false
        }
        guard let peak = extreme else {
            let dx = sample.x - first.x
            if abs(dx) >= config.minSwing {
                direction = dx > 0 ? 1 : -1
                extreme = sample
            }
            return false
        }

        if (sample.x - peak.x) * direction >= 0 {
            extreme = sample
        } else if (peak.x - sample.x) * direction >= config.minSwing {
            registerTurn(peak)
            direction = -direction
            extreme = sample
        }

        turns.removeAll { sample.time - $0.time > config.window }
        guard turns.count >= config.minReversals else { return false }
        self = ShakeDetector(config: config)
        return true
    }

    private mutating func registerTurn(_ turn: MouseSample) {
        if let previous = turns.last {
            let dx = abs(turn.x - previous.x)
            let dy = abs(turn.y - previous.y)
            let dt = max(turn.time - previous.time, 0.001)
            // Nhịp quá chậm hoặc nghiêng về chiều dọc: bắt đầu đếm lại từ đây.
            if dx / dt < config.minSpeed || dy > dx * 1.5 {
                turns.removeAll()
            }
        }
        turns.append(turn)
    }
}
```

| Tốc độ | Số lần đổi hướng | Trong khoảng | Tốc độ tối thiểu mỗi nhịp |
|---|---|---|---|
| Nhanh | 2 | 0,5 giây | 350 px/giây |
| Vừa | 3 | 0,9 giây | theo độ nhạy |
| Chậm | 4 | 1,2 giây | theo độ nhạy |

| Độ nhạy | Nhịp dài tối thiểu | Tốc độ tối thiểu | Nhân khoảng thời gian |
|---|---|---|---|
| Thấp | 60 px | 300 px/giây | × 0,9 |
| Vừa | 30 px | 150 px/giây | × 1 |
| Cao | 20 px | 80 px/giây | × 1,3 (mức Nhanh: × 1,1) |

Tốc độ tối thiểu lấy số lớn hơn trong hai bảng. Người dùng thật lắc rất nhanh, khoảng 0,1 giây mỗi nhịp, nên đừng chỉnh ngưỡng theo cảm giác: hãy ghi dữ liệu chuột thật rồi thử lại trên dữ liệu đó.

### 6.3 Cửa sổ nổi không cướp focus

```swift
/// Cửa sổ nổi trên mọi Space và app toàn màn hình, không cướp focus của app đang dùng.
final class ShelfPanel: NSPanel {
    init(size: NSSize) {
        super.init(contentRect: NSRect(origin: .zero, size: size),
                   styleMask: [.borderless, .nonactivatingPanel],
                   backing: .buffered,
                   defer: false)
        level = .floating
        collectionBehavior = [.canJoinAllSpaces, .fullScreenAuxiliary]
        hidesOnDeactivate = false
        becomesKeyOnlyIfNeeded = true
        // Việc di chuyển kệ do ShelfView và StackView tự gọi performDrag, để không giành thao tác với kéo file.
        isMovableByWindowBackground = false
        isReleasedWhenClosed = false
        isOpaque = false
        backgroundColor = .clear
        hasShadow = true
        animationBehavior = .none
        title = "HAdropfile"
    }

    // Cửa sổ không viền mặc định không nhận phím; danh sách file cần để chọn nhiều dòng.
    override var canBecomeKey: Bool { true }
}
```

Hiện bằng `orderFrontRegardless()`. Mọi view phải trả về `true` ở `acceptsFirstMouse(for:)`, nếu không cú nhấn đầu tiên bị nuốt vì app không active.

### 6.4 Nhận file

```swift
private func acceptedOperation(_ info: NSDraggingInfo) -> NSDragOperation {
    // Không nhận lại file đang kéo ra từ chính kệ này.
    // Kéo từ kệ khác sang thì được.
    if let source = info.draggingSource, source as? NSView === stack || list?.owns(source) == true { return [] }
    let offered = info.draggingSourceOperationMask
    // Không bao giờ trả về .move: kệ chỉ giữ tham chiếu, nguồn không được xoá file.
    for operation in [NSDragOperation.copy, .link, .generic] where offered.contains(operation) {
        return operation
    }
    return []
}
```

Đọc nội dung theo thứ tự ưu tiên: file thật, file hẹn giao, ảnh, link, chữ. Ảnh kéo từ trình duyệt thường có cả ảnh, link và chữ cùng lúc.

```swift
enum DropReader {
    private static let jpeg = NSPasteboard.PasteboardType("public.jpeg")
    private static let urlName = NSPasteboard.PasteboardType("public.url-name")
    private static let promiseTypes = NSFilePromiseReceiver.readableDraggedTypes.map { NSPasteboard.PasteboardType($0) }

    static let types: [NSPasteboard.PasteboardType] = [.fileURL] + promiseTypes + [.png, jpeg, .tiff, .URL, .string]
    private static let detected = Set(types + [NSPasteboard.PasteboardType("NSFilenamesPboardType")])

    static func accepts(_ available: [NSPasteboard.PasteboardType]) -> Bool {
        available.contains { detected.contains($0) }
    }

    static func files(in pasteboard: NSPasteboard) -> [URL] {
        let objects = pasteboard.readObjects(forClasses: [NSURL.self], options: [.urlReadingFileURLsOnly: true]) ?? []
        // Finder có thể đưa dạng file:///.file/id=…, cần đổi sang đường dẫn thật.
        return objects.compactMap { ($0 as? NSURL)?.filePathURL }
    }

    /// File chưa tồn tại, app nguồn sẽ ghi ra khi được yêu cầu (Photos, Mail, ảnh từ trình duyệt).
    static func promises(in pasteboard: NSPasteboard) -> [NSFilePromiseReceiver] {
        pasteboard.readObjects(forClasses: [NSFilePromiseReceiver.self], options: nil) as? [NSFilePromiseReceiver] ?? []
    }

    static func content(in pasteboard: NSPasteboard) -> DroppedContent? {
        if let data = pasteboard.data(forType: .png) { return .image(data, fileExtension: "png") }
        if let data = pasteboard.data(forType: jpeg) { return .image(data, fileExtension: "jpg") }
        if let data = pasteboard.data(forType: .tiff), let png = NSBitmapImageRep(data: data)?.representation(using: .png, properties: [:]) {
            return .image(png, fileExtension: "png")
        }
        if let string = pasteboard.string(forType: .URL), let url = URL(string: string), !url.isFileURL {
            return .link(url, title: pasteboard.string(forType: urlName))
        }
        return pasteboard.string(forType: .string).flatMap(DroppedContent.init(text:))
    }
}
```

File hẹn giao: gọi `receivePromisedFiles(atDestination:)` vào một thư mục riêng. Nếu không nhận được file nào thì dùng ảnh/link/chữ có sẵn làm phương án dự phòng.

### 6.5 Kéo ra

- `NSDraggingSource` trả về `[.copy, .move]`, hoặc `.copy` khi bật "Luôn copy". macOS tự quyết theo ổ đĩa và phím Option.
- Pasteboard writer là `url as NSURL`.
- Bắt đầu kéo khi chuột đi quá 3 px. Trước đó kiểm tra lại file gốc.
- Kết quả ở `draggingSession(_:endedAt:operation:)`: rỗng là bị từ chối, giữ nguyên file.
- Finder đặt icon đúng vị trí tương đối lúc kéo, nên phải trải thành lưới:

```swift
public static func gridOffset(index: Int, count: Int, spacing: CGFloat = 112) -> CGVector {
    let columns = max(1, min(6, Int(Double(count).squareRoot().rounded(.up))))
    return CGVector(dx: CGFloat(index % columns) * spacing, dy: CGFloat(index / columns) * spacing)
}
```

- Với `NSTableView`, bảng còn chỉnh lại khung hình sau `willBeginAt`, nên phải trải lưới một lần ngay và một lần nữa ở `DispatchQueue.main.async`.
- Nơi nhận có thể chuyển file xong trễ hơn lúc thả. Nếu file ở lại kệ, kiểm tra lại sau 1,5 giây để cập nhật đường dẫn.

### 6.6 Phím tắt toàn hệ thống

Dùng Carbon vì không cần quyền Accessibility.

```swift
func setEnabled(_ enabled: Bool) {
    registered.values.forEach { UnregisterEventHotKey($0) }
    registered = [:]
    guard enabled else { return }
    installHandler()
    for key in Key.allCases {
        var reference: EventHotKeyRef?
        let id = EventHotKeyID(signature: OSType(0x4841_4446), id: key.rawValue) // "HADF"
        let status = RegisterEventHotKey(key.code, UInt32(optionKey | shiftKey), id, GetEventDispatcherTarget(), 0, &reference)
        if status == noErr, let reference {
            registered[key] = reference
        } else {
            Log.write("không đăng ký được phím tắt \(key.rawValue), mã \(status)")
        }
    }
}

private func installHandler() {
    guard handler == nil else { return }
    var pressed = EventTypeSpec(eventClass: OSType(kEventClassKeyboard), eventKind: UInt32(kEventHotKeyPressed))
    InstallEventHandler(GetEventDispatcherTarget(), { _, event, context in
        guard let event, let context else { return OSStatus(eventNotHandledErr) }
        var id = EventHotKeyID()
        GetEventParameter(event, EventParamName(kEventParamDirectObject), EventParamType(typeEventHotKeyID), nil,
                          MemoryLayout<EventHotKeyID>.size, nil, &id)
        guard let key = Key(rawValue: id.id) else { return OSStatus(eventNotHandledErr) }
        let keys = Unmanaged<HotKeys>.fromOpaque(context).takeUnretainedValue()
        DispatchQueue.main.async { keys.onPress?(key) }
        return noErr
    }, 1, &pressed, Unmanaged.passUnretained(self).toOpaque(), &handler)
}
```

Đăng ký có thể thất bại vì app khác đã giữ phím đó. Chỉ ghi phím tắt vào menu khi đăng ký thành công.

### 6.7 Xếp kệ không chồng nhau

`spacing` là 12 px. Toạ độ kiểu AppKit: gốc ở góc dưới bên trái, `y` tăng lên trên. `occupied` là khung của các kệ đang mở, theo thứ tự mở.

```swift
/// Kệ mở bằng phím tắt hoặc menu khi đã có kệ khác: xếp lần lượt xuống dưới kệ đầu tiên,
/// hết cột thì sang cột bên phải, hết bên phải thì sang bên trái.
/// Trả về nil nếu màn hình này chưa có kệ nào, hoặc đã kín chỗ.
public static func stacked(size: CGSize, in screen: CGRect, after occupied: [CGRect]) -> CGPoint? {
    guard let first = occupied.first(where: { screen.contains(CGPoint(x: $0.midX, y: $0.midY)) }) else { return nil }
    let step = size.width + spacing
    var columns = [first.minX]
    columns += stride(from: first.minX + step, through: screen.maxX - size.width, by: step)
    columns += stride(from: first.minX - step, through: screen.minX, by: -step)

    // Kệ đầu nằm thấp thì các cột sau bắt đầu cao hơn, để mỗi cột vẫn chứa được ít nhất 3 kệ.
    let highest = screen.maxY - spacing
    let top = min(highest, max(first.maxY, screen.minY + 3 * size.height + 2 * spacing))
    for (index, x) in columns.enumerated() {
        if let y = freeRow(x: x, below: index == 0 ? first.maxY : top, size: size, in: screen, occupied) { return CGPoint(x: x, y: y) }
    }
    // Phía dưới đã kín: dùng nốt chỗ còn trống phía trên.
    for x in columns {
        if let y = freeRow(x: x, below: highest, size: size, in: screen, occupied) { return CGPoint(x: x, y: y) }
    }
    return nil
}

/// Đi từ `top` xuống theo một cột, gặp kệ nào thì nhảy xuống dưới kệ đó.
private static func freeRow(x: CGFloat, below top: CGFloat, size: CGSize, in screen: CGRect, _ occupied: [CGRect]) -> CGFloat? {
    var y = top - size.height
    while y >= screen.minY {
        let frame = CGRect(x: x, y: y, width: size.width, height: size.height)
        guard let blocker = occupied.first(where: { !isFree(frame, of: [$0]) }) else { return y }
        y = blocker.minY - spacing - size.height
    }
    return nil
}

private static func isFree(_ frame: CGRect, of occupied: [CGRect]) -> Bool {
    let padded = frame.insetBy(dx: 1 - spacing, dy: 1 - spacing)
    return !occupied.contains { $0.intersects(padded) }
}
```

Thứ tự khi mở bằng phím tắt hoặc menu: góc màn hình nếu người dùng chọn góc, không thì `stacked`, không thì cạnh con trỏ (lệch 28 px, ưu tiên bên phải). Mở bằng lắc: cạnh con trỏ; chỗ đó đã có kệ thì lấy chỗ trống gần con trỏ nhất và không đè lên con trỏ. Mọi phép tính dùng `visibleFrame` của màn hình đang chứa con trỏ.

### 6.8 Tự đóng kệ trống

Nút chuột nhả ra **trước** khi kệ nhận được file. Đóng ngay lúc thấy nút đã nhả là mất file khỏi kệ. Phải thấy rảnh hai lần liên tiếp:

```swift
/// Kệ mở do lắc mà không thả gì vào thì tự biến mất.
func closeSoonIfUnused() {
    guard openedByGesture, isReusable else { return }
    closeIfStillEmpty(after: Self.settleTime, wasIdle: true) // chuột vừa nhả
}

/// Kệ mở bằng phím tắt hoặc menu mà để trống quá lâu thì tự biến mất.
private static let emptyLifetime: TimeInterval = 10
/// Nút chuột nhả ra trước khi kệ kịp nhận file, nên phải chờ một nhịp.
private static let settleTime: TimeInterval = 0.7

/// Hẹn giờ đóng kệ trống. Có file thả vào là `generation` đổi, việc hẹn giờ tự huỷ.
/// Đang kéo thì đợi. Chỉ đóng khi hai lần xem liên tiếp đều không có gì đang kéo.
private func closeIfStillEmpty(after delay: TimeInterval, wasIdle: Bool = false) {
    let token = generation
    DispatchQueue.main.asyncAfter(deadline: .now() + delay) { [weak self] in
        guard let self, self.generation == token, self.isReusable else { return }
        let isIdle = NSEvent.pressedMouseButtons == 0 && !self.view.isDragOver
        guard isIdle, wasIdle else {
            self.closeIfStillEmpty(after: Self.settleTime, wasIdle: isIdle)
            return
        }
        Log.write("kệ trống, tự đóng")
        self.close()
    }
}
```

Kệ mở bằng phím tắt hoặc menu mà đang trống thì gọi `closeIfStillEmpty(after: emptyLifetime - settleTime)` ngay sau khi hiện. Kệ mở bằng lắc thì gọi `closeSoonIfUnused()` khi nút chuột nhả ra.
`isReusable` nghĩa là kệ đang hiện, trống, chưa ghim và không chờ file nào. `isDragOver` bật ở `draggingEntered`, tắt ở `draggingExited` và `draggingEnded`. `generation` tăng mỗi khi có file thả vào, mở hoặc đóng kệ.

### 6.9 Các thao tác

- **Chia sẻ:** tạo `NSSharingServicePicker`, giữ tham chiếu mạnh, gọi `show(relativeTo:of:preferredEdge:)` ở `DispatchQueue.main.async` để menu ⋯ đóng trước. Trong `didChoose` thì `NSApp.activate`, để cửa sổ AirDrop hay Mail hiện lên trước.
- **ZIP:** gọi `/usr/bin/zip` với `-r -y -q -n <đuôi đã nén sẵn>`, chạy trong thư mục chứa file, tên file viết `./tên`, loại `*.DS_Store`. Không nén lại video và ảnh để file nặng vẫn nhanh. Hai file trùng tên thì chép một bản sang tên khác trước. Nén lỗi thì xoá file dở.
- **Đổi cỡ ảnh:** ImageIO, `CGImageSourceCreateThumbnailAtIndex` với `...WithTransform: true` để đúng chiều. Giữ định dạng gốc nếu ghi được, không thì PNG hoặc JPEG chất lượng 0,9.
- **Đọc chữ:** Vision `VNRecognizeTextRequest`, `.accurate`. Mã tiếng Việt khác nhau giữa các bản macOS, nên dò `supportedRecognitionLanguages()` theo phần đầu `vi`, `en`.
- **Đổi tên:** chỉ đổi chữ hoa/thường thì cho qua kiểm tra trùng tên, vì ổ đĩa Mac thường không phân biệt hoa thường.
- Việc lâu chạy ở `Task.detached`. Đang chạy thì không cho đóng kệ, để kết quả không bị mất.

### 6.10 Lưu và file tạm

- Kho kệ: `~/Library/Application Support/<bundle id>/shelves.json`, ghi kiểu `.atomic`, gộp các lần ghi trong 0,5 giây, ghi ngay khi thoát app. File hỏng thì bắt đầu lại từ đầu, không văng.
- Mỗi kệ lưu kèm ảnh bìa PNG 96 px, để menu hiện hình mà không phải đọc lại file gốc có thể đang ở ổ chưa cắm.
- Trường mới thêm vào bản ghi phải là optional, để đọc được kệ lưu từ bản cũ.
- File tạm nằm trong `Files/<UUID>/`, mỗi lần một thư mục riêng nên không trùng tên. Dọn khi mở app và mỗi lần đóng kệ: chỉ xoá thư mục tên UUID, không kệ nào còn nhớ, và đã hơn một ngày. Phải chờ một ngày vì app nhận (ví dụ CapCut) có thể vẫn đang dùng file tại chỗ đó.
- Kiểm tra file gốc ở luồng nền: ổ ngoài đang ngủ có thể mất vài giây. Khi nhận kết quả, không thêm lại mục đã bị bỏ trong lúc chờ.

### 6.11 Các phần nhỏ

- **Ngôn ngữ:** viết `tr("tiếng Việt", "English")` ngay tại chỗ dùng, nên không thể quên bản dịch.
- **Ngày giờ:** macOS viết tiếng Việt ngược thành "11:12 Hôm nay". Tạo hai `DateFormatter` riêng cho ngày và giờ rồi ghép tay. Giữ lại để dùng, vì tạo mới khá tốn.
- **Đếm theo loại:** dùng `UTType` từ đuôi file. Với thư mục phải truyền `conformingTo: .directory`, nếu không app và các gói khác bị đếm là thư mục.
- **Tự mở khi bật máy:** `SMAppService.mainApp`. Đọc trạng thái từ hệ thống, không tự lưu. Gặp `.requiresApproval` thì mở phần Login Items trong System Settings.
- **App không có menu chính** nên ⌘C, ⌘V, ⌘A không chạy trong ô đổi tên. Phải tự gắn một menu Edit vào `NSApp.mainMenu`.
- **SwiftUI:** dùng `ObservableObject` và `@ObservedObject`, tránh `@State`, để build được chỉ với Command Line Tools.

---

## 7. Giữ app nhẹ và nhanh

### Việc có tác dụng, kèm số đo

| Việc | Trước | Sau |
|---|---|---|
| Đưa nhật ký, chụp giao diện, đo tốc độ vào `#if DEV` | file chạy 698 KB | 630 KB |
| `strip -rSTx` thay cho `strip -Sx` | 630 KB | 572 KB |
| Ảnh hướng dẫn chuyển sang PNG 256 màu | 1.380 KB | 389 KB |
| Bỏ hai cỡ icon trùng nhau trong `.icns` (`ic13`, `ic14`) | 97 KB | 73 KB |
| Đóng gói `.dmg` kiểu `ULMO`, cộng các việc trên | 1.663 KB | 610 KB |
| Kéo 200 file: 3 file đầu có hình riêng, còn lại dùng icon chung theo loại | 41 ms | 1 ms |
| Dùng lại `DateFormatter` khi dựng 13 dòng menu | 11–14 ms | 3–5 ms |

### Việc phải giữ
- **Không hẹn giờ khi không cần.** Timer của `DragMonitor` chỉ chạy khi đang giữ chuột kéo, dày 60 lần/giây lúc có thể sắp lắc, thưa dần 20 rồi 10. Timer đi theo con trỏ chỉ chạy khi máy có từ hai màn hình.
- **Tạo muộn.** Danh sách từng file chỉ tạo khi người dùng mở nó. Cửa sổ Cài đặt chỉ tạo khi mở, đóng thì bỏ hẳn.
- **Không đọc file gốc trên luồng chính** nếu tránh được.
- **Hình thu nhỏ xin đúng cỡ hiển thị** (96 pt), không xin to hơn.

### Việc đã thử và không dùng
- **`-Osize`:** chỉ bớt 16 KB, mà kệ hiện chậm hơn (13–18 ms so với 9 ms).
- **Bỏ SwiftUI:** bớt 91 KB nhưng RAM không giảm, đổi lại phải viết lại toàn bộ phần Cài đặt.
- **Đừng tắt reflection metadata:** SwiftUI cần nó.

---

## 8. Build, ký và đóng gói

Build ra ngoài Documents để iCloud không đồng bộ hàng nghìn file tạm. Dưới đây là phần chính của `build.command`:

```bash
main() {
    set -e -o pipefail
    echo "== $(date '+%F %T') · macOS $(sw_vers -productVersion) · $(sysctl -n machdep.cpu.brand_string) =="
    if ! xcrun --find swift >/dev/null 2>&1; then
        echo "Chưa có Swift. Mở Terminal, chạy: xcode-select --install"
        return 1
    fi
    swift --version 2>&1

    # Build ngoài Documents để iCloud không đồng bộ hàng nghìn file tạm.
    local scratch="$HOME/Library/Caches/HAdropfile-build"
    local options=(-c release --arch arm64 --scratch-path "$scratch")
    swift build "${options[@]}" 2>&1
    local bin
    bin="$(swift build "${options[@]}" --show-bin-path)"

    echo "== Kiểm tra logic =="
    "$bin/HAdropfileChecks"

    echo "== Đóng gói =="
    local app="$scratch/HAdropfile.app"
    rm -rf "$app"
    mkdir -p "$app/Contents/MacOS" "$app/Contents/Resources"
    cp "$bin/HAdropfile" "$app/Contents/MacOS/"
    # -T bỏ ký hiệu Swift, -r giữ lại những gì hệ thống cần lúc chạy.
    strip -rSTx "$app/Contents/MacOS/HAdropfile"
    cp Resources/Info.plist "$app/Contents/"
    cp Resources/AppIcon.icns "$app/Contents/Resources/"
    xattr -cr "$app"
    codesign --force --sign - "$app" 2>&1
    echo "Kiến trúc: $(lipo -archs "$app/Contents/MacOS/HAdropfile") ·$(vtool -show-build "$app/Contents/MacOS/HAdropfile" | grep minos | tr -s ' ') · dung lượng: $(du -sh "$app" | cut -f1)"

    pkill -x HAdropfile && sleep 1 || true
    mkdir -p "$apps"
    rm -rf "$apps/HAdropfile.app" "$HOME/Applications/HAdropfile.app" "$HOME/Applications/HAdropfile Test.app" "$HOME/Library/Application Support/local.hadropfile.test"
    ditto "$app" "$apps/HAdropfile.app"
    open "$apps/HAdropfile.app"
    echo "Đã cài vào $apps/HAdropfile.app"
    sleep 2
    pgrep -x HAdropfile >/dev/null && echo "App đang chạy."
}
```

Và phần chính của `dong-goi.command`:

```bash
main() {
    set -e -o pipefail
    local app="$apps/HAdropfile.app"
    [ -d "$app" ] || { echo "Chưa có app. Chạy build.command trước."; return 1; }
    local version stage mount
    version="$(defaults read "$app/Contents/Info" CFBundleShortVersionString)"
    stage="$(mktemp -d)"
    mount="$(mktemp -d)"
    mkdir -p dist

    ditto "$app" "$stage/HAdropfile.app"
    ln -s /Applications "$stage/Applications"
    cp Resources/huong-dan/*.png "$stage/"
    cp Resources/huong-dan/*.png dist/
    # ULMO nén bằng LZMA, nhỏ hơn UDZO, mở được từ macOS 10.15.
    hdiutil create -volname "HAdropfile $version" -srcfolder "$stage" -fs HFS+ -format ULMO -ov dist/HAdropfile.dmg

    echo "== Kiểm tra file vừa đóng gói =="
    hdiutil verify -quiet dist/HAdropfile.dmg && echo "File .dmg nguyên vẹn"
    hdiutil attach -quiet -readonly -nobrowse -mountpoint "$mount" dist/HAdropfile.dmg
    ls "$mount"
    codesign --verify --deep --strict "$mount/HAdropfile.app" && echo "Chữ ký của app hợp lệ (ký nội bộ, chưa đăng ký với Apple)"
    echo "Phiên bản $version · $(lipo -archs "$mount/HAdropfile.app/Contents/MacOS/HAdropfile") ·$(vtool -show-build "$mount/HAdropfile.app/Contents/MacOS/HAdropfile" | grep minos | tr -s ' ')"
    echo "Gatekeeper: $(spctl -a -vv "$mount/HAdropfile.app" 2>&1 | head -1 | sed "s|$mount/||" || true)"
    hdiutil detach -quiet "$mount"
    rm -rf "$stage"
    ls -lh dist | awk 'NR>1 {print $5, $9, $10, $11, $12, $13, $14, $15}'
}
```

- **Ký nội bộ (ad-hoc)** là đủ để chạy. Chưa đăng ký với Apple thì máy khác sẽ chặn ở lần mở đầu tiên: System Settings → Privacy & Security → Open Anyway. Phải ghi rõ bước này trong ảnh hướng dẫn. Muốn hết cảnh báo cần tài khoản Apple Developer để ký và notarize.
- **Icon:** ô vuông bo góc nền cam, ba tờ giấy đứng trên một chiếc kệ nâu. Chỉ cần các cỡ 32, 64, 128, 256, 512, 1024 điểm ảnh, mỗi cỡ một bản.

---

## 9. Kiểm tra

**Tự động:** `HAdropfileChecks` có 103 kiểm tra, chạy mỗi lần build, sai một cái là dừng trước khi cài. Các nhóm cần có:

- Lắc: nhận đúng các kiểu lắc; không nhận kéo thẳng, kéo lố rồi chỉnh tay, đưa qua lại chậm, rung tay, lắc dọc, vẽ vòng tròn.
- Danh sách: 1, 20, 200 file; chống trùng; file đổi tên, di chuyển, bị xoá.
- Vị trí: luôn trong màn hình; mở 12 kệ với chuột ở mọi chỗ không chồng nhau; lấp chỗ trống; 4 góc.
- Quy tắc đóng, tên kệ, ngôn ngữ, lưu và đọc lại, đọc kệ bản cũ, dọn file tạm.
- Đổi tên, ZIP có file trùng tên và tên tiếng Việt, đổi cỡ, đọc chữ tiếng Việt.

**Bằng tay hoặc bằng công cụ điều khiển máy**, vì phần kéo thả không kiểm tra tự động được:

1. Kéo nhiều file, lắc, kệ hiện; thả vào; mở danh sách.
2. Kéo ra Finder kiểu di chuyển và kiểu copy: kệ đều đóng. Chọn "Chỉ khi file được chuyển đi" thì kiểu copy kệ phải ở lại.
3. Chọn 3 dòng rồi kéo, file trải thành lưới.
4. Nhấn ⌥⇧Space 7 lần: 3 cột thẳng hàng, không chồng.
5. Mở kệ trống rồi để yên: đóng sau khoảng 10 giây. Giữ file 13 giây rồi mới thả: vẫn nhận đủ.
6. Chia sẻ, nháy đúp, đổi tên, ZIP, mở lại kệ từ menu.

**Lưu ý khi giả lập chuột:** di chuyển nhiều bước nhỏ và nhúc nhích ngay trước khi nhả. Nhảy thẳng vào kệ sau khi đứng im lâu thì macOS không báo cho kệ là có file, dễ tưởng nhầm là lỗi app.

**Bản thử** phải dùng bundle id khác (cài đặt và kho kệ riêng), nhưng build và cắt gọn y như bản phát hành.

---

## 10. Bẫy đã gặp

| Hiện tượng | Nguyên nhân | Cách làm đúng |
|---|---|---|
| Kéo file ra thì cả kệ bị kéo theo | `isMovableByWindowBackground` giành thao tác chuột | Tắt nó, tự gọi `performDrag` ở vùng trống |
| File thả ra Finder nằm chồng một chỗ | Finder dùng vị trí lúc kéo | Trải lưới (6.5) |
| Kệ không hiện dù lắc rõ ràng | Ngưỡng đoán theo cảm giác | Đo nhịp tay thật rồi chỉnh (6.2) |
| Bấm Chia sẻ không có gì xảy ra | `standardShareMenuItem` không chạy từ cửa sổ nổi | Tự gọi `picker.show` (6.9) |
| Kệ đóng đúng lúc thả file | Nút chuột nhả trước khi file tới | Hai lần rảnh liên tiếp (6.8) |
| Người dùng tưởng app lỗi vì kéo ra xong kệ không tắt | Mặc định chỉ đóng khi file được chuyển đi, mà thả vào app khác là copy | Mặc định "Luôn đóng" |
| Các kệ chồng lên nhau | Chỉ thử vài chỗ quanh con trỏ | Thuật toán xếp cột (6.7) |
| File trong kệ ghim bị nhân đôi sau khi chuyển đi | Đường dẫn cũ chưa cập nhật | Kiểm tra lại trước khi thêm |
| Menu ghi "11:12 Hôm nay" | macOS ghép ngày giờ tiếng Việt ngược | Ghép tay (6.11) |
| App bị đếm là thư mục | `UTType` mặc định hiểu là file | Truyền `conformingTo: .directory` |
| Người dùng không thấy app trong Applications | Cài vào `~/Applications` | Cài vào `/Applications`, chỉ dùng thư mục riêng khi không có quyền ghi |
| Không tìm thấy file vừa build | Thư mục build đổi theo bản Swift | Hỏi bằng `swift build --show-bin-path` |
| Bấm đúp script hai lần làm hỏng lượt build | Hai lượt chạy cùng lúc | Dùng thư mục khoá |

---

## 11. Thứ tự làm

1. Tạo Package, Info.plist, `build.command`. Build được app rỗng chỉ có icon trên thanh menu.
2. Viết Core và Checks: lắc, danh sách file, vị trí. Kiểm tra phải đạt hết.
3. `DragMonitor` và `ShelfPanel`: lắc thì hiện kệ trống. Thử thật trước khi đi tiếp, vì đây là phần rủi ro nhất.
4. Nhận file, kéo ra, quy tắc đóng.
5. Danh sách, hình thu nhỏ, tự tìm lại file.
6. Nhiều kệ, ghim, lưu và khôi phục, menu.
7. Ảnh, link, chữ, file hẹn giao, clipboard, phím tắt.
8. Các thao tác file, xem nhanh, chia sẻ.
9. Cài đặt 3 thẻ, hai ngôn ngữ, tự mở khi bật máy.
10. Đo và cắt gọn theo mục 7. Đo trước rồi mới sửa.
11. Đóng gói, làm ảnh hướng dẫn, thử cài trên máy khác.

---

## 12. Tự chấm trước khi giao

- [ ] Đủ mọi mã: M1–M5, N1–N4, K1–K5, R1–R4, D1–D2, V1–V4, T1–T7, B1–B3, và 3 thẻ Cài đặt đúng mặc định.
- [ ] Không vi phạm luật nào ở mục 2.
- [ ] Kiểm tra tự động đạt 100%.
- [ ] Sáu bước thử thật ở mục 9 đều đạt.
- [ ] Đo lại đủ các chỉ số ở mục 1, nằm trong giới hạn.
- [ ] Đổi ngôn ngữ thì mọi chữ đổi theo, kể cả kệ đang mở.
- [ ] Bản phát hành không chứa nhật ký hay công cụ thử.
- [ ] Nói rõ với người dùng phần nào đã thử thật, phần nào chưa.

---

## 13. Chưa có và chưa thử

**Không làm trong bản này:** tải lên mạng, tự chọn phím tắt, gắn kệ vào mép màn hình, theo dõi thư mục, kệ ở notch, Shortcuts, ký và notarize với Apple.

**Có trong app nhưng chưa thử thật:** kéo từ Chrome, Zalo, CapCut, Photos, Mail; app toàn màn hình; máy có hai màn hình; cài trên máy Mac thứ hai; macOS 15 và 26; chip M2 trở lên; nút "Copy chữ trong ảnh" trên giao diện (phần đọc chữ đã qua kiểm tra tự động).

**Giới hạn đã biết:** mở danh sách của một kệ có thể che kệ nằm ngay bên dưới; thu lại là hết.
