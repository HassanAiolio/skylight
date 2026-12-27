# Skylight

Light live wallpapers for Windows 11, written in Rust. Not tested on Windows 10.

[Download the latest version](https://github.com/HassanAiolio/skylight/releases/latest). Windows shows a warning on first launch because the installer has no paid certificate.

## What it does

- Plays videos, GIFs and pictures behind the desktop icons.
- Finds wallpapers online (MotionBGs, LiveWallpapers4Free, Wallhaven, and Pixabay with your own free key) and suggests others like the ones you keep.
- Opens other sites for you, and adds the videos you download there to your library by itself.
- Brings the photographs of Windows Spotlight, with the place, the photographer and a page to read, opened in your own browser.
- Lists the wallpapers that came with Windows and with your PC, ready to set.
- Adds the video wallpapers you subscribed to on the Steam Workshop, if you own Wallpaper Engine there.
- Gives a still picture depth: near and far move apart as the mouse moves.
- Follows the day: a wallpaper for each part of it, warmer colours in the evening, and real rain or snow on the wallpapers you choose.
- Saves moods (wallpaper, effects, clock) and brings them back with Ctrl+Alt+Shift+1 to 9.
- Switches wallpaper from the keyboard: Ctrl+Alt+W opens a strip of your library over the desktop.
- Sorts your library into collections by itself (anime, nature, winter...); you can correct them or make your own.
- Finds one new wallpaper a day if you ask for it, and removes it the next day unless you keep it.
- Shows the time and the song that plays on a small pane of glass.
- Changes wallpaper with the program you use, and can match the lock screen.
- Can make the Windows 11 taskbar clear, frosted or tinted with the wallpaper's colour.
- Has a focus mode (Ctrl+Alt+F): the wallpaper dims and stands still, without clock, weather or sound.
- Fades out the sound of a wallpaper during music, videos and calls.
- Shortens a video to its best seconds, and saves the whole library in one file.
- Handles several screens: the same wallpaper, one each, or one across all.
- Doubles as a screensaver if you turn it on: your wallpaper, your library or the photographs of Windows Spotlight. Click the name of the place to read about it.
- Searches in plain words: small typing mistakes and French words are fine.
- Speaks English and French.

Wallpapers are kept in `Videos\Skylight` and `Pictures\Skylight` under their own names. Renaming one in the app renames its file, and a file renamed in Explorer is found again at the next start.

## What it costs

Measured on an i7-13700H with an RTX 4060 Laptop at 1080p, with the window closed.

| On the desktop | CPU (whole PC) | Memory |
|---|---|---|
| Still picture with depth, mouse at rest | 0.00% | 66 MB |
| 1080p video | 0.20% | 134 MB |
| 4K video resized to the screen | 0.27% | 104 MB |

Drawing stops when a window is maximised, an app is in full screen or the screen is off.

## The taskbar

Off until you choose a look, in Settings or in the menu of the Skylight icon. It needs Windows 11 22H2 or later. Explorer, the part of Windows that draws the taskbar, does not let other programs change it, so Skylight loads a small helper into it. The helper puts the normal look back when you turn the option off or when Skylight ends, even abruptly.

- On battery, glass becomes a flat colour, which needs no blur. You can turn this off.
- All screens share one look. A maximised window on the main screen decides.
- An update of Windows may stop it from working. The taskbar then stays normal.
- If Explorer ever breaks down while the option is on, Skylight turns it off and tells you.
- Only one program can do this: close TranslucentTB first.
- An antivirus may ask about the helper.

## What goes over the network

- Wallpaper searches and downloads, from the sites above. Your Pixabay key stays on this PC and is only sent to Pixabay.
- The photographs of Windows Spotlight, from Microsoft, only if you open them, choose them for the screensaver or ask for a photograph a day. Skylight sends your language and a country that goes with it (France or the United States), nothing about you.
- With a wallpaper a day, one search a day on the sites above.
- A check for a new version on GitHub every six hours. You can turn it off in Settings.
- With real weather on, the position of your town rounded to about 10 km, sent to [Open-Meteo](https://open-meteo.com).
- The first time you use depth, a 26 MB model ([Depth Anything V2 Small](https://huggingface.co/onnx-community/depth-anything-v2-small)). Pictures never leave the PC.

## Credits

Made by El Hassan EL BAHLOUL. See [LICENSE](LICENSE). This page only holds the installers; the source code is private.
