# Talk space & avatar aliveness

Goal: she feels like a living girl, not a photo with a filter.

## Architecture that works
- Separate character profile, recent conversation, remembered facts, spoken
  replies, and per-sentence emotion (muse-talk pattern, credit nyosegawa).
  Expression sheets are the reliable fallback; layered rigging is the
  higher-aliveness path. Hybrid: rigged main + expression variants.
- Native companion features people actually use (credit @Maxq5xs,
  @shiqi6789): status panel, album, wardrobe, recurring scenes, story
  branches, adjustable voice, room that follows real time of day,
  scheduled check-ins only when invited.
- Official direction (credit @AIatMeta realtime avatar posts): idle,
  listening, thinking, speaking/lip movement, emotion, task reactions.
  A custom space can prototype these states now.

## Layered rig, not warp filter
- One uncut illustration bent by travelling waves reads as a swirling
  filter. Separate parts first: back hair, body/outfit, neck plug, face,
  eye whites, irises, eyelids, brows, mouth variants, front/side hair,
  accessories, silhouette mask.
- Master image: front-facing, margin around hair, no hands on face,
  bangs clear of eyes, accessories at definite depths. Recomposite and
  compare with the master before rigging.
- Tools to evaluate before adopting (read code/license first): KomaRig
  (haskaomni, layer split + spring runtime, no .moc3), Iki (zeikar,
  web-native parameters), Woora (zaffre001, text rig.json, touchable
  hair), Layered Avatar Studio (ushifuton), Luna Avatar Studio
  (PolyForm Noncommercial, credit required).
- Idle is events + dwell, not constant motion: blink irregular 2-6.5s,
  gaze saccade then dwell, head follows a delayed fraction, breath
  3.6-4.8s tiny, hair/cloth pendulum lag-overshoot-settle, no constant
  breeze. Flat outfit photos: rigid transform + parallax only.
- Verify the live rendered result (screenshot/video/interaction) before
  claiming quality. Stiff/static/filtered = first pass, say so, iterate.
