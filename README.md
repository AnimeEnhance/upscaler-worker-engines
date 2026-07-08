# upscaler-worker-engines

Release host for prebuilt TensorRT engine packs consumed by the AnimeEnhance desktop app.

- `manifest.json` (on the latest release) lists available features per GPU with sha256-verified pack URLs.
- Clients fetch `releases/latest/download/manifest.json`.
- Packs are `.tar.zst` archives; each release is pinned to a matching worker image tag.
