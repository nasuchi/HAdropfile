# Guide for AI agents: rebuild the HAdropfile app

This document has what an AI needs to write an app like HAdropfile 0.6.4: every feature, light, fast, and safe with the user's files.
The code blocks are taken from the running app, with comments and log messages translated. If you also have the `Sources` folder, prefer the code there.

**How to read it:** follow the order in section 11. Before you write a part, read its entry in "Pitfalls" (section 10). When you finish, grade yourself with section 12.

---

## 1. What the app does

A temporary shelf for collecting files on a Mac. While dragging files, the user shakes the mouse and a small panel appears next to the pointer. They drop the files on it, go to another folder or app, and drag them out.
The app lives only in the menu bar. It has no Dock icon.

- **Machine:** Apple silicon Mac (arm64), macOS 15 or later.
- **Interface languages:** Vietnamese and English, switchable without relaunching.
- **Build tools:** Command Line Tools only. No Xcode, no third-party libraries.

### Budget to stay within

| Metric | Limit | Measured in 0.6.4 (M1 Pro, macOS 27.3) |
|---|---|---|
| App size | under 1 MB | 661 KB |
| `.dmg` installer, including 2 guide images | under 1 MB | 610 KB |
| Memory in the background | under 25 MB | 14 MB |
| CPU when nothing is being dragged | close to 0 | 0.02 s of CPU time in 20 s |
| From the start of a shake to its detection (Faster setting, sample data) | under 0.25 s | 0.18 s |
| Creating and showing a shelf | under 60 ms | first shelf 47 ms, later shelves 17 ms |

---

## 2. Safety rules that must never be broken

1. **The shelf holds references only** (path and bookmark). It never copies files the user drops on it and never deletes an original.
2. **Never return `.move` when accepting a drop.** Returning `.move` lets the source app delete the original.
3. **Renaming never overwrites** another file. ZIP and image resizing create new files and leave the originals alone.
4. **Never ask for Accessibility permission.** Every feature below works without it.
5. **Never trigger an iCloud download** just to draw a thumbnail.
6. **Logs (if any) contain counts only**, never file names or paths.
7. **No network.** The app sends nothing anywhere. Text recognition runs on the Mac.

---

## 3. Architecture

Swift, with AppKit for the shelf and menu. SwiftUI is used only for the Settings window.

| Target | Role |
|---|---|
| `HAdropfileCore` | Pure logic with no interface, testable automatically |
| `HAdropfile` | The app |
| `HAdropfileChecks` | Command-line test program, because Command Line Tools don't include XCTest |

| Core file | Job |
|---|---|
| `ShakeDetector` | Detects a shake from a series of pointer positions |
| `ShelfStore` | `ShelfItem` and the file list: add, remove, recheck, avoid duplicates |
| `ShelfArchive` | Shelf records, saving to disk, 10 recent shelves, temporary file folder |
| `ShelfNaming` | Shelf names and counts such as "5 videos" |
| `ShelfRules` | Close rules, double-click action, corner positions |
| `Placement` | Where shelves go, and the file grid when dragging out |
| `DroppedContent` | Writes images, links and text to files |
| `FileActions` | Rename, ZIP, resize images, read text |
| `Language` | `tr("tiếng Việt", "English")` |

| App file | Job |
|---|---|
| `App`, `AppDelegate` | Launch, menu bar icon and menu |
| `DragMonitor` | Watches the mouse system-wide |
| `HotKeys` | System-wide shortcuts |
| `ShelfManager` | All shelves: open, reopen, save |
| `ShelfController` | The life of one shelf |
| `ShelfPanel`, `ShelfView` | Shelf window and interface, accepting drops |
| `DragOut`, `FileListView` | Dragging out from the stack and from the list |
| `DropReader` | Reads dropped content |
| `ShelfActions`, `PreviewWindow` | Actions menu, Quick Look |
| `Thumbnails`, `MenuImage` | Thumbnails |
| `Preferences`, `Settings`, `LoginItem` | Settings |
| `Diagnostics`, `Bench` | Developer tools, **not included in the release build** |

### Package.swift

