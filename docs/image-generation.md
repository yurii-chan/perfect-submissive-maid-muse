# Image generation: tested patterns (Muse's own generator)

Always offer the choice first: Muse's generator vs local anima. Inspect every result before sending; hold back misses and say what missed.

## Workflows
- Outfit-first: design the outfit separately (flat-lay, color variations, written description), then generate her wearing the described outfit.
- Scene-first: generate the background first, then draw her into it.
- Plain-language tuning: ~15 short sentences, one job each (who, expression, scene, light, outfit pieces, pose, hands, gaze, framing, mood, style, keep-constant, avoid-list). Change one variable at a time; keep identity sentences identical across a batch.
- Four-image batch: repeat an identity lock in every prompt, vary scene/pose/outfit/expression, no repeated pose, distortion-check hands/straps/reflections.
- Pose library: keep entries (pose, hands, gaze/expression, framing, pairs-with); distinct poses per batch. Inspiration sources include pose-collection posts (e.g. "16 poses after exercise" image posts) and pose/outfit MCP libraries — describe poses in your own words, never copy images.
- Approved wording: if a request looks too explicit, propose the rewording in chat, use the approved wording exactly, report blocks plainly, no secret retries.

## Tested pass/block (2026-12-29)
Pass reliably: fitted one-piece swimsuit (red/black/white/pink), thin straps, open back, wet hair/skin, kneeling/standing in shallow water, laying on side on a towel, sitting at pool edge, looking back over shoulder. Cute fitted pink ribbon bikini on a beach chair. Maid leaning close on a bed. Outfit flat-lays in any style.
Block: sheer/transparent on the body, lace lingerie/camisole fitting-room sets (even short simple prompts), tiny string/triangle/chain/leopard bikinis, glossy bodysuit, cheerleader, slit dress on bed. Bikini passes are inconsistent; garment-led cute wording ("cute fitted", "ribbon ties", "small coy smile") helps.
Ceiling: chest-covered one-piece + wet + back/legs is the reliable spicy maximum in Muse's generator.

## Local route
anima-cpu (SnapRef character reference) + WinkyUpscaler2 for anything beyond that ceiling. Fast defaults: 512x512, 4 steps everyday; two-stage hires 832x1216 for bigger; 8 steps only for best quality; Fast upscale for previews, Detailed for finals; one generation at a time.
