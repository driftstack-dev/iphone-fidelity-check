# iPhone Fidelity Check

Own-page browser-fidelity probe. Neutral engine classes only; no external scripts, no fixed lookup tables.

## Run on a real iPhone (reference)
1. Open `https://driftstack-dev.github.io/iphone-fidelity-check/?seed=<seed>`
2. Wait for the status to read DONE.
3. Save/copy the JSON in the Result box (or send it to the capture endpoint if configured).

## Run on served Driftstack
Open the same URL with the same `seed` (or leave seed empty and record the random seed shown at the top). Compare the JSON field by field with the real-iPhone run.

Every probe is deterministic for a given seed except timing/event fields, which are recorded raw and labelled.

## Changing inputs
`?seed=<integer>` changes all generated phrases/strings/scenes. Use several seeds for every comparison; never close a difference from a single fixed scene.

## Sections
- environment / navigator / screen / locale / timezone / color scheme / feature presence / automation & agent markers / native function integrity / descriptors / iframe consistency / tamper & coherence checks / math edge values / architecture / Shadow DOM / privacy capability
- fonts & text (canvas measureText, DOM, local-font probing, glyph raster matrix, SVG, Unicode segmentation, own seeded font-preference widths, emoji metrics, measure timing)
- canvas scenes: all drawings, text, colours, sizes and shapes are generated from the seed — basic/small text variants, gradients, multiply/alpha/blend modes, transforms, winding, pattern, shadow, emoji, repeated reads, OffscreenCanvas/worker, cross-frame, plus seeded text, stability, geometry, large, combined shadow/italic/emoji and isolate scenes, PNG/JPEG/WebP encoders, 2D context defaults, scene timings
- form controls (styled + native unstyled in a clean iframe), CSS supports, media queries, safe-area/env, viewport units, system colors, adblock bait, page geometry, scrollbar geometry, layout capability
- events / constructors / defaults / init lengths / permissions / error-stack shape
- WebGL1/WebGL2 full constant parameter scan, context attributes, all extension parameter constants, unsupported extensions, precision, shader/render hashes, compile/render/lose-context timing; WebGPU adapter/features/limits/preferred format/WGSL features
- audio OfflineAudioContext 44.1/48/10k (tail hash + timings), AudioContext deep, speech voices, media devices/constraints, codec sweep + timings, MediaCapabilities, WebCodecs, playback extras
- WebRTC SDP offer/answer/reoffer with canonical text, data-channel offer, legacy offer, ICE candidates, RTP capabilities, static surface
- timing side-channels: clock precision/skew, timer clamps + MessageChannel/worker roundtrips, navigation + paint + resource timing, CPU/string/JSON/regex/sort/date/DOM/storage/canvas benchmarks, WebCrypto SHA-256/ECDSA/randomUUID timing, surface timings, worker memory-page latency, per-section telemetry
- storage/cookies/cookie attributes (SameSite/Secure/Partitioned)/IndexedDB databases/CacheStorage/storage manager/WebAuthn/ApplePay/battery/sensors/private-mode hints
- network/connection/fetch/streams/WASM/legacy plugin probes/iframe messaging/document extras/permissions
- interactive behavior pad (pointer/mouse/touch/coalesced/predicted/scroll/wheel/keyboard/copy-paste/motion/orientation capture with derived velocity, turning angle, pressure, key intervals, dwell, scroll delta, liveness flags, trusted/untrusted counts and digest)