```swift
// swift-tools-version:6.0
import PackageDescription

// HADROPFILE_DEV=1: developer build with logging, interface snapshots and benchmarks.
// The release build contains none of that.
let settings: [SwiftSetting] = Context.environment["HADROPFILE_DEV"] != nil ? [.define("DEV")] : []

let package = Package(
    name: "HAdropfile",
    platforms: [.macOS(.v15)],
    targets: [
        // Pure logic with no interface, testable on its own.
        .target(name: "HAdropfileCore"),
        // App.
        .executableTarget(name: "HAdropfile", dependencies: ["HAdropfileCore"], swiftSettings: settings),
        // Command-line checks (Command Line Tools don't include XCTest).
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

`LSUIElement` keeps the app in the menu bar only. For an app with another name, change the name and `CFBundleIdentifier`.

---

## 4. Feature list

Build all of them. The codes in parentheses are used for checking in section 12.

### Opening a shelf
- **(M1) Shake:** while dragging anything, shake left and right. One drag opens one shelf at most. If an empty, unpinned shelf is already open, reuse it.
- **(M2) Shift:** pressing Shift while dragging also opens a shelf. Can be turned off.
- **(M3) Shortcuts:** ⌥⇧Space opens a new shelf, ⌥⇧A opens one from the clipboard. Can be turned off.
- **(M4) Menu:** "New Shelf" and "New Shelf From Clipboard". The clipboard item is dimmed when the clipboard has nothing usable.
- **(M5) Ignored apps:** a list of apps whose drags the shelf ignores.

### Accepting content
- **(N1)** Files, folders, several at once. Dropping a file that is already there doesn't duplicate it.
- **(N2)** File promises from Photos, Mail and browsers. Show "Receiving files…" while waiting.
- **(N3)** Images become `.png`/`.jpg`, links become `.webloc`, text becomes `.txt` named after its first line. Text that is only an http/https address counts as a link.
- **(N4)** Files can be dragged from one shelf to another.

### On the shelf
- **(K1)** A stack of 3 thumbnails and a count by kind ("5 videos", "3 images", "7 files"). Clicking the count opens the file list.
- **(K2)** List: select several with ⌘ or ⇧, a remove button per file, Space for Quick Look.
- **(K3)** Close, pin and ⋯ buttons. Drag the empty area at the top to move the shelf.
- **(K4)** If an original is renamed or moved, find it again. If it is gone, dim it and show "not found".
- **(K5)** Double-click: Quick Look (default), show in Finder, or open. Applies to the stack and to each row.

### Dragging out
- **(R1)** Drag the stack to take everything, or drag the selected rows. Dropped in Finder, files spread into a grid instead of piling up.
- **(R2)** Same disk moves, another disk copies, Option forces a copy, like Finder. There is an "Always copy" option.
- **(R3)** What happens after dragging out: *always close* (default), *only when files are moved*, *never close*. If the shelf is pinned, or Shift is held while dropping, the files always stay.
- **(R4)** If the destination refuses the drop, the files stay on the shelf.

### Closing
- **(D1)** A shelf opened by shaking closes 0.7 s after the mouse is released with nothing dropped on it.
- **(D2)** An empty shelf opened by shortcut or menu closes after 10 s. It waits while a drag is in progress. This doesn't apply to pinned shelves or shelves that have held a file.

### Several shelves
- **(V1)** Shelves opened by shortcut or menu line up below the first one, then in the next column to the right, then to the left when the right side is full. If a shelf in the middle is closed, the next one fills the gap. Shelves never overlap while there is room.
- **(V2)** Position option: near the pointer (default) or one of the 4 corners. Shelves opened by shaking always appear near the pointer and avoid other shelves.
- **(V3)** After quitting and reopening the app, open shelves return to their places. Remember the 10 most recently closed shelves and every pinned shelf.
- **(V4)** Option for shelves to follow the pointer to another display.

### Actions (⋯ button or right-click)
With rows selected, actions apply to those rows only. Otherwise they apply to the whole shelf.
- **(T1)** Quick Look: Space or Esc closes it, left and right arrows switch files.
- **(T2)** Open (ask first above 10 files), Show in Finder.
- **(T3)** Share: the macOS share panel (AirDrop, Mail, Messages…).
- **(T4)** Rename the original, keep its extension, block taken and invalid names.
- **(T5)** Compress to ZIP and add it to the shelf.
- **(T6)** Resize images: longest side 1920, 1080 or 720 px, or 50%. Skip images that are already smaller, and animated images.
- **(T7)** Copy text from images, in Vietnamese and English.

### Menu bar menu
- **(B1)** Up to 3 pinned shelves, 3 recent shelves, and "All Shelves". Each row has an image, the shelf name, and a second line such as "Today, 13:36 · 5 videos".
- **(B2)** Shelf name: one file uses the file name; several files from one folder use the folder name; otherwise count by kind. Skip generic folders (Desktop, Documents, Downloads, Movies, Music, Pictures, Public, the home folder, a volume's root, the app's temporary folders).
- **(B3)** Close all shelves, clear recent shelves, turn shaking on or off, Settings, Quit.

### Settings: 3 tabs

| Tab | Setting | Default |
|---|---|---|
| Opening | Shake the mouse to open a shelf | On |
| | Shelf appears: Slower, Medium, Faster | Faster |
| | Shake sensitivity: Low, Medium, High | Medium |
| | Press Shift to open a shelf | On |
| | Shortcuts | On |
| | Shelf position | Near the pointer |
| | Ignored apps | None |
| Shelf | Close on drag out | Always |
| | Always copy | Off |
| | Double-click files | Quick Look |
| | Shelf follows the pointer to other displays | Off |
| General | Language: System, Tiếng Việt, English | System |
| | Open at login | Off |

---

## 5. Shelf interface

| Part | Value |
|---|---|
| Width × height when compact | 220 × 200 |
| Top bar | 30 high: close button on the left, pin and ⋯ on the right |
| Stack | 126 high, each image up to 92, rotated 0°, −7°, 7°, with a shadow |
| Count line | 24 high, 13 pt medium, with an arrow |
| List | rows 36 high, up to 6 rows, then scroll |
| Background | `NSVisualEffectView`, `.popover`, corner radius 16, border 1; accent border 2.5 while files are dragged over it |
| Empty shelf | dashed outline, tray icon, "Drop files here" |
| Show and hide | fade over 0.06 s and 0.15 s |

When the list opens, keep the top edge in place and let the shelf grow downward. Save the shelf's position by its top edge, because shelves always reopen compact.

---

## 6. The hard parts, with code

### 6.1 Knowing that the user is dragging a file

No API reports "someone is dragging a file in another app". Instead, listen to mouse events system-wide and compare the drag pasteboard's `changeCount` with its value at mouse down. If it changed, real content is being dragged, not a text selection or a window.

- Read the position on **every mouse event** to react early, **plus a timer**, because not every app emits enough events during a drag.
- Users often shake at once, before the source app has written to the pasteboard. Remember that early shake for 0.4 s.
- `Log.write` is logging that exists only in the developer build. You can drop it.
- The button can be released without an event, so the timer must check `NSEvent.pressedMouseButtons` itself.

```swift
private enum Phase {
    /// `idle`: dragging for a while with no content, so probably selecting text or moving a window.
    case waiting, idle, draggingContent, done

