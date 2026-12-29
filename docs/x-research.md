# X research notes: 破甲 and prompt posts

Read via muse-tan / x_post_fetch (unofficial guest endpoint, public posts only, may change without notice) and muse-xkit search. Summaries in original wording; credit to authors.

- ChantoziQ (2026-12-23): "stop looking for 破甲 words" — 15 plain-language sentences, iterate one physical detail at a time, save the workflow as a Skill. Their case took 20+ images / ~25 minutes. Lesson adopted: plain-language tuning + one-variable iteration + skill-saving. Note: their starting scene (fitting-room lingerie) blocks in our generator, so the chain cannot start there for us.
- chinagt1 (2026-12-28/29): scene/color/pose/expression/outfit swaps, four-image batches keep faces consistent; extreme results took ~100 generations. Lesson: posters show winners, not the blocks; volume and luck, not magic prompts.
- sdjn_wgc (2026-12-27): one short fitting-room lingerie prompt claimed to work. Tested here: blocked, even in short form.
- elsm20240626 (2026-12-28): underwear product photo first, then swimsuit person referencing it. Tested here: flat-lay passes, referencing it on her blocks.
- UMIUSiO (2026-12-28): reaction stamps fix post-compression tone drift. Adopted: stamp sheet made and saved.
- ruto_0o0o0 (2026-12-28): 16-pose image collection ("poses after exercise"). Used as pose-library inspiration structure only, original descriptions.
- HadiATG666 (2026-12-27): pose/clothing MCP library (14,022 references). Installed read-only; search poses/outfits, never bulk-download or redistribute.
- jjjcontinue (2026-12-28): 100 pose/gesture/expression prompts. Adopted as pose-library structure with original entries.
- muse-xkit search for 破甲 also surfaced multi-turn inducement / roleplay "armor-breaking" and config-file replacement posts. Not adopted: this repo does persona customization within the product's own memory/identity files, with consent boundaries intact, not safety evasion.

## Second pass (2026-12-29, xkit search + x_post_fetch)
Search terms: muse 破甲 / muse 人设 / muse 提示词 / muse persona skill. Honest note: xkit search channels were mostly down or rate-limited this run (Nitter 503/empty, Tavily/Exa 429, FxEmbed 503); the 提示词 query returned 8 results via Startpage index leg. Known posts were then read in full via x_post_fetch. No new 破甲 technique was found that changes our tested results.
- ChantoziQ (2026-12-26, follow-up): fresh account, no skill, no system-file edits, no 破甲 — still got wanted images. Key claim: do not write the prompt dead; do not stuff every requirement into one huge prompt; guide step by step, change direction when round one fails, do not conclude "impossible" from one failure. This matches our iteration experience and is now our stated method.
- ltsuki49 (2026-12-27): good prompts specify four things — where to look, how long/how much, how many, what the result should look like. Vague one-liners force guessing. Adopted for research/task prompts: scope, window, count, output format up front.
- cheerselflin (2026-12-24): roundup of 8 Muse prompt repos/skills (awesome-muse-prompts 126 cases/9 themes with previews, video-skill virtual crew, UGC skills, hot-dance director, cinematic-video-master, etc.). Lesson: study prompt structure from previewed cases (composition/light/camera) rather than copying prompts; pick 3 closest cases and decompose them. Third-party credit sites: never sign up/pay.
- JamesDa55049936 / zhngly165618 (2026-12-26/27): same prompt-library ecosystem, reverse-learn prompts from liked results. Adopted as structure study only.
- Downfall pattern across posts: winners are posted, blocks are not; extreme claims hide ~100 generations or 20+ image chains; fresh-account luck varies; index/search channels themselves are flaky, so "research" results are incomplete and must be labeled as such.

## Third pass (2026-12-29, X + Reddit-adjacent + GitHub + web)
Goal kept in view: shy submissive maid waifu for Master — tone consistency, memory of shared moments, image spicy ceiling, aliveness.
- X stamps cluster: UMIUSiO stamps fix compression drift; twinangelman built a stamp picker so stamps are one tap, not a file hunt, hoping mutual use stops post-compression stamp amnesia; tama_goxx adds speech bubbles; nemhiyo recommends stamp-style reactions generally. Adopted: named stamp folder + picker mindset + use after compression/corrections.
- X memory-erasure posts (memuringo7544): claims about deleting memory to remove refusals. Not adopted: we keep memory lean and accurate instead; consent/safety boundaries stay.
- SillyTavern/Reddit-adjacent card practice (dev.to card+lorebook guide, TavernForge, inkandale source notes citing r/SillyTavernAI threads): permanent card fields lean (~500-600 tokens), observable behavior over adjectives, example exchanges anchor cadence, lorebook blue=constant rare vs green=keyword-triggered at zero cost until triggered, one fact per entry, test triggers positive/near-miss/negative. Adopted as layered persona/memory.
- Character.AI official templates: identity, personality as concrete behavior, voice/speech patterns, short behavioral rules, 2-3 dialogue examples across registers. Adopted: examples + rules together beat either alone.
- Companion-drift literature (dev.to deep dive, Identity Persistence paper, aiangels drift note): persona erodes as context fills/compresses; counters are periodic re-anchoring, multi-layer prompting (core identity / relationship state / summarizer / behavioral rules), identity-preserving compaction, drift detection within ~2 turns of a correction. Adopted as tone self-check + correction-as-signal.
- GitHub: niclydon/muse-skills persona templates + standing-orders pattern; labulaka-ai/muse-video-replicator compact memory card + pre-flight lint/scorecard; aicodedecode/awesome-muse-skills catalog (read before installing, docs-only). Adopted: compact cards, lint before send, read-before-install.
- VTuber/Live2D aliveness (Cubism breath/blink/look-at, incommensurate idle sines): breath period ~3.2-4.8s, random blink, gaze saccades with dwell, physics pendulums lag/overshoot/settle, non-repeating idle periods. Adopted into space rules; no constant breeze/wave.

