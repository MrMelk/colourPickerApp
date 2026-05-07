# Gamut Colour Wheel — Plan

A colour mixing app for miniature painters: a clickable colour wheel that shows paint names, with togglable naming systems (basic pigment names, Army Painter Warpaints Fanatic, Citadel/Warhammer). Click multiple points to define a gamut; areas outside the gamut darken to highlight what's mixable from the selected paints. Search to find paints matching a colour family (e.g. "brown"). Mobile-friendly. Hosted on Vercel or GitHub Pages.

## Decisions (locked in)

- **Stack:** Vite + React + TypeScript
- **Colour model:** LCH (perceptually accurate, matches how paints actually mix)
- **Paint data:** starter set built from publicly available sources; correct/refine later
- **No user accounts.** Use `localStorage` to remember the last gamut, paint mode, and any saved selections — if for some reason it's awkward, we drop it.
- **Search feature:** free-text search ("brown", "viridian", etc.) returns paints from all three sets grouped by brand, each with a short description.

## Prerequisites — what's installed

| Tool | Status |
| --- | --- |
| git | ✅ installed (2.52.0) |
| Node.js | ✅ installed (24.15.0) |
| npm | ✅ installed (11.12.1) |

## Tech choices

### Wheel rendering: SVG over Canvas
- Free hit-detection on clicks
- Scales perfectly on mobile
- Easy "darken outside gamut" via CSS filters or SVG masks

### Libraries to install (after Node is set up)
- `culori` — LCH/Lab/RGB colour space conversions. Lighter than chroma-js and modern.
- `d3-polygon` — convex hull + point-in-polygon for gamut math
- `tailwindcss` — fast mobile-friendly styling
- `fuse.js` — fuzzy search for the paint search feature (handles typos and partial matches)

## Task list

### Phase 0 — Prerequisites ✅ DONE
1. ✅ Install Node.js LTS
2. ✅ Verify `node --version` and `npm --version` work in PowerShell
3. ✅ Scaffold Vite + React + TypeScript (`npm create vite@latest`)
4. ✅ `npm install` and verify build succeeds (`npm run build` ran clean in 87ms)
5. ✅ Install project libraries: `culori`, `d3-polygon`, `fuse.js`, `tailwindcss`, `@tailwindcss/vite`, `@types/d3-polygon`
6. ✅ Configure Tailwind v4 in `vite.config.ts` and import in `src/index.css`
7. ✅ First commit on top of repo's initial commit (`d10025b`)

### Phase 1 — Data
1. Define a `Paint` type: `{ id, name, brand, hex, lch: {l, c, h}, family, description }`
   - `family` is the colour family for search/grouping (e.g. "brown", "red", "blue") — derived from hue, but stored explicitly so we can override
   - `description` is a short blurb — e.g. "warm reddish brown, good for leather and earth tones"
2. Build basic pigment names list (cadmium red, ultramarine, viridian, etc.) — ~30 entries with approximate hex values and brief descriptions
3. Source Army Painter Warpaints Fanatic list with hex codes (official site or community spreadsheets/wikis)
4. Source Citadel/Warhammer paint list with hex codes (Citadel Colour app data or community DBs)
5. For each paint: convert hex → LCH (build-time script using `culori`); auto-assign a colour family from hue, and write short descriptions
6. Save all three sets as JSON files in `/src/data/` (`basic.json`, `warpaints.json`, `citadel.json`)

### Phase 2 — Wheel rendering
1. Build an SVG colour wheel component (LCH gradient, hue around the circle, chroma as radius from centre)
2. Plot paint dots on the wheel at their LCH hue/chroma positions
3. Add a toggle/dropdown to switch between the three paint sets (and an "all" mode)
4. Show paint name on hover (desktop) and tap (mobile) — small popover with name + description

### Phase 3 — Gamut interaction
1. Track clicked points in state (array of `{x, y}` or `{hue, chroma}`)
2. Compute convex hull from clicked points
3. Render the hull as an SVG polygon overlay
4. Apply a dark mask outside the hull (SVG `<mask>` or darkened overlay with hull cut out)
5. Highlight paint dots inside the hull; dim the ones outside
6. Add "clear gamut" and "remove last point" buttons

### Phase 4 — Search
1. Build a search bar component above (or beside) the wheel
2. Index paints by name, family, and description using `fuse.js`
3. Render results grouped by brand (Citadel, Army Painter, Basic), each row showing a colour swatch, name, and description
4. Clicking a result highlights the paint on the wheel (and optionally adds it to the gamut)

### Phase 5 — Persistence (localStorage)
1. Persist last paint set selection to `localStorage`
2. Persist last gamut points to `localStorage` (so reload restores the wheel)
3. Add a "reset" button that clears localStorage state

### Phase 6 — Mobile + polish
1. Responsive wheel (SVG `viewBox` + CSS, no fixed pixels)
2. Use pointer events (covers mouse + touch) instead of mouse events
3. Larger tap targets for paint dots on small screens
4. Test on a real phone via a Vercel preview deploy

### Phase 7 — Deploy
1. Push to GitHub regularly during development (small commit per task)
2. Connect to Vercel (or enable GitHub Pages with `vite build` + a GitHub Actions workflow)

## Notes

- "Family" assignment from LCH hue is a starting heuristic; we'll need manual overrides for paints like "Snakebite Leather" (yellow-brown) that fall on category boundaries.
- Convex hull gamut is a rough approximation — real paint mixing is non-linear in any colour space. Good enough as a visual aid.
- LocalStorage is best-effort; if a user clears site data or uses private browsing, state resets. That's fine.