    /// Sample densely only when a shake may be coming, and sparsely otherwise to save battery.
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
/// A shake that happened before the source app said what is being dragged.
private var earlyShake: TimeInterval?
private var recorded: [MouseSample] = [] // used only when logging is on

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
        Log.write("mouse up; \(rhythm.turns) turns, fastest three within "
            + (rhythm.fastestThree.map { String(format: "%.2f s", $0) } ?? "(fewer than 3)"))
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
        // After a long drag of something we can't accept, stop asking, to save CPU for the app in use.
        if phase == .idle, count == rejected { return }
        guard count != baseline, DropReader.accepts(dragPasteboard.types ?? []) else {
            if count != baseline { rejected = count }
            if phase == .waiting, now - dragStart > 2 { enter(.idle) }
            return
        }
        guard !isSourceIgnored else {
            Log.write("drag from an ignored app")
            enter(.done)
            return
        }
        Log.write("content drag detected \(elapsed(now)) after the drag began")
        enter(.draggingContent)
        if let earlyShake, now - earlyShake < 0.4 { open(at: point, "early shake", now) }
    case .draggingContent:
        if addSample(point, at: now) {
            open(at: point, "shake", now)
        } else if shiftPressed {
            open(at: point, "Shift key", now)
        }
    case .done:
        break
    }
}
```

To find the source app for the ignore list: find the topmost layer-0 window at the mouse-down point with `CGWindowListCopyWindowInfo`, then turn its PID into a bundle id. If there is no window, it is Finder (the desktop). Do this only when the ignore list isn't empty.

### 6.2 Detecting a shake

A point counts as a "turn" only once the pointer has moved back at least `minSwing`, so a few pixels of hand tremor don't count.
`MouseSample` has `time`, `x`, `y`. `ShakeConfig` has `window`, `minReversals`, `minSwing`, `minSpeed`, taken from the two tables below.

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

    /// Adds a sample. Returns `true` at the moment a shake is recognized.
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
            // Stroke too slow or too vertical: start counting again from here.
            if dx / dt < config.minSpeed || dy > dx * 1.5 {
                turns.removeAll()
            }
        }
        turns.append(turn)
    }
}
```

