# Changelog

## 0.1.2

- Clear the previous video, link, range, quality, and thumbnail after a successful export so the next link can be pasted right away; the output folder and format are kept ([#3](https://github.com/leoberbert/ClipForge/issues/3)). Failed or cancelled exports keep the form for a retry, and a video or link entered during an export is not cleared.
- Add an Arch Linux package: `packaging/arch/PKGBUILD` uses the distribution's yt-dlp and FFmpeg, and the Release workflow now attaches a `.pkg.tar.zst` built from it.
- When ClipForge is installed by a distribution package, skip writing a per-user launcher that would shadow the packaged one, and remove one an earlier run wrote.
- Unit tests no longer write to the user's export history.

## 0.1.1

- Add asynchronous metadata lookup and a quality selector labeled by resolution (for example, 1080p · Full HD).
- Show preview connection, buffering, playback, and completion states while using MPV or FFplay.
- Show export preparation, download, processing, finalization, and outcome with live progress details.
- Polish the create workflow with clearer hierarchy, typography, and button styles.
- Add fixture-backed metadata and quality-selection tests.
- Replace the output filename with the new video's title when loading another video, keeping the chosen folder; reloading the same video keeps a custom name.

## Limitations

Preview opens in external MPV or FFplay; playback controls and seeking are not embedded or synchronized with the timeline. Stream-copy preview can start at a nearby keyframe, and export boundaries are not guaranteed to be frame-exact.
