Weekly Flow — Fast Smooth PWA

This version is rebuilt from the working app but optimised for smoother clicks and animations, especially on iPhone/Safari.

Upload the contents of this folder to Vercel/GitHub/Cloudflare so index.html is at the repository root.

Recommended Vercel settings:
- Framework Preset: Other
- Build Command: leave empty
- Install Command: leave empty
- Output Directory: .

Performance changes:
- reduced heavy blur layers
- disabled expensive glass blur on small mobile screens
- kept wallpaper upload but compressed it more
- stopped saving large wallpaper data to localStorage on every click
- new service-worker cache version

If the old version is cached, open the new Vercel link, refresh once, then close and reopen the Home Screen app.
