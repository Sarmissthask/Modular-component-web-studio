# Modular Component Web Studio

A component-driven page builder inspired by enterprise CMS workflows (such as Adobe Experience Manager).
Editors assemble responsive pages from JSON-configured UI blocks, preview them at desktop, tablet and mobile widths,
and run A/B campaign variants with built-in view and click tracking.

**Stack:** React 18, JavaScript (ES6+), Tailwind CSS, Vite, FastAPI, SQLAlchemy, MySQL 8, Pillow.

![Editor, desktop preview](docs/editor-desktop.png)
![Editor, mobile preview](docs/editor-mobile.png)

## Editor features

- Drag blocks from the palette onto the page, or reorder them on the canvas and in the Layers panel
- Click any block in the preview to edit it; hover a block for a quick "add below" button
- Live desktop, tablet and mobile previews in browser and phone frames, with a real-time width readout
- Undo and redo (Ctrl+Z, Ctrl+Shift+Z), Ctrl+S to save, Delete to remove, Alt+Arrow to reorder
- Image picker with drag-and-drop upload, automatic WebP optimization and size feedback
- A/B tab with a click-through chart, traffic-split sliders and a minimum-sample guard

## Run it

```bash
# 1. Database (MySQL 8)
docker compose up -d

# 2. Backend
cd backend
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
SEED=1 uvicorn main:app --reload                        # creates tables + demo page "summer-sale"
# no Docker? use SQLite instead:  DATABASE_URL=sqlite:///./dev.db SEED=1 uvicorn main:app --reload

# 3. Frontend (new terminal)
cd frontend
npm install
npm run dev                                             # http://localhost:5173
```

- Editor: http://localhost:5173
- Live page (random weighted A/B variant): http://localhost:5173/#/live/summer-sale
- API docs: http://localhost:8000/docs
- Tests: `cd backend && python -m pytest`

## How each feature works

| Feature | Where |
|---|---|
| JSON-configured blocks | `backend/blocks.py` (registry + validation), `frontend/src/blocks/registry.js` (type to component), `Renderer.jsx` |
| Reusable component library | `frontend/src/blocks/` : HeroBanner, PromoCarousel, ProductGrid, TextSection |
| Desktop / tablet / mobile live preview | `Editor.jsx` (preview frame) + `device.js` (device context so blocks adapt inside the frame) |
| Normalized MySQL schema | `backend/models.py`: assets, pages, variants, blocks (all foreign-keyed) |
| REST endpoints | `backend/main.py`: pages, variants, layouts, assets, public render, click tracking |
| A/B campaign variants | `Variant` table: weight, impressions, clicks; `/api/public/{slug}` picks a weighted variant; CTR shown in the editor |
| Lazy loading | `ResponsiveImage.jsx`: `loading="lazy"`, `decoding="async"`; hero image is eager with `fetchpriority=high` |
| Image optimization | `backend/images.py`: resize to 1600px, WebP re-encode, 480px thumbnail; `srcset` serves the right size |

## Measuring performance (for your resume numbers)

Run Lighthouse (Chrome DevTools) on `#/live/summer-sale` with `npm run build && npm run preview`. Record the LCP and
total page weight, then compare with a copy of the page using the original uploads. The editor's asset library also
shows each image's real size reduction. Use your own measured figures on your resume.
