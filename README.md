# Find copies of your portraits

**Version 0.1.0** | Written for a real page, kept deliberately small.

Portrait photographers can check where their subjects' images are reused without permission.

### In this version

- Vue 3 component with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Nuxt module wrapper
- Slot for the caption
- Unit tests with Vitest

### Run

- [ ] `npm install`
- [ ] Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
- [ ] `npm run dev`

```bash
npm run dev
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Demo: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/ (Hugging Face Space, runs in the browser).

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
