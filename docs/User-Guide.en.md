# OP Pop-Up HUD User Guide

For Windows 10/11 64-bit and Photoshop 2024 (25.1) or later.

See the [complete Chinese guide](User-Guide.zh-CN.md) for detailed instructions.

## Install and activate

1. Save your work, close Photoshop and HUD, and run Setup.
2. Open Photoshop, then **Plugins → OP Pop-Up HUD → OP Pop-Up HUD · 设置**. Allow the HUD launch permission when prompted.
3. Enter your email and activation code, or enter your email to start the **7-day trial**.

The trial runs for seven consecutive days after it is first claimed. Reinstalling or clearing local activation does not restart it. Initial activation and trial registration require an internet connection.

Run Setup directly for normal updates and same-version repair. Settings, authorization, brushes, and recordings are preserved. Creative Cloud installation or sign-in is not required. If Setup asks you to clean an old installation, run the accompanying standalone cleaner first, then run Setup again.

If Setup reports that Photoshop or HUD is still running, keep Setup open, save your work, close the listed applications, and click **Continue installation (已关闭，继续安装)**. Click **Back (返回)** to return to the ready-to-install page. Setup does not forcibly close applications.

Keep using the same Windows account during installation and any permission prompt.

## Default controls

Keep Photoshop in the foreground and move the pointer over the canvas. Shortcuts can be changed in **Settings → General & Shortcuts (通用与快捷键)**.

| Action | Result |
| --- | --- |
| Hold **Q** | Open the cursor-near color picker. |
| Hold **W** | Open brush favorites without changing the current tool. |
| Press **E / R** | Select Eraser / Smudge; keep holding to open its favorites. |
| Hold **Z** | Open the command palette. |
| Hold **F** | Immediately show blend-mode favorites. Release to select; release over the center to keep the current mode. |
| Hold **S** and move horizontally | Change brush size. |
| Hold **S + right mouse button** and move horizontally | Change opacity. |
| Hold **S + left mouse button** and move vertically | Change brush angle. |

Enable **上下移动调整笔刷大小** under **Settings → Brushes & Gestures → Brush Gestures** to resize the brush by moving up or down while holding S. Up and right increase the size. Down and left decrease it. The option defaults to off.

If you rotate your stylus barrel to control the brush tip, open **Settings → General & Shortcuts → Brush Gesture Shortcuts** and turn off **启用笔刷角度快捷键** (Enable brush angle shortcut). This disables both S + left click and any custom angle shortcut. Touching the canvas with the pen while holding S ends the gesture and passes the stroke to Photoshop. Size and opacity gestures still work. The option is on by default. Turning it back on restores your angle shortcut.

Point to a palette slot and release the shortcut to select it, or left-click the slot. Release over the center to cancel. Use **Shift + middle-click** to assign the current brush to a brush slot and **Shift + Alt + middle-click** to clear it. While holding W or Z, press the corresponding group number to switch groups.

The quick color picker defaults to **Hold to show**. Choose **Press to toggle** in **Settings → Color Picker → Quick Color Picker** to open it with one press of Q and close it with another press or Esc. It also closes when command search takes focus or you leave Photoshop.

In **Hold to show** mode, hold **Q** and press **W / E** to increase or decrease lightness. Assign **Decrease hue (降低色相)** and **Increase hue (增加色相)** in **General & Shortcuts** to adjust hue while holding Q. Set the independent lightness and hue steps in **Color Picker (拾色器与滑条)** settings. Hue starts at **1°** per step, accepts **1°–360°**, and wraps around the color wheel.

To use A/D for brush size, assign Photoshop's native `[`/`]` commands to A/D in Photoshop's keyboard shortcuts.

**Alt + left-click either Toolbar color swatch** resets foreground/background colors, like Photoshop's **D**. **Shift + left-click either swatch** exchanges them, like **X**. Double-click the foreground swatch to open Photoshop's color picker.

To assign a slot, hold **Z** and **Shift + middle-click** the slot. Type a tool or command name in the search box, then select a result. The **Edit (编辑)** group includes foreground/background color commands and **Perspective Warp (透视变形)**.

Search for **Eyedropper** to assign one of Photoshop's five layer sampling scopes. Running the command preserves the active tool, sample size, and sampling ring setting.

Brush, Eraser, Smudge, Command and Blend Mode palettes share one size setting in **General & Shortcuts → General (通用) → Quick palette size (%) (快捷面板大小)**. Follow the global HUD size or set a shared 50–200% size. In the same section, **Quick palette highlight color (快捷面板高亮颜色)** changes their slot hover fills and selected outlines. Enter a `#RRGGBB` value and confirm; the default is yellow `#FFB219`.

## Move layers between groups

Hold **Z** and press **Shift + middle-click** on an empty slot. Search for **Move Layers (移动图层)** and select it. You can also add it to the Toolbar or assign a shortcut under **通用与快捷键**.

Select layers or groups in Photoshop, then run **Move Layers**. Search by group name or use the double arrows to expand or collapse one level at a time.

- Click a group name to move the selection to the top of that group.
- Click the arrow beside a group, then click a layer in the right column to place the selection immediately above it.
- Choose **文档根目录** to move the selection out of all groups.