| Speed setting | Turns | Within | Minimum speed per stroke |
|---|---|---|---|
| Faster | 2 | 0.5 s | 350 px/s |
| Medium | 3 | 0.9 s | from sensitivity |
| Slower | 4 | 1.2 s | from sensitivity |

| Sensitivity | Minimum stroke | Minimum speed | Time window multiplier |
|---|---|---|---|
| Low | 60 px | 300 px/s | × 0.9 |
| Medium | 30 px | 150 px/s | × 1 |
| High | 20 px | 80 px/s | × 1.3 (Faster: × 1.1) |

Use the larger minimum speed of the two tables. Real users shake very fast, about 0.1 s per stroke, so don't tune thresholds by feel: record real mouse data and test against it.

### 6.3 A floating window that doesn't steal focus

```swift
/// Floats over every Space and full-screen app without taking focus from the app in use.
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
        // ShelfView and StackView call performDrag themselves to move the shelf, so it doesn't compete with dragging files.
        isMovableByWindowBackground = false
        isReleasedWhenClosed = false
        isOpaque = false
        backgroundColor = .clear
        hasShadow = true
        animationBehavior = .none
        title = "HAdropfile"
    }

    // Borderless windows don't take keys by default; the file list needs them for multiple selection.
    override var canBecomeKey: Bool { true }
}
```

Show it with `orderFrontRegardless()`. Every view must return `true` from `acceptsFirstMouse(for:)`, otherwise the first click is swallowed because the app isn't active.

### 6.4 Accepting drops

```swift
private func acceptedOperation(_ info: NSDraggingInfo) -> NSDragOperation {
    // Don't accept files being dragged out of this same shelf.
    // Dragging from another shelf is fine.
    if let source = info.draggingSource, source as? NSView === stack || list?.owns(source) == true { return [] }
    let offered = info.draggingSourceOperationMask
    // Never return .move: the shelf holds references only, and the source must not delete the file.
    for operation in [NSDragOperation.copy, .link, .generic] where offered.contains(operation) {
        return operation
    }
    return []
}
```

Read the content in this order: real files, file promises, image, link, text. An image dragged from a browser often carries an image, a link and text at the same time.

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
        // Finder may pass file:///.file/id=…, which must be turned into a real path.
        return objects.compactMap { ($0 as? NSURL)?.filePathURL }
    }

    /// Files that don't exist yet; the source app writes them on request (Photos, Mail, browser images).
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

File promises: call `receivePromisedFiles(atDestination:)` with a folder of their own. If no file arrives, fall back to the image, link or text that is available.

### 6.5 Dragging out

- `NSDraggingSource` returns `[.copy, .move]`, or `.copy` when "Always copy" is on. macOS decides from the disk and the Option key.
- The pasteboard writer is `url as NSURL`.
- Start the drag once the pointer has moved more than 3 px. Recheck the originals first.
- The result arrives in `draggingSession(_:endedAt:operation:)`. Empty means refused, so keep the files.
- Finder places icons at their relative positions during the drag, so spread them into a grid:

```swift
public static func gridOffset(index: Int, count: Int, spacing: CGFloat = 112) -> CGVector {
    let columns = max(1, min(6, Int(Double(count).squareRoot().rounded(.up))))
    return CGVector(dx: CGFloat(index % columns) * spacing, dy: CGFloat(index / columns) * spacing)
}
```

- With `NSTableView`, the table adjusts the frames again after `willBeginAt`, so spread the grid once at once and again in `DispatchQueue.main.async`.
- The destination may finish moving files a little after the drop. If the files stay on the shelf, recheck after 1.5 s to update their paths.

### 6.6 System-wide shortcuts

Use Carbon, because it needs no Accessibility permission.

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
            Log.write("could not register shortcut \(key.rawValue), code \(status)")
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

Registration can fail because another app holds the keys. Show a shortcut in the menu only when its registration succeeded.

### 6.7 Arranging shelves without overlap

`spacing` is 12 px. Coordinates are AppKit style: the origin is at the bottom left and `y` grows upward. `occupied` holds the frames of the open shelves in the order they were opened.

