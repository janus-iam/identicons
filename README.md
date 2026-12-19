# Janus Identicons

Deterministic SVG identicons from any string, with several visual engines. Three layers share one renderer:

- **identicon-core** — pure Rust SVG engine
- **identicon-wasm** — browser bindings (`@janus-iam/identicon-wasm`)
- **identicon-api** — Axum HTTP service

## Example

![Identicon generated from alice using the ribbon engine and aurora theme](assets/identicon-alice.svg)

This SVG was rendered from `alice` with the `ribbon` engine and `aurora` theme. The same input and options produce the same image.

```text
GET /v1/alice?size=256&engine=ribbon&theme=aurora
```

## Quick start

### HTTP API

```bash
cargo run -p identicon-api
curl -i http://localhost:3000/v1/alice?size=128&theme=nord&animated=true
```

The API serves `image/svg+xml` with a year-long immutable cache. Environments: `PORT` (default `3000`), `RUST_LOG`.

| Route | Description |
|-------|-------------|
| `GET /v1/{input}` | SVG identicon (`?size`, `?theme`, `?engine`, `?background`, `?animated`) |
| `GET /` | HTML gallery comparing engines and themes |
| `GET /api-docs/openapi.json` | OpenAPI 3 schema ([utoipa](https://docs.rs/utoipa)) |
| `GET /swagger-ui/` | Interactive Swagger UI |
| `GET /health` | `{"status":"ok"}` |
| `GET /metrics` | Prometheus text (`identicon_requests_total`, `identicon_render_duration_seconds`, `identicon_svg_size_bytes`) |

### Container

```bash
podman build -t janus-identicon-api -f crates/identicon-api/Containerfile .
podman run --rm -p 3000:3000 janus-identicon-api
```

Uses a multi-stage build with a distroless non-root runtime image.

### Rust library

```rust
use identicon_core::{render_identicon, RenderOptions, Theme};

let svg = render_identicon("alice");

let mut opts = RenderOptions::default();
opts.theme = Some(Theme::Sunset);
opts.engine = identicon_core::Engine::Crest;
opts.animated = true;
let svg = identicon_core::render_identicon_with_options("alice", &opts).unwrap();
```

### WebAssembly

After a release, install from the npm registry as [`@janus-iam/identicon-wasm`](https://www.npmjs.com/package/@janus-iam/identicon-wasm).

```bash
bun add @janus-iam/identicon-wasm
```

```javascript
import init, { render_identicon } from "@janus-iam/identicon-wasm";
```

### Releases

```bash
gh workflow run release.yml --ref main -f version=0.1.12 -f create_github_release=true
```

## Input rules

- Non-empty, max 256 characters
- ASCII letters, digits, and `-_.@`

## Themes

`aurora`, `sunset`, `synthwave`, `nord`, `monochrome`, `oceanic`, `neon`, `pastel`, `ciel`, `terre`, `mer`, `feu`

## Engines

`?engine=` selects the shape generator. Palettes stay the same across engines. When `engine` is omitted, the HTTP API and the WASM package use `ribbon`. The Rust library default (`RenderOptions::default()`) stays `blob`.

| Engine | Figure |
|--------|--------|
| `blob` | Overlapping gradient blobs |
| `crest` | Heraldic escutcheon: contour, partition, charge |
| `voronoi` | Symmetric stained-glass tessellation |
| `kaleido` | N-fold mandala, mirrored or not |
| `ribbon` | Interlaced Lissajous ribbons |
| `constellation` | Linked stars with one principal star |
| `monogram` | Initials over a generative motif (falls back to `crest` when the input has no letter) |

## Development

```bash
cargo test --workspace
cargo clippy --workspace -- -D warnings
cargo fmt --all -- --check
```
