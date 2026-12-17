<div align="center">
    <pre>
    __                            __                      .___.__               .__                
    |  | __  _________.__. _______/  |_  ____   _____    __| _/|__| ____________ |  | _____  ___.__.
    |  |/ / /  ___<   |  |/  ___/\   __\/ __ \ /     \  / __ | |  |/  ___/\____ \|  | \__  \<   |  |
    |    <  \___ \ \___  |\___ \  |  | \  ___/|  Y Y  \/ /_/ | |  |\___ \ |  |_> >  |__/ __ \\___  |
    |__|_ \/____  >/ ____/____  > |__|  \___  >__|_|  /\____ | |__/____  >|   __/|____(____  / ____|
        \/     \/ \/         \/            \/      \/      \/         \/ |__|             \/\/     
    </pre>
</div>
<p align="center">
    Floating Liquid Glass system monitor overlay for ktools.
</p>
<p align="center">
    <img src="https://img.shields.io/badge/python-3.9+-blue?style=flat-square" alt="Python">
    <img src="https://img.shields.io/badge/platform-macOS-lightgrey?style=flat-square" alt="Platform">
    <img src="https://img.shields.io/badge/ktools-2.0.0+-brightgreen?style=flat-square" alt="ktools">
</p>

⠀

## What is ksystemdisplay?
ksystemdisplay is a click-through floating system monitor for ktools that displays live CPU, RAM, disk, and network stats on the left edge of your screen across all Spaces.

## Screenshots section

<div align="center">
<table>
  <tr>
    <td align="center"><b>Light Mode</b><br><img src="ksystemdisplay_light.png" alt="Light Mode" width="320"></td>
    <td align="center"><b>Dark Mode</b><br><img src="ksystemdisplay_dark.png" alt="Dark Mode" width="320"></td>
  </tr>
</table>
</div>

## Features
- **Live System Telemetry:** Displays macOS version, chip name, CPU usage and uptime, RAM usage matching Activity Monitor, disk usage, and live download (`↓`) / upload (`↑`) network rates.
- **Click-Through Ghost Overlay:** Stays pinned above windows across all Spaces, passes mouse clicks straight through to apps underneath, stays out of `Cmd + Tab`, and adapts to light and dark appearance.
- **Zero Hidden Polling & Remembers Visibility:** Pauses all polling when hidden, restores its last visibility state on startup, and toggles via `⌥⌘\` (`opt+cmd+\`), the tray menu, or Plugin Manager.

## How to Use (For Users)
1. Install `ksystemdisplay` from Plugin Manager (ktools installs required dependencies automatically) and wait for plugins to reload.
2. Press `⌥⌘\` (`opt+cmd+\`), click `toggle ksystemdisplay (⌥⌘\)` in the ktools tray menu, or click `toggle ksystemdisplay` under Plugin Manager -> `ksystemdisplay` to show or hide the panel.
3. Rebind the toggle shortcut anytime in ktools Settings -> `hotkeys`.

---

## For Developers

### 1. Architecture & Implementation
`ksystemdisplay` serves as the reference `layer = "fixed"` floating overlay built on `main.OverlayWindow`:

- **Fixed-Layer Window (`KSysWindow`):** `Plugin.layer = "fixed"` keeps `ktools.request_show()` from auto-hiding the panel when temporary `"overlay"` windows open. `KSysWindow` creates a `220 x 270` px panel with `auto_center = False`, `auto_hide = False`, `Qt.WindowType.WindowTransparentForInput`, `Qt.WidgetAttribute.WA_TransparentForMouseEvents`, `Qt.WidgetAttribute.WA_ShowWithoutActivating`, and `400 ms` `QEasingCurve.Type.OutQuint` slide + opacity animations. When `config["is_visible"]` is true, `Plugin` schedules `QTimer.singleShot(1000, self._startup_show)` -> `ktools.toggle_plugin("ksystemdisplay")`.
- **Native AppKit Overlay Flags:** `showEvent()` triggers `_apply_native_flags()` after `50 ms`, applying `window.setLevel_(NSStatusWindowLevel + 1)`, `setHidesOnDeactivate_(False)`, `setIgnoresMouseEvents_(True)`, collection behavior `NSWindowCollectionBehaviorCanJoinAllSpaces | NSWindowCollectionBehaviorStationary | NSWindowCollectionBehaviorIgnoresCycle`, and `apply_liquid_glass(self, radius=24.0)`.
- **Positioning & Screen Changes:** `update_screen_positions()` computes `end_pos = QPoint(geo.x() + 20, geo.y() + 50)` and `start_pos = QPoint(geo.x() - 250, geo.y() + 50)` from `QApplication.primaryScreen()`, stopping `anim_group` if running and snapping directly. `Plugin.on_screen_changed()` routes display changes to `monitor.on_screen_changed()`.
- **Telemetry Polling (`psutil`):** `showEvent()` starts `self.timer` (`2000 ms`) and runs an immediate `refresh_stats()`; `hideEvent()` stops `self.timer` (and `refresh_stats()` stops it if `not isVisible()` or `is_hiding`). Collects CPU via `psutil.cpu_times()` deltas + `psutil.boot_time()`, RAM via `psutil.virtual_memory()` (`(total - available)` and `ram.percent`), disk via `shutil.disk_usage(os.path.expanduser('~'))`, network rates via `psutil.net_io_counters()`, OS via `platform.mac_ver()[0]`, and chip via `/usr/sbin/sysctl -n machdep.cpu.brand_string`.

### 2. Configuration, Dependencies & Hooks
- **Manifest (`inf.json`):**
  - `name`: `"ksystemdisplay"`
  - `ktools_version`: `"2.0.0"`
  - `dependencies`: `["psutil"]`
  - `preserve`: `["ksystemdisplay.json"]`
- **Config File (`ksystemdisplay.json`):** Stored in the plugin directory with default:
  ```json
  {
      "is_visible": true
  }
  ```
- **`settings` Callback:** `"toggle ksystemdisplay"` -> `Plugin.toggle_ksystemdisplay()` (flips `config["is_visible"]`, saves config, calls `ktools.toggle_plugin("ksystemdisplay")`).
- **`hotkeys` & Tray Actions:** `hotkeys` binds `"toggle_ksystemdisplay"` (`"opt+cmd+\\"`, callback `"toggle_ksystemdisplay"`). `get_actions()` returns `[self.action]` (`"toggle ksystemdisplay (⌥⌘\\)"`).
- **Theme & Cleanup (`unload()`):** `update_theme()` reapplies `get_ksys_theme(is_dark)`, `apply_liquid_glass(self, radius=24.0, force=True)`, and widget polish. `unload()` stops `monitor.timer`, disconnects `self.action.triggered`, stops `monitor.anim_group`, calls `monitor.close()` and `monitor.deleteLater()`, and clears `self.monitor = None`.

### 3. API & Extending (Fixed-Layer Overlay Pattern)
Plugins that should remain visible alongside transient `"overlay"` plugins follow three rules:

- Set `self.layer = "fixed"` on `Plugin` and register your overlay instance (or expose `on_screen_changed()` / `update_theme()` / `unload()`).
- Subclass `OverlayWindow`, set `self.auto_center = False` and `self.auto_hide = False`, implement `update_screen_positions(screen=None)` so `start_pos` / `end_pos` are set before `toggle_plugin()`, and stop any running `anim_group` before snapping.
- Gate periodic `QTimer` polling strictly inside `showEvent()` / `hideEvent()` and apply `AppKit` `NSWindow` pass-through flags (`setIgnoresMouseEvents_(True)`, `NSStatusWindowLevel + 1`) after `winId()` realizes in `showEvent()`.

### 4. Reference Template

```python
import objc
from AppKit import (
    NSStatusWindowLevel,
    NSWindowCollectionBehaviorCanJoinAllSpaces,
    NSWindowCollectionBehaviorIgnoresCycle,
    NSWindowCollectionBehaviorStationary,
)
from PyQt6.QtCore import QParallelAnimationGroup, QPoint, Qt, QTimer
from PyQt6.QtWidgets import QApplication, QFrame, QLabel, QVBoxLayout
from main import OverlayWindow, apply_liquid_glass


class FixedBadgeWindow(OverlayWindow):
    def __init__(self, ktools):
        super().__init__(ktools, width=180, height=70)
        self.auto_center = False
        self.auto_hide = False
        self.setWindowFlags(self.windowFlags() | Qt.WindowType.WindowTransparentForInput)
        self.setAttribute(Qt.WidgetAttribute.WA_TransparentForMouseEvents)
        self.setAttribute(Qt.WidgetAttribute.WA_ShowWithoutActivating)
        self.update_screen_positions()

        self.root = QFrame(self)
        self.root.setObjectName("MainContainer")
        self.root.setFixedSize(180, 70)
        self.setCentralWidget(self.root)

        layout = QVBoxLayout(self.root)
        self.label = QLabel("fixed overlay")
        self.label.setAlignment(Qt.AlignmentFlag.AlignCenter)
        layout.addWidget(self.label)

        self.timer = QTimer(self)
        self.timer.timeout.connect(self.tick)
        self.update_theme()

    def showEvent(self, event):
        if not self.timer.isActive():
            self.timer.start(2000)
        QTimer.singleShot(50, self._apply_native_flags)
        super().showEvent(event)

    def hideEvent(self, event):
        if self.timer.isActive():
            self.timer.stop()
        super().hideEvent(event)

    def _apply_native_flags(self):
        ns_view = objc.objc_object(c_void_p=int(self.winId()))
        window = ns_view.window()
        if window:
            window.setLevel_(NSStatusWindowLevel + 1)
            window.setHidesOnDeactivate_(False)
            window.setIgnoresMouseEvents_(True)
            window.setCollectionBehavior_(
                NSWindowCollectionBehaviorCanJoinAllSpaces
                | NSWindowCollectionBehaviorStationary
                | NSWindowCollectionBehaviorIgnoresCycle
            )
        apply_liquid_glass(self, radius=18.0)

    def tick(self):
        if self.isVisible() and not getattr(self, "is_hiding", False):
            self.label.setText("online")

    def update_screen_positions(self, screen=None):
        if not screen:
            screen = QApplication.primaryScreen()
        geo = screen.geometry() if screen else self.geometry()
        self.end_pos = QPoint(geo.x() + 20, geo.y() + 50)
        self.start_pos = QPoint(geo.x() - 200, geo.y() + 50)
        if self.isVisible() and self.windowOpacity() > 0.05:
            if hasattr(self, "anim_group") and self.anim_group.state() == QParallelAnimationGroup.State.Running:
                self.anim_group.stop()
            self.move(self.end_pos)
        else:
            self.move(self.start_pos)

    def update_theme(self):
        color = "#ffffff" if self.ktools.is_dark_mode() else "#000000"
        self.root.setStyleSheet(f"QFrame#MainContainer {{ background: transparent; border-radius: 18px; }} QLabel {{ color: {color}; font-family: 'Menlo'; }}")
        apply_liquid_glass(self, radius=18.0, force=True)


class Plugin:
    def __init__(self, ktools):
        self.layer = "fixed"
        self.ktools = ktools
        self.window = FixedBadgeWindow(ktools)

    def toggle_badge(self):
        self.ktools.toggle_plugin("fixed_badge")

    def on_screen_changed(self):
        self.window.update_screen_positions()

    def update_theme(self):
        self.window.update_theme()

    def unload(self):
        self.window.timer.stop()
        if hasattr(self.window, "anim_group"):
            self.window.anim_group.stop()
        self.window.close()
        self.window.deleteLater()
```
