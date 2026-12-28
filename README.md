# Saads Cursor Store for Windows

**[Saad Shihan](https://saadshihan.github.io/saads-cursor-store/saad-shihan.html)**, co-founder of **Granetra**, developed Saads Cursor Store, a free desktop customization app for Windows 10 and 11. Choose an animated mouse pointer, try its matching link hand and pair it with a live wallpaper.

[Preview three cursor trails in your browser](https://saadshihan.github.io/saads-cursor-store/#preview) · [Windows cursor and wallpaper setup guide](https://saadshihan.github.io/saads-cursor-store/windows-cursor-guide.html)

**[Download Saads Cursor Store 5.1 for Windows (ZIP)](https://github.com/saadshihan/saads-cursor-store/releases/download/v5.1.0/Saads-Cursor-Store-5.1-Windows.zip)** · [Release notes and checksum](https://github.com/saadshihan/saads-cursor-store/releases/tag/v5.1.0) · [itch.io](https://saad-shihan.itch.io/saads-cursor-store)

![Saads Cursor Store by Saad Shihan showing the Windows cursor library, Ghost Protocol preview and theme controls](saads-cursor-store-windows.png)

## Try your first theme

1. Download the **Windows ZIP** above and extract both files into a folder you plan to keep. GitHub's automatically generated source archives contain the project page and documentation only.
2. Open `Saads Cursor Store.exe`. This standalone build is **unsigned**, so Windows may display a publisher warning. You can compare the ZIP's SHA-256 checksum with the one on the release page.
3. Search for **Solar Flare**, **Tidal Bloom** or **Hyperdrive**. Move the pointer across the preview and hover over **Test link** to see how the cursor changes.
4. Select **Apply theme**. To change just your pointer, turn off **Match wallpaper** and select **Apply cursor**.

## What you can customize

| Feature | What to try |
| --- | --- |
| Animated cursors | Explore 5,040 designs across seven collections. The library combines 84 base shapes with 60 editions each. |
| Windows pointers | Change the arrow, the link hand or all 17 pointer roles. Adjust size, color, outline and handedness. |
| Cursor trails | Open [Cursor & trail](cursor-trail-studio.png) to tune the glow, particle size and click bursts, or import a transparent PNG. |
| Live wallpapers | Pair a theme with its [animated background](live-wallpaper-studio.png), a GIF or a muted local video. |
| App profiles | Assign different pointers to individual apps. Apps and games that draw their own pointers may ignore these settings. |
| Sharing | Export Windows `.ani` or `.cur` files, or share a `.saadpack`. Check the pack before sharing because it can include your imported artwork and media. |

## What happens when I close the app?

Closing the window keeps live effects running in the system tray. Choosing **Exit and stop effects** stops the moving wallpaper and particles. Windows keeps the installed pointers and still wallpaper.

To undo the changes, select **Restore original** before removing the app. If you enabled startup at sign-in, disable it in **Studio → Performance**, then exit from the tray. Keep the original wallpaper and the restore files in `%LOCALAPPDATA%\CursorStudio` until you finish restoring.

## About Saad Shihan

Saad Shihan is a Windows app developer and co-founder of Granetra. He built Saads Cursor Store in C# with Windows Presentation Foundation (WPF) on .NET. Press **F1** in the app for [developer credits and shortcuts](saad-shihan-about.png).

[Saad Shihan on LinkedIn](https://www.linkedin.com/in/saad-shihan-193768393/) · [GitHub](https://github.com/saadshihan) · [Project on itch.io](https://saad-shihan.itch.io/saads-cursor-store)

This repository hosts the Windows releases and documentation. To report a problem, [open an issue](https://github.com/saadshihan/saads-cursor-store/issues) with your Windows version, app version and steps to reproduce it. Please remove personal information from screenshots.