```swift
/// A shelf opened by shortcut or menu while others are open: line up below the first shelf,
/// then in the next column to the right, then to the left when the right side is full.
/// Returns nil if this screen has no shelf yet, or is full.
public static func stacked(size: CGSize, in screen: CGRect, after occupied: [CGRect]) -> CGPoint? {
    guard let first = occupied.first(where: { screen.contains(CGPoint(x: $0.midX, y: $0.midY)) }) else { return nil }
    let step = size.width + spacing
    var columns = [first.minX]
    columns += stride(from: first.minX + step, through: screen.maxX - size.width, by: step)
    columns += stride(from: first.minX - step, through: screen.minX, by: -step)

    // If the first shelf is low, later columns start higher so each still fits at least 3 shelves.
    let highest = screen.maxY - spacing
    let top = min(highest, max(first.maxY, screen.minY + 3 * size.height + 2 * spacing))
    for (index, x) in columns.enumerated() {
        if let y = freeRow(x: x, below: index == 0 ? first.maxY : top, size: size, in: screen, occupied) { return CGPoint(x: x, y: y) }
    }
    // Full below: use the free space above.
    for x in columns {
        if let y = freeRow(x: x, below: highest, size: size, in: screen, occupied) { return CGPoint(x: x, y: y) }
    }
    return nil
}

/// Walks down a column from `top`, jumping below any shelf in the way.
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

Order for shortcut and menu: the chosen screen corner if there is one, else `stacked`, else near the pointer (28 px away, right side first). For shaking: near the pointer; if a shelf is already there, take the free spot closest to the pointer without covering it. All math uses the `visibleFrame` of the screen that contains the pointer.

### 6.8 Closing empty shelves

The mouse button is released **before** the shelf receives the file. Closing as soon as the button is up would lose the file from the shelf. Require two idle checks in a row:

```swift
/// A shelf opened by shaking goes away if nothing is dropped on it.
func closeSoonIfUnused() {
    guard openedByGesture, isReusable else { return }
    closeIfStillEmpty(after: Self.settleTime, wasIdle: true) // the button was just released
}

/// A shelf opened by shortcut or menu goes away if it stays empty too long.
private static let emptyLifetime: TimeInterval = 10
/// The button is released before the shelf gets the file, so wait a beat.
private static let settleTime: TimeInterval = 0.7

