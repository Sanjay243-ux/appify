# Integration hand-off

- **Project:** workspace root; static frontend only.
- **Backend:** none. No run/build command, service port, or health endpoint.
- **Frontend:** workspace root; `index.html`, `styles.css`, `script.js`; no framework build. Serve with `python -m http.server 8000` (or any static HTTP server).
- **API seam:** none; page has no API client or live-data calls.
- **Mock files / duplicate types:** none; no mock datasets, locally duplicated API types, or mock-state controls.
- **API routes:** none.
- **Database:** none; no migrations or connection variables. No seed data.
- **Shared types:** none.
- **Services:** static web page — Essential; no Enhancements.
- **Verification:** open the static page and confirm responsive layout, navigation toggle, anchor links, and reduced-motion behavior. No backend probes or end-to-end data wiring apply.
