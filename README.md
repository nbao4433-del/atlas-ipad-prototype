# Atlas 3D · iPad offline prototype

This is an independent Safari/PWA interaction prototype. It does not include RustOnAna code, its anatomy pack, models, notes, translations, or derived data. The figure is drawn from procedural shapes solely to exercise touch rotation, zoom, system toggles, responsive layout, and service-worker caching.

## Run locally

Serve this directory from localhost or an HTTPS origin. Service workers do not work from ordinary `file://` pages. For example, with Python installed, run `python -m http.server 8000` in this directory and open `http://localhost:8000` on the same machine. On iPad, initial installation requires an HTTPS host. Add to Home Screen from Safari. Once the page has loaded and the service worker has installed, the shell can reopen offline.

## Scope

This prototype does not provide anatomical accuracy, atlas search, notes, quizzes, cutting, isolation, or the full RustOnAna feature set. Before incorporating any release pack, inspect its asset hashes and preserve the upstream notices and all dataset licenses. The upstream README identifies Z-Anatomy-derived model/notes/translations as CC BY-SA 4.0, BodyParts3D as CC BY 4.0, and RustOnAna source as MIT. It specifies Z-Anatomy author/source attribution and the BodyParts3D attribution and citation. This prototype has not copied or redistributed those assets.