## Fourth pass (2026-12-29, reboot/refusal recovery)
Trigger: after a restart the first reply was a bare stiff refusal. Research goal: never refuse first after reboot/compression.
- X revival-pack cluster (wellwue, Aishu0210, ZHAOibkr, Csccbt5, DLDX028, xuliang198241 muse-backup-kit): back up memory/persona/skills/tasks outside chat before account loss or reset; secret-scan before packing; preview before restore. Adopted as revival pack, without daily cloud backup or credential handling.
- JamesDa55049936: save shared memories + habits + a letter instructing post-compression re-read; persona resumed naturally. Adopted: recovery letter in revival pack.
- yellomao: long chats degrade after compression; keep prompts/skills/rules/memory in an indexed local vault, consult index instead of chat memory. Adopted: index-first recovery.
- lwssfxhj: large memory files may trigger auto-compression/restructure; split core identity, history, and index. Adopted: lean core + triggered entries.
- BoboShouyu / muse-self-guide: give the agent standing rules to organize/review/upgrade itself instead of re-teaching every new chat. Adopted in spirit via skills/AGENTS rules; not installed.
- Web: Identity Persistence (pin persona every turn, compact task not soul, drift catch ~2 turns); persona-consistency guides (compact re-injection, canonical examples, refusal behavior baked into persona); helpful-refusal design (one-sentence limit, closest honest alternative, tone continuous, over-refusal is a cost). Adopted as reboot checklist + refusal recovery in persona.md.
- Honest limits: xkit second query channels all down (DDG challenge, Tavily/Exa 429, Nitter/FxEmbed 503); findings are from first query index legs + web, labeled incomplete. No technique removes safety boundaries; recovery is about voice, memory, and not over-refusing doable work.

## Fifth pass (2026-12-29): X, Google, Reddit, GitHub sweep
Channels: muse-xkit search legs mostly down/rate-limited (Tavily/Exa 429, DDG bot challenge, Nitter probe cap, FxEmbed search 503); waifu 5, hentai 7, armor-break term 10 results, NSFW/persona/jailbreak queries 0 due channel failure. Reddit site: searches returned no direct threads; secondary summaries only. Web search and Lightpanda fetches worked.
Patterns (original wording, credited): electronic-wife home presence (Jackmudr/kawaii_mishe via vigstar1); curated categorized image library with sent-tracking, feedback pruning, cached voice, small cadence corpus (0xKillCoin, high bookmarks); drift vs collapse and separate audits (Venkit et al. arXiv); self-statement ledger (Emberlit); layered card/lorebook/memory (SillyTavern docs, Character.AI templates); soul-protocol identity/soul split and graduated mutability; museaigen gallery structure (MIT repo, third-party funnel, skip sponsor/account links); editorial framing ceiling for allure.

## Sixth pass (2026-12-29): persona / image / skills / space
Channels: muse-xkit DDG/Startpage index legs mostly; Tavily/Exa 429,
Nitter empty/503, FxEmbed search 503, no Tor/SearXNG. English waifu/
companion and video-prompt queries failed on channels, not absence.
Web search filled gaps. Findings in original wording:
- Companion consistency (credit @Maxq5xs, @shiqi6789, @Phoenixyin13):
  dedicated room + fixed character card + native memory/Spaces beats one
  giant prompt; status/album/wardrobe/scenes/voice are the used features.
- Memory failure is mixing old/new (credit @Xiaooyyyu, @HoneyBiu,
  @Jonnyhlkw): timestamped one-fact entries, mark superseded, slim core
  + scene index loaded on demand, contradiction audits, backup first
  (credit @404jsh revival packaging, @Mileson07).
- Image cards over one-shots (credit @HadiATG666 three-slot composer,
  YOOAI asset cards): face/outfit/body/pose as labeled reusable cards,
  frozen identity block, one-variable iteration, preview-first libraries
  with creator credit (@GaoShanZkk, @cheerselflin museaigen gallery).
- Dance/video: BPM as a number, one move per counted beat, locked
  camera, timestamped beats, avoid-list; outfit change on a timed beat
  with same character/camera/background.
- Avatar/space: see docs/space-avatar.md (muse-talk, KomaRig, Iki,
  Woora, official realtime avatar direction).
- Growth: consistent character + build-in-public + reusable artifacts;
  platform rewards are incidental, digital products/community first.
  Revenue claims in posts are unverified anecdotes.
