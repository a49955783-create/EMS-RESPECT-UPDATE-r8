# EMS OPS - r8 Final

**How to deploy on Vercel**
1) Project Settings → Build & Development:
   - Install Command: `npm install`
   - Build Command: `npm run build`
   - Output Directory: `dist`
2) No framework preset needed (it's a Vite static build).
3) Public assets are in `public/` and referenced as `/logo-left.png` and `/logo-right.png`.

**Notes**
- `base: '/'` in `vite.config.js` (required for Vercel)
- Mobile drawer opens on portrait only for adding/editing rows.
- Copy toast appears top-center.
- Intro overlay fades after 1.6s.