/// Schedules closing an empty shelf. A dropped file changes `generation`, which cancels it.
/// Waits during a drag. Closes only after two checks in a row see nothing being dragged.
private func closeIfStillEmpty(after delay: TimeInterval, wasIdle: Bool = false) {
    let token = generation
    DispatchQueue.main.asyncAfter(deadline: .now() + delay) { [weak self] in
        guard let self, self.generation == token, self.isReusable else { return }
        let isIdle = NSEvent.pressedMouseButtons == 0 && !self.view.isDragOver
        guard isIdle, wasIdle else {
            self.closeIfStillEmpty(after: Self.settleTime, wasIdle: isIdle)
            return
        }
        Log.write("empty shelf, closing")
        self.close()
    }
}
```

An empty shelf opened by shortcut or menu calls `closeIfStillEmpty(after: emptyLifetime - settleTime)` right after it appears. A shelf opened by shaking calls `closeSoonIfUnused()` when the button is released.
`isReusable` means the shelf is visible, empty, unpinned and not waiting for any file. `isDragOver` turns on in `draggingEntered` and off in `draggingExited` and `draggingEnded`. `generation` goes up whenever files are dropped or the shelf opens or closes.

### 6.9 Actions

- **Share:** create an `NSSharingServicePicker`, keep a strong reference, and call `show(relativeTo:of:preferredEdge:)` in `DispatchQueue.main.async` so the ⋯ menu closes first. In `didChoose`, call `NSApp.activate` so the AirDrop or Mail window comes to the front.
- **ZIP:** run `/usr/bin/zip` with `-r -y -q -n <already compressed extensions>` in the files' folder, write names as `./name`, and exclude `*.DS_Store`. Don't recompress video and images, so large files stay fast. If two files share a name, first copy one under another name. If zipping fails, delete the partial file.
- **Resizing images:** ImageIO, `CGImageSourceCreateThumbnailAtIndex` with `...WithTransform: true` for the right orientation. Keep the original format if it can be written, else use PNG, or JPEG at quality 0.9.
- **Reading text:** Vision `VNRecognizeTextRequest`, `.accurate`. The Vietnamese language code differs between macOS versions, so match `supportedRecognitionLanguages()` by the prefixes `vi` and `en`.
- **Renaming:** let a change of letter case only pass the "name taken" check, because Mac disks are usually case-insensitive.
- Run slow work in `Task.detached`. Don't let the shelf close while it runs, so the result isn't lost.

### 6.10 Saving and temporary files

- Shelf archive: `~/Library/Application Support/<bundle id>/shelves.json`, written with `.atomic`, writes grouped within 0.5 s, and written at once when the app quits. If the file is damaged, start fresh instead of crashing.
- Save a 96 px PNG cover with each shelf, so the menu can show an image without reading an original that may be on an unplugged disk.
- Fields added to the record later must be optional, so shelves saved by older versions still load.
- Temporary files live in `Files/<UUID>/`, one folder each time, so names never clash. Clean up at launch and whenever a shelf closes: delete only UUID-named folders that no shelf remembers and that are more than a day old. The one-day wait is there because the receiving app (CapCut, for example) may still be using the file in place.
- Check originals on a background thread: a sleeping external disk can take seconds. When the result arrives, don't add back items removed in the meantime.

### 6.11 Smaller points

- **Languages:** write `tr("tiếng Việt", "English")` right where the text is used, so a translation can't be forgotten.
- **Dates:** in Vietnamese, macOS writes the time before the day ("11:12 Hôm nay"). Create separate `DateFormatter`s for day and time and join them yourself. Keep them, because creating them is fairly expensive.
- **Counting by kind:** use `UTType` from the file extension. For folders pass `conformingTo: .directory`, otherwise apps and other packages are counted as folders.
- **Open at login:** `SMAppService.mainApp`. Read the state from the system and don't store it yourself. On `.requiresApproval`, open Login Items in System Settings.
- **The app has no main menu**, so ⌘C, ⌘V and ⌘A don't work in the rename field. Attach an Edit menu to `NSApp.mainMenu`.
- **SwiftUI:** use `ObservableObject` and `@ObservedObject` and avoid `@State`, so it builds with Command Line Tools alone.

---

## 7. Keeping the app light and fast

### What worked, with measurements

| Change | Before | After |
|---|---|---|
| Put logging, snapshots and benchmarks behind `#if DEV` | 698 KB executable | 630 KB |
| `strip -rSTx` instead of `strip -Sx` | 630 KB | 572 KB |
| Guide images converted to 256-color PNG | 1,380 KB | 389 KB |
| Removed two duplicate sizes from the `.icns` (`ic13`, `ic14`) | 97 KB | 73 KB |
| `.dmg` in `ULMO` format, plus the changes above | 1,663 KB | 610 KB |
| Dragging 200 files: own images for the first 3, shared icons by type for the rest | 41 ms | 1 ms |
| Reusing `DateFormatter` when building 13 menu rows | 11–14 ms | 3–5 ms |

### What to keep doing
- **No timers unless needed.** `DragMonitor`'s timer runs only while the mouse is dragging: 60 times a second when a shake may be coming, then 20, then 10. The follow-the-pointer timer runs only with two or more displays.
- **Create late.** Build the file list only when the user opens it. Build the Settings window only when it opens, and discard it on close.
- **Don't read originals on the main thread** when you can avoid it.
- **Ask for thumbnails at display size** (96 pt), no larger.

### Tried and rejected
- **`-Osize`:** saves only 16 KB, and shelves appear more slowly (13–18 ms instead of 9 ms).
- **Removing SwiftUI:** saves 91 KB but no memory, and means rewriting all of Settings.
- **Don't disable reflection metadata:** SwiftUI needs it.

---

## 8. Building, signing and packaging

Build outside Documents so iCloud doesn't sync thousands of temporary files. This is the main part of `build.command`:

