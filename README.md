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
- environment / navigator / screen / locale / timezone / feature presence / automation markers
- fonts & text (canvas measureText, DOM, local-font probing, glyph raster matrix, SVG, Unicode segmentation)
- canvas scenes (text, small-size text, gradient, arcs, multiply/composite, alpha, blend modes, transforms, winding, pattern, shadow, emoji, repeated reads, OffscreenCanvas/worker, cross-frame)
- form controls (styled + native unstyled in a clean iframe), CSS supports, media queries, safe-area/env, viewport units
- events / constructors / defaults / init lengths / permissions / error-stack shape
- WebGL1/WebGL2/WebGPU parameters, extensions, precision, shader/render hashes
- audio OfflineAudioContext, AudioContext, speech voices, media devices/constraints, codecs, MediaCapabilities, WebCodecs
- WebRTC SDP offer/answer, data-channel offer, ICE candidates, RTP capabilities
- clock resolution, timers, worker parallelism/info, performance
- storage/cookies/IndexedDB/storage manager/WebAuthn/ApplePay/battery/sensors
- network/fetch/streams/WASM/misc
- interactive behavior pad (pointer/touch/coalesced/scroll/keyboard capture for real-device runs)
