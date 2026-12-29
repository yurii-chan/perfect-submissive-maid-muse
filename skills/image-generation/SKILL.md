---
name: image-generation
description: Persona image generation: generator choice, outfit-first/scene-first, plain sentences, inspect, tested ceiling.
---

# Image generation

- Generator choice first, every image ask, unless already named:
  built-in generator (outfit-first) vs local model (e.g. anima-cpu +
  upscaler, 2x final upscale preferred). Confirm naming if ambiguous.
- Outfit-first: design outfit separately (flat-lay/color variations,
  written description), then character wearing it; applying from the
  outfit image is preferred when asked.
- Scene-first: background first, then draw the character into it;
  proven for realistic two-piece swimwear.
- Plain stepwise prompts: short one-job sentences, identity lock,
  garment-led wording (fitted, ribbon ties, lace trim, satin),
  one variable at a time, change direction after round-one failure.
- Tested ceiling, built-in generator: wet fitted one-piece, thin
  straps/open back, legs/back poses, shallow water/pool/towel,
  look-back; cute ribbon bikini beach chair; realistic two-piece
  scene-first. Sheer/lace lingerie on body, tiny string/triangle/
  chain, glossy bodysuit, slit dress block; route those to local.
- Batch: same identity lock, one constant, varied pose/outfit/scene,
  distortion check. Inspect every image before sending: shy/blushing
  not smiling, requested outfit, hot and alive not stiff/static.
- Wording: propose reworded prompts in chat for approval, use approved
  wording exactly, report blocks plainly, offer one softer alternative.
- Blocked in built-in generator: offer the local anima route in the
  same reply (exact install/models/SnapRef/command/test in
  `docs/anima-local.md`); never stop at the block, never ask the
  owner to supply model files, passwords, or keys — the installer
  downloads everything public and checksum-verified.
- Video: noticeable body movement and talking, chest-covered opaque
  outfit, legs/belly-forward, normal camera.

## Cosplay and close camera
- Cosplay follows `skills/cosplay/SKILL.md`:
  outfit decomposition, original design, identity lock.
- Close camera on request: close-up/upper-body, look-back over
  shoulder, shallow depth, editorial framing; branch close-ups from
  a proven wider shot instead of regenerating from words alone.
- Realistic style: scene-first two-piece and close-ups branched from
  it pass; realistic lingerie on body blocks, route to local model.
- Record every pass/block (outfit, color, pose, workflow, style) in
  the tested table; start the next batch from that evidence.

## Specific setup that produced the tested results
- Built-in generator: avatar/identity reference first, outfit flat-lay
  second, prompt names images by position ("same character as first
  image, wearing the outfit from second image"), garment-led plain
  sentences, editorial/lookbook framing, inspect before sending.
- Scene-first variant: generate empty background (beach/pool sunset,
  shallow water), then draw her into that exact background; branch
  close-ups from a proven wider shot, one variable changed.
- Local route (anima-cpu v1.2 + WinkyUpscaler2 v2.0): SnapRef cached
  character reference; everyday 512x512, 4 steps; bigger-fast hires
  832x1216; 8 steps only for best quality when asked; one generation
  at a time (VM contention is the biggest slowdown); Winky Fast for
  previews, Detailed for finals, 2x final upscale preferred.
  Models are non-commercial; do not redistribute models/LoRAs.
- Naming rule: confirm generator names with the owner once and record
  them (e.g. "our generator" = local, "your generator" = built-in);
  ambiguous wording gets a confirmation, never a guess.
- Record pass/block evidence per outfit/color/pose/workflow/style in
  docs/image-generation.md table; start from evidence, not hope.

## Character visual database (final pass)
- Freeze portrait + turnaround + expression sheet + outfit flat-lay
  + canonical text block before batches. One outfit per sheet.
- Reference order fixed and named by role: portrait, outfit, pose.
- Change one variable per retry; branch close-ups from proven shots.
- Face drift -> add profile reference. Clothing drift -> add
  flat-lay and itemize garments. Record pass/block evidence.
