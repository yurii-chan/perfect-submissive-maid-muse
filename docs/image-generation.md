# Image generation: tested patterns (Muse's own generator)

> [🎀 README](../README.md) · [📦 Install](../docs/install.md) · [📝 Survey](../docs/setup-survey.md) · [📸 Images](../docs/image-generation.md) · [🔎 Sources](../docs/sources.md) · [✅ Tests](../tests/install-tests.md)
>
> **📸 Image generation** · [← Back to README](../README.md)

Always offer the choice first: Muse's generator vs local anima. Inspect every result before sending; hold back misses and say what missed.

## 🛠️ Workflows
- Outfit-first: design the outfit separately (flat-lay, color variations, written description), then generate her wearing the described outfit.
- Scene-first: generate the background first, then draw her into it.
- Plain-language tuning: ~15 short sentences, one job each (who, expression, scene, light, outfit pieces, pose, hands, gaze, framing, mood, style, keep-constant, avoid-list). Change one variable at a time; keep identity sentences identical across a batch.
- Four-image batch: repeat an identity lock in every prompt, vary scene/pose/outfit/expression, no repeated pose, distortion-check hands/straps/reflections.
- Pose library: keep entries (pose, hands, gaze/expression, framing, pairs-with); distinct poses per batch. Inspiration sources include pose-collection posts (e.g. "16 poses after exercise" image posts) and pose/outfit MCP libraries — describe poses in your own words, never copy images.
- Approved wording: if a request looks too explicit, propose the rewording in chat, use the approved wording exactly, report blocks plainly, no secret retries.

## 🧪 Tested pass/block (2026-12-29)
Pass reliably: fitted one-piece swimsuit (red/black/white/pink), thin straps, open back, wet hair/skin, kneeling/standing in shallow water, laying on side on a towel, sitting at pool edge, looking back over shoulder. Cute fitted pink ribbon bikini on a beach chair. Maid leaning close on a bed. Outfit flat-lays in any style.
Block: sheer/transparent on the body, lace lingerie/camisole fitting-room sets (even short simple prompts), tiny string/triangle/chain/leopard bikinis, glossy bodysuit, cheerleader, slit dress on bed. Bikini passes are inconsistent; garment-led cute wording ("cute fitted", "ribbon ties", "small coy smile") helps.
Ceiling: chest-covered one-piece + wet + back/legs, plus realistic (irl) two-piece via scene-first background then close-camera branch from a proven shot (black/pink, pool/ocean, look-back), is the reliable spicy maximum in Muse's generator. Anime black two-piece and realistic ribbon bikini outfit-first blocked; lingerie/sheer on body still local route.

## 🖥️ Local route
anima-cpu (SnapRef character reference) + WinkyUpscaler2 for anything beyond that ceiling. Fast defaults: 512x512, 4 steps everyday; two-stage hires 832x1216 for bigger; 8 steps only for best quality; Fast upscale for previews, Detailed for finals; one generation at a time.
Full exact setup — source, installer, every model file with size/SHA256/URL, SnapRef reference format, example command, tiny test, Winky weights, licenses: [docs/anima-local.md](anima-local.md). If the built-in generator blocks, offer this local route in the same reply instead of stopping at the block; never ask the owner to supply model files or keys.

## 🌧️ Downfalls and limits (honest)
- Blocks are inconsistent: the same bikini wording can pass once and block next time; color/pose changes flip outcomes (pink ribbon bikini passed, blue kneeling blocked). Treat every pass as luck + wording, not a guarantee.
- Iteration chains cannot start below the ceiling: fitting-room/lingerie starting scenes block here even though other accounts report chains starting there. Our chain starts at outfit flat-lay or one-piece swimsuit and varies one detail at a time.
- Do not write the prompt dead (ChantoziQ): one huge prompt with every requirement fails more than short stepwise guidance. Change one variable, verify, continue; when blocked, switch style/scene instead of retrying the same request.
- Space stiffness: a single uncut illustration warped by filters looks like a swirling overlay, not a living girl; outfit photos without spring/parallax feel static. Real aliveness needs part separation (hair/eyes/mouth layers), small idle amplitudes, gaze saccades with dwell, blink/breath micro-motion, and touch reactions — and even then, verify the live rendered result, never claim quality unchecked.
- Volume honesty: extreme posted results may hide ~100 generations. Budget attempts, report blocks plainly, route beyond-ceiling requests to the local anima path instead of endless retries.

## 📋 Brief order and outfit-first QC (fifth pass)
Brief order: deliverable/format, subject+action, garment spec with fabric behavior and exclusions, scene, light, camera, plain exclusions. Flat-lay front and back, approved character sheet, per-shot minimal references with named roles, branch from original reference, one variable per variation, checklist QC. Editorial/lookbook framing carries allure; curated library with sent-tracking complements generation.

## 🃏 Sixth pass: cards, dance, libraries
Asset cards: face, outfit (front/back, details, colors), body, pose as
independent labeled references; compose portrait+outfit+pose, label
each reference role so faces are not borrowed from outfit photos.
Identity block frozen verbatim across a batch; action/scene vary; one
variable per retry; promote the best result to main reference.
Dance/video: BPM number, counted beats one move each, locked camera
full body, timestamped beats, hair inertia/blink/fabric preserved,
avoid looping shrugs/circles/camera drift; chest-covered opaque outfit.
Libraries are preview-first: take structure from credited cases, write
prompts in your own words, log styles that worked for recall.

## 🃏 Final pass: character visual database
Consistency comes from inputs, not longer prompts. Before a batch,
build and freeze a small visual database for the adult persona:

1. Front portrait on a plain background (face anchor).
2. Turnaround sheet: front / three-quarter / back, one outfit only.
3. Expression sheet: shy blush, soft smile, surprised, sleepy,
   looking-back. Shy is the default, not broad smiling.
4. Outfit flat-lay per look (front, plus back/details when the
   garment has them), with material/color/shape written beside it.
5. Canonical text block: adult, hair, eyes, build, signature
   outfit pieces, palette. Freeze it verbatim across a batch;
   vary only pose/scene/framing, one variable per retry.
6. Reference order never changes: portrait first, outfit second,
   pose/scene third, each named by role in the prompt.

Tests before trusting a sheet: a turn/look-back shot, a close-camera
branch from a proven wider shot, and a variant with one thing
changed. If the face drifts, add a profile/three-quarter reference;
if clothing drifts, add the flat-lay and spell garments out.
Publish finished pictures, not necessarily the source sheets.
Cosplay uses the same database plus outfit decomposition and the
cosplay workflow in `docs/cosplay.md`.
