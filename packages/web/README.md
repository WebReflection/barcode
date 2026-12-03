# @webreflection/barcode

<sup>**Social Media Photo by [Risto Kokkonen](https://unsplash.com/@risto_kokkonen) on [Unsplash](https://unsplash.com/)**</sup>

WebGPU-accelerated barcode and QR scanning for the web: 19 canonical
symbologies decoded and rendered. Native JS + a Rust/WASM core — clean-room
implementations, MIT throughout.

**[Live demos →](https://webreflection.github.io/barcode/)** —
[camera scan](https://webreflection.github.io/barcode/scan.html),
[your own video / mount](https://webreflection.github.io/barcode/live.html),
[still image](https://webreflection.github.io/barcode/still.html),
[render playground](https://webreflection.github.io/barcode/render.html),
[worker API](https://webreflection.github.io/barcode/worker.html).

```js
import barcode from '@webreflection/barcode/main';
import '@webreflection/barcode/css'; // optional: the default scan UI

const { scan, render } = barcode();

// scan: one code per call — resolves with { symbology, text, raw, position, rows?, cols?, score }
// or undefined (graceful end: abort, or the latency expired)
const code = await scan();          // default UI: viewfinder + ✕
if (code) {
  const svg = await render(code);   // SVGSVGElement, styleable
  document.body.append(svg);
}
```

## Two explicit entries

| import | context | default export |
| --- | --- | --- |
| `@webreflection/barcode/main` | page | `barcode(options)` → `{ scan, render, worker }` |
| `@webreflection/barcode/worker` | worker | bootstrap promise |

There is **no bare package entry**: an entry that guesses the context has
to import the worker lazily, and a lazily imported worker cannot
guarantee the MessagePort channel.

**The worker entry must be imported statically at the top of the worker
script** (or be the worker script itself — also when it comes from a
CDN). The page's first message is the MessagePort; a module that is
imported lazily, after an `await`, cannot guarantee the channel and is
not supported.

The worker default is a **non-blocking promise**: the message listener is
installed synchronously when the module evaluates; the promise resolves
when the page hands over its port.

```js
// a page
import barcode from '@webreflection/barcode/main';

// your worker (top of the file — static, not awaited)
import bootstrap from '@webreflection/barcode/worker';
const { decode, encode } = await bootstrap;
```

The worker script is strict-once: it binds the first port-carrying
message and never again. Port-less messages pass through untouched, so
an embedder can keep its own protocol on the same worker.

## Symbologies

* **2D**: `qrcode`, `microqr`, `aztec`, `datamatrix`, `pdf417`
* **1D**: `upca`, `ean13`, `ean8`, `upce`, `code39`, `code32`, `code93`,
  `code128`, `itf`, `codabar`, `databar`, `databarltd`, `databarstk`,
  `databarexpanded`

Session option `type` filters what decodes: `'qr'` (QR + Micro QR),
`'barcode'` (the 1D set), an exact name, or an array of names.

## The session

One `barcode(options)` per page/SPA. It returns `{ scan, render, worker }`
and boots instantly — the worker spawns, its MessagePort crosses, and
wasm warms up before your first scan. The session owns its worker for its
whole lifetime: **abort never terminates it**. Handing the same worker
to a second session throws (`duplicated worker`).

```js
const { scan } = barcode({
  type: 'barcode',          // decode filter (session default)
  accuracy: 'high',         // 'low' | 'auto' (default) | 'high'
  worker: './my-worker.js', // optional transport — see below
});
```

### scan(options) → Promise&lt;Code | undefined&gt;

`Code` is `{ symbology, text, raw, position, rows?, cols?, score }` — most-centered
result first, larger symbol as tiebreak. `raw` holds the exact payload
bytes; `text` is their display form. A Data Matrix result also carries its
ECC200 `rows`/`cols` (borders included, so a rectangular DMRE stays
rectangular on re-render); every other symbology omits them. The promise
resolves **once**: a real error (camera denied, broken pipeline) rejects; a
graceful end resolves `undefined` and never throws.

Exactly one mode per call:

```js
await scan();                    // { into: document.body } — the default UI
await scan({ into: '#modal' });  // the default UI mounted there
await scan({ video, signal });   // your <video>, your AbortController
await scan({ image });           // still: canvas | ImageBitmap |
                                 // HTMLImageElement | SVG | Blob/File
```

Camera knobs: `crop` (`'square'` default — what you frame is what
decodes; `'full'` opts out), `zoom`, `torch`. `latency` overrides the
per-mode law (500ms live, 5000ms still). `type`/`accuracy`/`lens` have
per-scan overrides. `lens: "wide"` picks the best scanning rear lens by
capability (continuous AF + close focus), not by enumeration order.
When the camera track has no `zoom` capability (Android WebView, many
desktop webcams), the default UI shows a **Zoom** slider and the pinch
drives a digital center crop; otherwise both drive the native zoom.

### render(result, opts) → Promise&lt;SVGSVGElement | null&gt;

Turns a scan result — or any `{ symbology, text }` / `{ symbology, raw }`
— into an SVG. It **re-encodes from the payload**, so the artwork is a
fresh, standards-compliant symbol, not a pixel copy; `scan(render(code))`
yields the same value.

| option | applies to | default | meaning |
| --- | --- | --- | --- |
| `module` | all | `4` | pixels per module (the SVG is sized by its viewBox; scale with CSS) |
| `height` | 1D | `30 × module` | bar height |
| `ec` | QR | `"M"` | error correction: `"L"`, `"M"`, `"Q"` or `"H"` |
| `mask` | QR | `2` | mask pattern 0–7 |
| `version` | QR | smallest that fits | version 1–40; pads the symbol to that size |
| `level` | PDF417 | encoder default | error correction level 0–8 |
| `columns` | PDF417 | auto | data columns 1–30 |
| `rows`, `cols` | Data Matrix | decoded size (else smallest square) | ECC200 size in modules **including borders** (e.g. `12` / `36` for a DMRE); a scan result re-renders at the size it decoded at, falling back to the smallest square when the payload does not fit |

Every option is optional and keeps the historical default; options that
do not apply to the symbology are ignored. Out-of-range values throw a
`TypeError` before anything reaches the worker.

```js
await render(code, { ec: "H", version: 7 });  // larger QR, more redundancy
await render(code, { rows: 12, cols: 36 });   // rectangular Data Matrix
```

Style via CSS custom properties — set them on the SVG (it carries class
`barcode-svg`) or any ancestor:

```css
.barcode-svg { --barcode-ink: #123; --barcode-paper: #fff; }
```

## Transports

`worker` accepts a string/URL (spawns a dedicated module Worker), or an
already-created `Worker` used as-is. Either way `Barcode.worker` is the
live Worker instance. `barcode()` posts the MessagePort as the worker's
first message; calls made before the port crosses are queued on the
channel. The worker entry must import the SDK statically at the top.

`@webreflection/barcode/worker` is the script the session loads. It can
also be imported on top of your own worker (its default export is the
bootstrap promise).

The default worker is `new URL("./worker.js", import.meta.url)`, and the
worker resolves its wasm as `new URL("wasm.wasm", import.meta.url)`: both
are ordinary JavaScript, no query/fragment protocol. Bundlers that
understand those URLs (Vite, Rollup, webpack 5 asset modules) emit the
worker and its wasm and rewrite them to the emitted assets; an unbundled
`dist/` (CDN, import map, static folder) resolves them as siblings. A
bundler that does neither can pass an explicit `worker` URL — and must
then also ship `wasm.wasm` next to that worker.

A page that imports `main.js` from a CDN must pass a **same-origin**
`worker` URL: `new Worker()` rejects a cross-origin script. Keep a
one-line shim next to the page and pass it:

    // worker-shim.js
    import "https://cdn.example/barcode-web@1.0.0/worker.js";

```js
import barcode from "https://cdn.example/barcode-web@1.0.0/main.js";

const { scan, render } = barcode({ worker: "./worker-shim.js" });
```

## Published payload

The npm package is `README.md`, `LICENSE` and `dist/`:

```
dist/
  main.js      page entry: barcode() → { scan, render, worker }
  worker.js    bound worker (binarizer + wasm decode/encode)
  wasm.wasm    the binary (resolved next to worker.js)
  css.css      optional default-UI stylesheet
  *.d.ts       consumer types
  README.md
  LICENSE
```

Serve the folder from any origin (import map, CDN, unpacked localhost);
`wasm.wasm` resolves relatively to `worker.js`. The page entry imports no
worker module; it spawns `./worker.js` by URL. A worker imports
`/worker` statically at the top.

## Development

```sh
# from the repo root, one command builds types + wasm + dist/
# (it also regenerates docs/; that output is generated, never commit it
# in a feature PR — the maintainer ships a docs-rebuild change)
npm run build

# the deployable demo (static folder, relative URLs, shared wasm)
npm run build:demo
npm run serve:demo          # http://<lan-ip>:8124
npm run serve:iphone        # https on :8443 (mkcert) + trust notes

# the public GitHub Pages site (landing + one demo per API surface)
npm run build:docs          # → docs/
npm run serve:docs          # http://<lan-ip>:8128
npm run serve:docs:iphone   # https on :8443 for a real iPhone
```

The repo tests run on Playwright in CI (Chromium per push; WebKit is local
only; the fake camera needs no device) and keep the CDP tools for real
phones:

```sh
npm test                                   # chromium + webkit + iphone profile
npm --prefix packages/web run test:ci      # headless chromium + webkit
npm --prefix packages/web run test:ci:chromium  # what CI runs per push
npm --prefix packages/web run test:ci:webkit    # Safari engine (local only)
npm --prefix packages/web run test:webkit  # Safari engine locally
npm --prefix packages/web run test:iphone  # WebKit + iPhone descriptor only
npm --prefix packages/web run test:phone   # Android over adb (real camera)
npm --prefix packages/web run test:field   # local real-photo corpus
```

A real iPhone can be tested manually with `serve:iphone`: the camera needs
a secure origin, so the script generates a LAN HTTPS certificate with
`mkcert` and prints how to trust its CA once on the device. The
`iphone` Playwright project (WebKit + iPhone 15 Pro descriptor) is the
automated engine proxy — it exercises the same UI and fake-camera suite
without a device.

## License

[MIT](./LICENSE)
