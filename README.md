# A World for Panpan｜为你而生的世界

Private cinematic first-person 3D birthday experience for 章晨静 (Panpan),
December 29, 2026. A black-and-white Swiss alpine valley gradually regains
its colour as she walks the path: two cute stylized friends greet her with real voice recordings (NPC1 Chinese subtitles only; NPC2 Russian + Chinese), and at the
end of the flower slope a giant birthday cake celebration plays her song
with full English/Chinese synced lyrics.

- Engine: PlayCanvas 2.x (bundled locally, no CDN), WebGL2, portrait 9:16,
  iPhone 13 primary target, dynamic resolution.
- Controls: free/floating joystick (bottom-left, base where the thumb lands),
  right-side drag to look. No HUD, jump, or run.
- Saturation is tied to maximum route progress and never decreases:
  spawn 0% → path 10% → NPC1 25% → bridge 45% → NPC2 65% →
  flower slope 85% → cake 95% → celebration 100%.
- Audio: song + both friend recordings are the real supplied files, used
  as-is. Ambient wind/birds/stream/footsteps are synthesised WebAudio.
  Lyric timing in `assets/subtitles/song.json` was aligned to the actual
  singing with faster-whisper word timestamps (50 lines).
- Deploy: static GitHub Pages, relative paths, ~15 MB total.
  Live: https://davidlysanderintl-ops.github.io/one-million-bills/
- Licences: see ASSET_LICENSES.md. Note the repository is public, so the
  song and friend recordings are publicly downloadable; move to a private
  host if that ever matters.
- Test hooks: `?autostart=1&z=-41&yaw=-24`, `window.__game`.