```bash
main() {
    set -e -o pipefail
    echo "== $(date '+%F %T') · macOS $(sw_vers -productVersion) · $(sysctl -n machdep.cpu.brand_string) =="
    if ! xcrun --find swift >/dev/null 2>&1; then
        echo "Swift is missing. Open Terminal and run: xcode-select --install"
        return 1
    fi
    swift --version 2>&1

    # Build outside Documents so iCloud doesn't sync thousands of temporary files.
    local scratch="$HOME/Library/Caches/HAdropfile-build"
    local options=(-c release --arch arm64 --scratch-path "$scratch")
    swift build "${options[@]}" 2>&1
    local bin
    bin="$(swift build "${options[@]}" --show-bin-path)"

    echo "== Logic checks =="
    "$bin/HAdropfileChecks"

    echo "== Packaging =="
    local app="$scratch/HAdropfile.app"
    rm -rf "$app"
    mkdir -p "$app/Contents/MacOS" "$app/Contents/Resources"
    cp "$bin/HAdropfile" "$app/Contents/MacOS/"
    # -T removes Swift symbols, -r keeps what the system needs at run time.
    strip -rSTx "$app/Contents/MacOS/HAdropfile"
    cp Resources/Info.plist "$app/Contents/"
    cp Resources/AppIcon.icns "$app/Contents/Resources/"
    xattr -cr "$app"
    codesign --force --sign - "$app" 2>&1
    echo "Architecture: $(lipo -archs "$app/Contents/MacOS/HAdropfile") ·$(vtool -show-build "$app/Contents/MacOS/HAdropfile" | grep minos | tr -s ' ') · size: $(du -sh "$app" | cut -f1)"

    pkill -x HAdropfile && sleep 1 || true
    mkdir -p "$apps"
    rm -rf "$apps/HAdropfile.app" "$HOME/Applications/HAdropfile.app" "$HOME/Applications/HAdropfile Test.app" "$HOME/Library/Application Support/local.hadropfile.test"
    ditto "$app" "$apps/HAdropfile.app"
    open "$apps/HAdropfile.app"
    echo "Installed in $apps/HAdropfile.app"
    sleep 2
    pgrep -x HAdropfile >/dev/null && echo "The app is running."
}
```

And the main part of `dong-goi.command` (the packaging script):

```bash
main() {
    set -e -o pipefail
    local app="$apps/HAdropfile.app"
    [ -d "$app" ] || { echo "No app yet. Run build.command first."; return 1; }
    local version stage mount
    version="$(defaults read "$app/Contents/Info" CFBundleShortVersionString)"
    stage="$(mktemp -d)"
    mount="$(mktemp -d)"
    mkdir -p dist

    ditto "$app" "$stage/HAdropfile.app"
    ln -s /Applications "$stage/Applications"
    cp Resources/huong-dan/*.png "$stage/"
    cp Resources/huong-dan/*.png dist/
    # ULMO uses LZMA, is smaller than UDZO, and opens on macOS 10.15 or later.
    hdiutil create -volname "HAdropfile $version" -srcfolder "$stage" -fs HFS+ -format ULMO -ov dist/HAdropfile.dmg

    echo "== Checking the package =="
    hdiutil verify -quiet dist/HAdropfile.dmg && echo "The .dmg is intact"
    hdiutil attach -quiet -readonly -nobrowse -mountpoint "$mount" dist/HAdropfile.dmg
    ls "$mount"
    codesign --verify --deep --strict "$mount/HAdropfile.app" && echo "The app's signature is valid (ad hoc, not notarized by Apple)"
    echo "Version $version · $(lipo -archs "$mount/HAdropfile.app/Contents/MacOS/HAdropfile") ·$(vtool -show-build "$mount/HAdropfile.app/Contents/MacOS/HAdropfile" | grep minos | tr -s ' ')"
    echo "Gatekeeper: $(spctl -a -vv "$mount/HAdropfile.app" 2>&1 | head -1 | sed "s|$mount/||" || true)"
    hdiutil detach -quiet "$mount"
    rm -rf "$stage"
    ls -lh dist | awk 'NR>1 {print $5, $9, $10, $11, $12, $13, $14, $15}'
}
```

- **Ad-hoc signing** is enough to run. Without notarization, another Mac blocks the first launch: System Settings → Privacy & Security → Open Anyway. Explain this step in the guide image. Removing the warning takes an Apple Developer account to sign and notarize the app.
- **Icon:** a rounded orange square with three sheets of paper standing on a brown shelf. It needs only 32, 64, 128, 256, 512 and 1024 pixel sizes, one of each.

---

## 9. Testing

**Automated:** `HAdropfileChecks` has 103 checks. It runs on every build, and one failure stops the build before installing. Groups to cover:

- Shake: accepts the different ways of shaking; rejects a straight drag, overshooting and correcting, slow back-and-forth, tremor, vertical shaking and circles.
- List: 1, 20 and 200 files; no duplicates; files renamed, moved and deleted.
- Placement: always on screen; 12 shelves never overlap wherever the pointer is; gaps get filled; the 4 corners.
- Close rules, shelf names, languages, saving and loading, loading shelves from older versions, cleaning temporary files.
- Rename, ZIP with duplicate and Vietnamese names, resize, reading Vietnamese text.

