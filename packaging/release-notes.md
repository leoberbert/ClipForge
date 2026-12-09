## Linux

Download `clipforge-<version>-linux-x86_64.AppImage`, mark it executable, and run it. Rust is not required.

The AppImage needs glibc from Ubuntu 24.04 or newer. Current Fedora releases qualify. If it does not start, run it with `--appimage-extract-and-run`.

## Arch Linux

Download `clipforge-<version>-1-x86_64.pkg.tar.zst` and install it with `sudo pacman -U clipforge-<version>-1-x86_64.pkg.tar.zst`. pacman also installs yt-dlp and FFmpeg; VLC, MPV, and Deno are optional.

## Windows

Download `clipforge-<version>-windows-x86_64.zip`, extract it, and run `clipforge.exe`. Rust is not required.

## Both

Install `yt-dlp`, FFmpeg, and VLC, MPV, or FFplay, and keep them on `PATH`. Deno is recommended for current YouTube extraction. yt-dlp and FFmpeg are not bundled.
