# Linux distribution notes

People can run ClipForge from a GitHub release without installing Rust. In Actions, open the Release workflow and choose Run workflow. An empty version uses `version` in `Cargo.toml`; the workflow creates the `vX.Y.Z` tag and attaches these packages:

- `clipforge-X.Y.Z-linux-x86_64.AppImage`, built on Ubuntu 24.04. It needs that glibc or newer, which current Fedora releases provide. Mark it executable and run it. `--appimage-extract-and-run` avoids a FUSE dependency.
- `clipforge-X.Y.Z-windows-x86_64.zip`, containing `clipforge.exe`.
- `clipforge-X.Y.Z-1-x86_64.pkg.tar.zst`, a pacman package for Arch Linux (see below).

yt-dlp and FFmpeg stay external runtime dependencies. Do not bundle them until license obligations, updates, and security provenance are defined. A preview still needs VLC, MPV, or FFplay on `PATH`.

## Arch Linux

The Release workflow also attaches `clipforge-X.Y.Z-1-x86_64.pkg.tar.zst`, built in an `archlinux:base-devel` container from `packaging/arch/PKGBUILD`. The workflow sets `pkgver` from the release version, so the PKGBUILD does not need a manual bump. Install the file with:

```sh
sudo pacman -U clipforge-X.Y.Z-1-x86_64.pkg.tar.zst
```

pacman installs `yt-dlp` and `ffmpeg` from the distribution; Deno, VLC, and MPV are optional dependencies. To build locally from a published tag, run `makepkg -si` in `packaging/arch`. The package installs the launcher and icons under `/usr/share`, so ClipForge does not write its own launcher to `~/.local/share` when installed this way.

## Formats under evaluation

- **Flatpak:** attractive for desktop distribution, but yt-dlp/FFmpeg availability and network permissions need explicit runtime/extension policy. A sandboxed app should not silently bundle stale media tooling.
- **AppImage:** convenient single-file delivery, but multimedia libraries and platform integration increase bundle size and maintenance. Validate on multiple distributions before release.
- **Native packages:** best fit for using distribution-maintained yt-dlp/FFmpeg and graphics libraries. Arch Linux has a PKGBUILD (see above); other distributions still need their own packaging and release automation.

Flatpak and packages for other distributions are not release-ready. The AppImage is a single file around the same binary; it does not bundle yt-dlp, FFmpeg, or the GPU drivers.
