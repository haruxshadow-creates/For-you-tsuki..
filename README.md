# A Little Something for Tsuki — interactive flipbook

Static site (HTML + CSS + vanilla JS). No backend, no login, no API keys.
Page-turn engine: [StPageFlip](https://github.com/Nodlik/StPageFlip) v2.0.7, **MIT licensed**, stored locally in `vendor/`.

## 1. Add your own content
- **Everything written** lives in `js/content.js`. Anything in `[square brackets]` is a placeholder.
- **Your letter**: paste it into `letter` exactly as written (blank line = new paragraph). It flows across as many pages as needed; no words are cut or changed.
- **Photos**: put files in `assets/photos/` named `photo-1.jpg` … `photo-4.jpg` (or rename in `content.js`). Missing photos show a dashed "YOUR PHOTO" slot. Keep each ≈ 1200px wide / under 300 KB.
- **Music**: add `assets/audio/music.mp3` (soft piano, royalty-free or your own). Optional: `page-turn.mp3`, `open.mp3`. If these files are missing, the book plays a gentle built-in synthesized fallback.
- Playlist links: fill `playlist` in `content.js`; a song link goes in `remember[].link`.

## 2. Test locally
Run a tiny server (ES/audio need http, not file://): `python3 -m http.server 8000` then open http://localhost:8000

## 3. Publish free on GitHub Pages
1. Create a GitHub repo, upload all files (index.html at the top level).
2. Settings → Pages → Deploy from branch → `main` / root → Save.
3. Share `https://<username>.github.io/<repo>/` — no login needed.

## Notes
- Two-page spread is always shown, also on phones. Use +/− or pinch to zoom; arrow keys flip pages.
- Fonts are system fonts (no external requests). To self-host a font, add `@font-face` to `css/style.css`.
- Audio starts only after "OPEN YOUR GIFT" is clicked.