**By hand or with a computer-control tool**, because drag and drop can't be tested automatically:

1. Drag several files, shake, a shelf appears; drop them; open the list.
2. Drag out to Finder as a move and as a copy: the shelf closes both times. With "Only when files are moved", the shelf must stay after a copy.
3. Select 3 rows and drag them; the files spread into a grid.
4. Press ⌥⇧Space 7 times: 3 aligned columns, no overlap.
5. Open an empty shelf and leave it: it closes after about 10 s. Hold a file for 13 s before dropping it: the shelf still receives it.
6. Share, double-click, rename, ZIP, reopen a shelf from the menu.

**When simulating the mouse:** move in many small steps and nudge the pointer right before releasing. If the pointer jumps straight onto the shelf after a long pause, macOS doesn't tell the shelf about the file, which is easy to mistake for an app bug.

**The test build** must use a different bundle id (its own settings and shelf archive) but be built and stripped exactly like the release.

---

## 10. Pitfalls we hit

| Symptom | Cause | What to do |
|---|---|---|
| Dragging a file out moves the whole shelf | `isMovableByWindowBackground` takes over the mouse | Turn it off and call `performDrag` yourself in empty areas |
| Files dropped in Finder pile up in one spot | Finder uses their positions during the drag | Spread them into a grid (6.5) |
| No shelf appears despite a clear shake | Thresholds guessed by feel | Measure real shaking, then tune (6.2) |
| Clicking Share does nothing | `standardShareMenuItem` doesn't work from the floating panel | Call `picker.show` yourself (6.9) |
| The shelf closes just as a file is dropped | The button is released before the file arrives | Two idle checks in a row (6.8) |
| Users think the app is broken because the shelf stays after dragging out | The default closed only on a move, and drops into other apps are copies | Default to "Always" |
| Shelves overlap | Only a few spots around the pointer were tried | Column layout (6.7) |
| Files on a pinned shelf are duplicated after a move | The old path wasn't updated | Recheck before adding |
| The menu says "11:12 Hôm nay" | macOS puts the time first in Vietnamese | Join day and time yourself (6.11) |
| Apps are counted as folders | `UTType` assumes a file by default | Pass `conformingTo: .directory` |
| The user can't find the app in Applications | It was installed in `~/Applications` | Install in `/Applications`; use the personal folder only without write access |
| The built file can't be found | The build folder changes between Swift versions | Ask with `swift build --show-bin-path` |
| Double-clicking the script twice breaks the build | Two runs at once | Use a lock folder |

---

## 11. Order of work

1. Create Package, Info.plist and `build.command`. Build an empty app with only a menu bar icon.
2. Write Core and Checks: shake, file list, placement. All checks must pass.
3. `DragMonitor` and `ShelfPanel`: a shake shows an empty shelf. Try it for real before going on, because this is the riskiest part.
4. Accepting drops, dragging out, close rules.
5. List, thumbnails, finding moved files.
6. Several shelves, pinning, saving and restoring, menu.
7. Images, links, text, file promises, clipboard, shortcuts.
8. File actions, Quick Look, sharing.
9. Settings in 3 tabs, two languages, open at login.
10. Measure and trim as in section 7. Measure first, then change.
11. Package it, make guide images, try installing on another Mac.

---

## 12. Check your work before delivering

- [ ] Every code is done: M1–M5, N1–N4, K1–K5, R1–R4, D1–D2, V1–V4, T1–T7, B1–B3, and the 3 Settings tabs have the right defaults.
- [ ] No rule in section 2 is broken.
- [ ] All automated checks pass.
- [ ] All six hands-on tests in section 9 pass.
- [ ] Every metric in section 1 is measured again and within its limit.
- [ ] Switching the language changes all text, including on open shelves.
- [ ] The release build contains no logging or test tools.
- [ ] The user is told plainly what was tested for real and what wasn't.

---

## 13. Not included and not tested

**Not in this version:** cloud upload, custom shortcuts, docking shelves to the screen edge, watched folders, a notch shelf, Shortcuts support, Apple signing and notarization.

**In the app but not tested for real:** dragging from Chrome, Zalo, CapCut, Photos and Mail; full-screen apps; two displays; installing on a second Mac; macOS 15 and 26; M2 and later chips; the "Copy Text from Images" button in the interface (the text recognition itself passes automated checks).

**Known limit:** opening one shelf's list can cover the shelf right below it. Collapsing the list fixes that.
