# ClipSnap

A lightweight screenshot utility built natively in Swift for macOS.

Most screenshot tools add another icon to your Menu Bar, sit in your Dock, or leave dozens of temporary files scattered across your Desktop. ClipSnap takes the opposite approach: it stays completely invisible while you work.

When you take a screenshot using the standard macOS shortcuts (`Cmd + Shift + 4` or `Cmd + Shift + 3`), ClipSnap intercepts the file, copies the image straight to your clipboard so you can paste it immediately, and deletes it from your Desktop. If you realize a few minutes later that you actually needed the file saved, ClipSnap keeps a chronological in-memory vault of everything you captured during the day so you can restore it with a single shortcut.

---

## Why I built this

On a MacBook Air, Menu Bar space is limited by the notch, and background apps constantly polling the system drain battery life. I wanted a tool that let me keep using Apple's native screenshot shortcuts without thinking about file cleanup, while having a safety net in case I overwrote my clipboard.

---

## What it does

* **Completely invisible in daily use:** No Dock icon and no Menu Bar icon. You only see the interface when you double-click `ClipSnap.app` in Finder to check your daily count or review shortcuts.
* **Negligible battery impact:** Instead of checking your Desktop on a timer, ClipSnap uses macOS kernel file-system events (`DispatchSource`) and runs exclusively on Apple Silicon efficiency cores (`PRIO_DARWIN_BG`). At rest, CPU usage stays at `0.0%`.
* **Retroactive screenshot recovery:** Restore the last 1, 2, 3, or every screenshot taken today back onto your Desktop in exact chronological order.
* **Built-in text extraction (OCR):** Extract text from whatever image is in your clipboard (or your last screenshot) using Apple's native Vision framework and paste it directly where your cursor is.
* **Vertical shake to PNG:** Hold `Control` and drag any file up and down in Finder to convert it to PNG directly into your clipboard.
* **Subtle feedback:** Displays a brief, non-intrusive translucent pill above the Dock when an action completes, with a 5-second cooldown so notifications never stack or get in your way.

---

## Shortcuts and Gestures

| Shortcut or Gesture | What it does |
| :--- | :--- |
| **`Cmd + Shift + 4`** *(or `3`)* | Copies the screenshot to your clipboard and removes the file from your Desktop |
| **`Control + Shift + 1`** | Saves the **last 1** screenshot back to your Desktop |
| **`Control + Shift + 2`** | Saves the **last 2** screenshots in chronological order |
| **`Control + Shift + 3`** | Saves the **last 3** screenshots in chronological order |
| **`Control + Shift + C`** | Saves **all** screenshots captured today |
| **`Control + Shift + T`** | Extracts text (**OCR**) from your clipboard or last screenshot and pastes it |
| **`Control` + Drag Up and Down** | Converts the dragged or selected file to **PNG** in your clipboard |

---

## Building from Source

ClipSnap has no external dependencies and compiles directly with Apple's `swiftc` compiler (no full Xcode installation required):

```bash
git clone https://github.com
cd ClipSnap
mkdir -p /Applications/"ClipSnap.app"/Contents/MacOS
swiftc -Osize -whole-module-optimization main.swift -o /Applications/"ClipSnap.app"/Contents/MacOS/"ClipSnap"
codesign --force --deep --sign - /Applications/"ClipSnap.app"
open /Applications/"ClipSnap.app"
```

---

## License

This project is open source and available under the **MIT License**.