Press **Esc** to cancel or **Ctrl + Z** to undo the move. Drag the title bar or the edges to reposition or resize the panel. It remembers both settings.

## Arrange the Toolbar

Set **工具栏大小** under **工具栏 → 工具栏外观** to a value from 50% to 200%. Choose **跟随全局 HUD** to use the global size again.

- Hold the middle mouse button over a tool and drag to reorder it or drag it out to remove it.
- Open **…** to bring a tool back. When the Toolbar is empty, drag a tool onto **…** to restore the first item. A short middle-click on a tool in that menu also appends it.
- In **Toolbar (工具栏) → Toolbar slots (工具栏槽位)**, choose a tool or command in **Add tool or command (添加工具或命令)**, then click **Add Toolbar slot (添加工具栏槽位)**. Existing items are excluded from the add list.
- In **Toolbar → Brush parameters (笔刷参数)**, enable opacity, flow, hardness and angle circles individually. Disabled circles leave no gaps. The main visibility switch and middle-click on the painting-tool icon retain these choices.
- Drag an available brush parameter circle to adjust it. Click the opacity or flow circle to set that value to **100%**. Use drag to adjust hardness and angle.

To restore the initial configuration, open **General & Shortcuts** and select **Restore initial settings (恢复初始设置)** at the bottom. After confirmation, interface preferences, shortcuts, brush favorites and tool/command slots are reset. Authorization, artwork, recording projects and custom icon files are retained. Review the confirmation before replacing your custom configuration.

## Experimental layer editing

Open the **Edit (编辑)** group in the command palette. **多图层选区（实验）** moves, scales, or rotates the area inside a Photoshop selection on the chosen pixel layers. **多图层液化（实验）** opens Photoshop’s Liquify window, with **Show Backdrop** available for alignment, and applies the same deformation to the chosen layers after confirmation.

## Recording and timers

Set the save folder, sampling interval, and resolution in **Recording & Export (录制与导出)**. Click the Toolbar recording button to start, pause, or resume. **Shift + Alt + left-click** stops recording. Pause or stop before exporting a video. FFmpeg is included; no separate installation is needed.

When you reopen a document with a recognized timeline, hover over the recording button to see **Continue Recording (继续录制)**. Click to append to that timeline. To reconnect an external project, select its original folder under **Recording Save Location (录制保存位置)**.

Enable **Resume recording when reopening the document (重新打开文档时自动续录)** to continue the last running recording when you open its document. Sampling starts after the canvas changes. The switch defaults to off. After pausing or stopping, click the recording button to continue manually.

The resolution preset caps the longer edge of new recording frames and exported video. With 4K selected, a 2000 × 3000 canvas keeps its size and a 4000 × 6000 canvas scales to 2560 × 3840. Manual step images retain the original canvas size.

**Save Step Image** preserves the RGB document's color profile and transparency in the PNG so you can reopen it in Photoshop. You can use sRGB, Display P3 or DCI-P3. Photoshop converts samples from untagged, grayscale and CMYK documents to sRGB.

**Export Video** preserves the brightness of sRGB artwork and converts wider-gamut frames such as P3 to sRGB before encoding the MP4. The MP4 displays transparent areas on white. Saturated colors outside the video gamut may look slightly different.

Recordings use 8-bit output. Sampling a 16-bit document preserves the original document's bit depth and profile. Recording requires an 8-bit or 16-bit document.

Click a timer to start, pause, or resume it. **Hold the left mouse button for about half a second** to open its controls, choose a mode, set a countdown, or stop the timer.

Hover over the timer to see its current mode and state. Painting time displays **Waiting for painting (等待绘画)** before painting begins; it pauses after the configured idle interval and resumes when painting continues.

## Update, uninstall, and get help

When an update is available, click **NEW** on the Toolbar and open the update action in Account & Help. Read the update notes, then choose **Download and install** or **Later**. After choosing Later, you can return through **Account & Help (账户与帮助)** to install that update. Wait for the download and verification; when Setup asks, keep Setup open, save your work, close the listed Photoshop and HUD processes, then click **Continue installation (已关闭，继续安装)**. Normal updates preserve settings and authorization. If Setup asks you to clean an old installation, use the accompanying cleaner before continuing.

The update-notes window keeps its action buttons visible while long notes scroll. **Later** is the default action; press **Esc** to cancel without starting installation. If the offered update changes, the old confirmation window closes. Older clients can already receive grouped update text, but the new window layout is provided by version 2.0.6 and appears for subsequent update prompts after upgrading.

To uninstall, close Photoshop and HUD, then remove **OP Pop-Up** from Windows **Settings → Apps → Installed apps**. Settings, authorization data, and recording files remain for a future reinstall. For same-version repair, run Setup again.

For help, generate a problem report from **Account & Help** or a Setup error page. Send the ZIP and a description to **100209743@qq.com**. The report is not sent automatically and does not collect artwork.

Use the [standalone cleaner](Legacy-Cleanup.zh-CN.md) when Setup asks you to clean an old installation or when you choose to remove old programs manually. It preserves settings, authorization, brushes, and recordings by default. Use the cleaner supplied with the current release.
