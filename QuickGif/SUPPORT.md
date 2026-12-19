# Quick Gif — Support

Quick Gif is a macOS menu-bar utility that turns a video into an animated GIF in one drag.
Everything happens on your Mac. This page covers how to use it, common questions, and how to
reach us.

## Getting started

1. Launch Quick Gif. The first time, a short welcome window walks you through the menu bar,
   the hot corner, the size presets, where your GIFs are saved, and the free credits. Skip it
   whenever you like; it is always available again under **Settings… → About → Show Welcome…**.
   Quick Gif has no Dock icon: look for the small rounded **GIF** badge at the right-hand end of
   the menu bar.
2. Click the badge and choose **Show Window** to open the converter panel.
3. Drag a video onto the panel, or click **Choose File…** inside it (also **Convert File…** in
   the menu). You can drop several files at once; they convert one after another.
4. Your GIF is saved to the folder you chose in the welcome window. If you skipped that step,
   the preview of your first GIF offers **Choose Folder…**; the picker opens at **Downloads**, so
   clicking **Save GIFs Here** keeps them there. Change the folder any time under
   **Settings… → Output**.
5. The finished GIF is saved to that folder and a preview window opens. From there you can drag
   the GIF into any app, use **Save As…** to put a copy somewhere else, or **Show in Finder**.

Press **Escape** to hide the panel. It never takes focus away from the app you were using.

## The hot corner

Rest the pointer in the **bottom-left corner** of the screen for a moment and the panel slides
in; move away before it commits and it slides back out. Pick a different corner, or switch the
feature off, under **Settings… → Showing the Panel**. This is Quick Gif's own pointer watching,
independent of the macOS hot corners in System Settings, which keep working as before.

## Quality and size

- The **S / M / L / XL** picker on the panel sets frame rate, maximum size and palette in one
  tap. M is the default.
- **Settings… → Conversion** exposes the individual controls: frame rate, the maximum width and
  height the GIF must fit inside (sources are never upscaled), the number of palette colours,
  two-pass palette generation, and looping.
- A different output folder can be chosen under **Settings… → Output**.

## Credits and purchases

- A fresh install includes **25 free conversions**. Each successful conversion uses one credit;
  a failed or cancelled conversion costs nothing. The current balance is shown on the panel and
  in the menu.
- When the balance reaches zero you can buy a pack of **100 Credits** or a one-time
  **Lifetime Unlock** for unlimited conversions. Both are Apple in-app purchases, handled by
  the App Store; Quick Gif has no account of its own.
- To buy, choose **Credits: …** in the menu bar (or **Settings… → Purchases → Buy Credits…**)
  and click **Buy for …** next to the option you want.
- Reinstalled or on a new Mac? Choose **Restore Lifetime Unlock…** from the menu bar, or
  **Restore Lifetime Unlock** in the Purchases window or under **Settings… → Purchases**, with
  the Apple Account you bought it with. Credits are used up as you convert, so they can't be
  restored, as is standard for consumable purchases.
- Refunds are handled by Apple at https://reportaproblem.apple.com.

## Supported input

Video files macOS can decode — including `.mp4`, `.mov` and `.m4v` — plus `.gif`, `.png` and
`.jpg` images. Screen recordings from macOS or the iOS Simulator work directly.

## Troubleshooting

- **My GIF wasn't saved anywhere.** No folder has been chosen yet: use **Choose Folder…** in the
  preview window, or Settings… → Output. If you picked **Not Now** there, automatic saving is
  switched off; turn **Save GIFs automatically** back on under Settings… → Output. The preview's
  **Save As…** always keeps a GIF. The same applies if the chosen folder was deleted or its disk
  ejected.
- **Nothing appeared after launch.** That is expected: find the GIF badge in the menu bar. If
  the menu bar is crowded, items at the left of the right-hand group may be hidden by the
  notch; quit another menu-bar app or use a wider display.
- **"Conversion Failed".** Open **Show Log** from the menu bar or from Settings. The log records
  each file, the settings used, and the converter's own messages, which usually name the cause
  (an unsupported codec, a file that moved, a full disk).
- **The GIF is larger than expected.** Choose a smaller preset, lower the frame rate, or reduce
  the maximum size under Settings… → Conversion. GIF is an old format; a few seconds at 720 px
  can be several megabytes.
- **The panel does not appear at the corner.** Check that a corner is selected under
  Settings… → Showing the Panel and that the pointer rests fully in the corner for a moment.

## Privacy

Quick Gif collects no data and has no servers. Its only network connection is to Apple's App
Store for purchases. Full details: [Privacy policy](PRIVACY.md).

## Requirements and acknowledgements

Quick Gif requires macOS 15 or later and runs natively on Apple silicon and Intel Macs.
Conversion uses FFmpeg under the GNU LGPL v2.1 or later; the licence text, build information
and a link to the source are in the app under **Settings… → About → Acknowledgements…**.

## Contact

Found a bug, or something on this page did not answer your question? Open an issue at
https://github.com/ChristianDeckert/AppStore/issues, with the macOS version and, if it is about
a failed conversion, the relevant lines from the log window.
