# Repository showcase

The [banner](visual-music.gif) uses [the recorded Visual Music flight](https://github.com/Denoax/portfolio/blob/824aa8c8c68a01f8d23db46702bfcfd319c358a8/public/assets/previews/visual-music-worlds001.mp4). The camera travels over the actual LED floor. The title uses [Instrument Sans](../../public/licenses/Instrument-Sans-OFL.txt) from the project.

The edit starts at frame 212 of the 25 fps capture, wraps through the original loop, and uses an eight-frame dissolve into the next pass. A wide crop keeps the horizon and moving foreground visible. The 900 × 320 GIF runs for 3.2 seconds. [Reduced motion](visual-music-still.png) shows its first frame.

## Earlier footage banner

`visual-music-loop.gif` and its still frame, `visual-music-loop-poster.webp`, remain available alongside the original capture notes.

The GIF combines the actual reviewed desktop renderer footage at media58–64.5s with original DOM lettering in the existing Instrument Sans. It runs at original pace with a0.5s lap crossfade; it is an edited documentation banner, not an uninterrupted runtime recording or exact periodic simulation. The64-colour GIF conversion is lossy. No runtime, camera, audio or scene changes were made. File cadence is separate from browser/device performance.

Exact inputs, outputs and processing: [animated-banner-source.json](animated-banner-source.json). Reproduction: node tools/github-animated-banner.mjs --source=/path/to/original/desktop-full.webm. The original full recording stays in the local review ZIP. FFmpeg, compatible Chromium and the existing locked development dependencies are required.

The portfolio and [Kona Desktop](https://github.com/Denoax/konata-hyprland-dotfiles) READMEs informed the animated header, centered introduction, real gallery and practical documentation. Their artwork is not copied. The actual gallery stills remain lossless copies of the reviewed scene frames. Original font notice: [Instrument Sans OFL](../../public/licenses/Instrument-Sans-OFL.txt). No model-generated media.

The previous static branded banner/social PNG and source records remain historical documentation assets; the README uses the recorded flight above. Current source provenance: [RELEASE.md](../../RELEASE.md).
