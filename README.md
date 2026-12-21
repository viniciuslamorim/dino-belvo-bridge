# Dino Belvo Bridge

Public OAuth client metadata (CIMD) and authorization return page for the
Dino Belvo Bridge, a read-only bridge to Belvo Panorama used by Vinicius's
personal assistant.

- `client.json` — public client metadata document. Contains no secrets,
  no personal data and no financial data; it is public by design (CIMD).
- `index.html` — return page. After a Belvo authorization it only displays
  the returned code on screen, locally in the browser. It sends nothing
  anywhere and stores nothing.
