# TheFinch Home Clone (Elementor Import)

This folder contains an Elementor page template JSON starter that recreates the structure and messaging style of the homepage at `https://thefinch.design/`, while keeping everything editable with native Elementor widgets.

## File

- `thefinch-homepage-template.json`
- `preview.html` (standalone preview)
- `index.html` (same preview for simple hosting routes)

## Import into Elementor

1. In WordPress admin, go to **Templates → Saved Templates**.
2. Click **Import Templates**.
3. Upload `thefinch-homepage-template.json`.
4. Create or edit a page with Elementor.
5. Click the folder icon in Elementor canvas → **My Templates**.
6. Insert **TheFinch Home (Clone Starter)**.

## Quick Preview (Working)

Use these exact commands:

```bash
cd /workspace/bluedigital/elementor
python3 -m http.server 4173
```

Then open either:

- `http://localhost:4173/preview.html`
- `http://localhost:4173/index.html`

## If preview is still not showing

- Make sure terminal stays running after starting `http.server`.
- Try hard refresh (`Ctrl+Shift+R`).
- Use `index.html` if your environment rewrites default route.
- This preview is fully offline (no external fonts/images), so it should render even with strict network blocking.

## Notes

- This is a clean editable starter, not a pixel-perfect legal copy.
- Tune fonts, spacing, and motion effects in Elementor Site Settings to match your brand.
