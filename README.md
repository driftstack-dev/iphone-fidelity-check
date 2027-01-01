# iPhone Fidelity Check

Own-page browser-fidelity probe. Neutral engine classes only; no external scripts, no fixed lookup tables.

## Run on a real iPhone (reference)
1. Open `https://driftstack-dev.github.io/iphone-fidelity-check/?seed=<seed>`
2. Wait for the status to read DONE.
3. Save/copy the JSON in the Result box (or send it to the capture endpoint if configured).

## Run on served Driftstack
Open the same URL with the same `seed` (or leave seed empty and record the random seed shown at the top). Compare the JSON field by field with the real-iPhone run.

Every probe is deterministic for a given seed except timing/event fields and first-load-in-session rendering (see `loadState`), which are recorded raw and labelled. Compare real and served runs at the same load state: a first page execution in a fresh tab/session can render some canvas text/blend scenes slightly differently from a later load in the same tab/session.

## Changing inputs
`?seed=<integer>` changes all generated phrases/strings/scenes. Use several seeds for every comparison; never close a difference from a single fixed scene.

## Sections
- environment / navigator / screen / locale / timezone / color scheme / feature presence / basic math samples / coherence checks / Shadow DOM / privacy capability
- fonts & text (canvas measureText with actual/font/hanging/ideographic boxes, DOM, local-font probing, glyph raster matrix, SVG, Unicode segmentation, extra script samples, own seeded font-preference widths, emoji metrics, measure timing)
- canvas scenes: all drawings, text, colours, sizes and shapes are generated from the seed; all 18 composite modes, radial gradient/ellipse/roundRect/shadow geometry and canvas filter;  — basic text, gradients, multiply/alpha/blend modes, transforms, winding, pattern, shadow, emoji, emoji 1×1 pixel samples, seeded repeated-text canvases, extra script text scenes, repeated reads, OffscreenCanvas/worker, cross-frame, plus seeded text, small-text, stability, geometry, large, combined shadow/italic/emoji and isolate scenes, PNG/JPEG/WebP encoders, 2D context defaults, scene timings
- form controls (styled + native unstyled in a clean iframe), CSS supports, media queries, safe-area/env, viewport units, system colors, page geometry, scrollbar geometry, layout capability
- events / constructors / defaults / init lengths / permissions / error-stack shape
- WebGL1/WebGL2 full constant parameter scan, context attributes, all extension parameter constants, unsupported extensions, precision, shader/render hashes, compile/render/lose-context timing, WebGL2 instanced uniform-step sweep; WebGPU adapter/features/limits/preferred format/WGSL features
- audio OfflineAudioContext 44.1/48 (tail hash + timings), AudioContext deep, speech voices, media devices/constraints, codec sweep + timings, MediaCapabilities, WebCodecs, WebCodecs VideoEncoder AVC/HEVC encode hashes + timings, playback extras
- WebRTC SDP offer/answer/reoffer with canonical text, data-channel offer, legacy offer, ICE candidates, RTP capabilities, static surface, open no-server ICE gathering state
- timing side-channels: clock precision/skew, timer clamps + MessageChannel/worker roundtrips, navigation + paint + resource timing, CPU/string/JSON/regex/sort/date/DOM/storage/canvas benchmarks, WebCrypto SHA-256/ECDSA/randomUUID timing, surface timings, worker memory-page latency, per-section telemetry
- storage/cookies/cookie attributes (SameSite/Secure/Partitioned)/IndexedDB databases/CacheStorage/storage manager/WebAuthn/ApplePay/battery/sensors
- loadState (runInSession, firstInSession, previousRun, navigationType): marks whether this page execution is the first in the current tab/session or a later load, so reference and served runs can be compared in the same load state
- network/connection/fetch/streams/WASM/iframe messaging/document extras/permissions
- interactive behavior pad (pointer/mouse/touch/coalesced/predicted/scroll/wheel/keyboard/copy-paste/motion/orientation capture with derived velocity, turning angle, pressure, key intervals, dwell, scroll delta, trusted/untrusted counts and digest)
