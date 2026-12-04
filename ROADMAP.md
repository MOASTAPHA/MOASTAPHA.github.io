# Site roadmap — moastapha.github.io

Daily improvement queue. Each daily run takes the FIRST unchecked item, ships it, ticks it here and logs it in CHANGELOG.md.
Only Moastapha adds items about his career content. Never invent facts, numbers, clients or quotes.

## Queue
- [x] Link previews: add Open Graph / Twitter meta (title, description) and a 1200x630 og-image.jpg generated from the palm scene, so the link looks good on WhatsApp, LinkedIn and X
- [x] Favicon: a tiny grainy palm (SVG + 32px PNG) in the site's palette
- [x] Gentle wind: slow, subtle sway of the fronds (respect prefers-reduced-motion; keep CPU low)
- [x] Hover preview: hovering a frond label slightly brightens that frond on the canvas
- [x] Sky by Riyadh time: night sky after sunset, dusk tones near sunset, soft dawn in the morning (Asia/Riyadh clock)
- [x] Rare shooting star across the sky every ~40–60 s
- [x] Keyboard: arrow keys move between fronds; Enter opens; Esc returns (already) — make focus order follow the palm
- [x] Mobile polish: check 360–430px widths; make sure no label overlaps the trunk or the player
- [x] Performance: lazy-load panel images, add width/height to img tags, preconnect only what is used
- [ ] Arabic mode: a small EN | ع toggle that switches the panel copy to Arabic (Moastapha must supply/approve the Arabic copy first — skip if not provided)
- [x] "Last updated" line in the footer of the "me" panel, filled from the latest CHANGELOG date
- [x] Accessibility pass: contrast of dim text, focus rings, alt text, aria labels on the player
- [x] Back button closes the panel: on phones the back gesture (or browser Back) returns to the palm instead of leaving the site; deep links like /#awal still work
- [x] Add a "the work" frond to the palm site using the same files as /keys/#work (images in /work/*.jpg, card text in keys/index.html, section "work"). Credit everything to Moastapha; note "full files on request".
- [x] Search snippet: schema.org Person data (JSON-LD) built only from facts already on the site — name, role, Riyadh, Taif University, LinkedIn and Kitabh — so Google can show a proper profile result

- [x] Custom 404 page in the palm's world (grain, small swaying palm, way back home); mistyped section paths like /awal or /me/ jump straight to that frond
- [x] No-JavaScript fallback: if scripts are off or blocked, show a short note with his existing contact links (email, LinkedIn, WhatsApp, CV, Kitabh) instead of an empty night sky
- [x] Section in the tab title: opening a frond names it in the browser tab and history ("AWAL · Moastapha Al-Qaraani"); closing restores the name
- [x] Share a section: a small "share ↗" (phone share sheet) / "copy link" button at the top of each panel that shares the deep link to that frond (/#awal)

## Waiting on Moastapha (do NOT do these without his input)
- Verified results/numbers for AWAL, FG Sports, Prime Ticket case studies
- His own Arabic writing samples to replace the placeholders
- Custom domain
