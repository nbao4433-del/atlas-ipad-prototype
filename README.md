# Atlas 3D · iPad offline prototype

This is an early Safari/PWA port of RustOnAna's atlas. It bundles the Z-Anatomy pack from the v0.2.1 Android release and uses Three.js to load the GLB locally. Implemented in this version are orbit/zoom, Vietnamese/English structure search, system visibility filters, a taxonomy tree with branch hiding, tap-to-focus, anatomy notes, hide/fade/isolate, undo/redo, pastel/quality/exposure settings, landmarks, and multiple-choice, writing, and find-on-model review modes. Reviews include question count, current visible-system pool, optional variants and landmarks, total or per-question timers, wrong-answer penalty, strict name matching, saved presets, and wrong-answer review. The model and metadata are downloaded once and stored in IndexedDB for offline use. See THIRD-PARTY-NOTICES.md for data attribution and licenses.

## Build and run

Run `npm ci` and `npm run build`. The deployable site is in `dist/`. The atlas payload is split into 8 MiB chunks under `public/pack` so each file stays below common web upload limits. First install downloads and SHA-256 verifies each chunk, assembles the GLB locally, and stores it with metadata in IndexedDB. Later launches load from IndexedDB offline. The visible delete action clears this local pack.

## Run locally

Serve this directory from localhost or an HTTPS origin. Service workers do not work from ordinary `file://` pages. For example, with Python installed, run `python -m http.server 8000` in this directory and open `http://localhost:8000` on the same machine. On iPad, initial installation requires an HTTPS host. Add to Home Screen from Safari. Once the page has loaded and the service worker has installed, the shell can reopen offline.

## Scope

This is an early web port and is not yet at full feature parity. The review modes are simpler than the original app. They do not yet match its curated answer grader, landmark-note questions, full multi-region question rules, nuanced timer/scoring behavior, or all exam reset rules. Landmark data is stored locally and can be selected from the saved list. Safari may evict website data under storage pressure even after persistent storage is requested. The pack is about 109 MiB and uses roughly 4 million triangles, so rendering smoothness, memory use, offline behavior, and touch interaction still need measurement on a physical iPad Pro M4.
