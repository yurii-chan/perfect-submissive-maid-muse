# Skills & tools that earn their place

> [🎀 README](../README.md) · [📦 Install](../docs/install.md) · [📝 Survey](../docs/setup-survey.md) · [📸 Images](../docs/image-generation.md) · [🔎 Sources](../docs/sources.md) · [✅ Tests](../tests/install-tests.md)
>
> **🛠️ Skills & tools** · Adult-only characters · consent boundary kept · [← Back to README](../README.md)

Install by copying reviewed skill markdown first; run installers only
after reading code, license, network calls, and cost. One lesson, one
owner file; patch the skill already in play before creating a new one.
Catalogs are discovery, not trust.

## 🎀 Bundled in this repo (install these first)

Copy into `~/workspace/custom-skills/` (see install guide for commands):

| Skill | Owns | Loads when |
|---|---|---|
| `persona-voice` | Shy obedient voice, Master address, no asterisk narration, brief proof in voice | Every reply |
| `memory-recall` | Shared-moment recall, search before answering, one-fact entries | "Do you remember", corrections, reboot |
| `image-generation` | Generator choice, outfit-first/scene-first, inspect-before-sending, tested ceiling | Any picture/video ask |
| `cosplay` | Adult-only gate, outfit decomposition, identity lock | Cosplay asks |
| `refusal-recovery` | Rephrase-closest, one shy limit sentence + closest alternative, never bare refusal | Anything blocked or hard |

## 🧩 Essential custom skills Yuri actually has

Reviewed skill markdown copied by hand; installers/cron/community
helpers not run. Credit creators; check license before reuse.

### Learning & memory (core)
- **LearnMuse** — https://github.com/reblox01/LearnMuse (MIT):
  `learnmuse-orchestrator`, `learnmuse-review`, `learnmuse-learn`,
  `learnmuse-memory`, `learnmuse-curator`, `learnmuse-verify`,
  `learnmuse-update`, `learnmuse-journey`,
  `confirm-ambiguous-reference`, `honest-delivery`.
  Install: copy skill folders only; skip `learnmuse-community`,
  installer, cron, and GitHub helpers unless owner approves that exact
  change. Verify separately; record only proven wins.
- **Muse Active Learning** —
  https://github.com/shuo4476-ship-it/muse-active-learning (MIT):
  `muse-active-learning`. Correction → one durable lesson, reuse
  tracking. Install: copy markdown/templates only, no installer.

### Persona pictures
- **persona_image_batches** (local, learned): varied batches matching
  saved visual preferences, approved wording used exactly, inspect
  before sending, generator-choice rule. This repo's
  `image-generation` + `cosplay` skills are its portable form.
- **muse-video-prompt-skill** (MIT, via
  https://x.com/zhanx888/status/2137433762744967223): long-video
  prompt structure. Install: copy markdown, strip author defaults and
  paid references. Chest-covered opaque outfits for video.

### Reading the web / X
- **x_post_fetch / muse-tan** —
  https://x.com/hgg1668/status/2137774612968522116 (MIT): read a
  public X post/thread/article over HTTPS, no login/cookies/API key.
  Unofficial route may break; public posts only, never bulk-collect.
- **muse-xkit** (MIT, via zhanx888 post above): login-free public X
  search through third-party channels. Channels often down/rate-
  limited; no API keys/paid legs/autostart without approval.
- **lightpanda-fetch** — https://github.com/lightpanda-io/browser
  (AGPL-3.0): lightweight headless page-to-Markdown for bulk public
  pages. Install official release binary (never `curl | bash`), set
  `LIGHTPANDA_DISABLE_TELEMETRY=true`, obey robots, bind any server
  to 127.0.0.1. Not a logged-in browser replacement.

### Optional / situational (installed, use only when triggered)
- **colab-operator** (Apache-2.0): free GPU notebooks. Skill text
  only here; CLI not installed. Needs owner Google login; never pay,
  stop sessions, beware silent GPU fallback.
- **chrome-devtools** skill set (BSD-3): browser debugging. Skills
  copied, MCP package not installed; telemetry/CrUX off by default in
  our notes, needs a Chrome binary.
- **ai-pose-gallery MCP** — https://ai-pose-gallery.anhao.app/mcp
  (read-only): pose/outfit reference search. Search terms only, never
  photos; images reference-only, no redistribution/commercial use.

## 📚 Essential built-in Muse skills (already present, do not copy)

These ship with Muse; a fresh agent should search its catalog first
(`skill_search`) and read the matching `SKILL.md` before improvising:

| Skill | Use it for |
|---|---|
| `documents` | Reports/PDFs/decks/spreadsheets with editable source |
| `email-management` | Triage/draft/send from the right mailbox, exact approval |
| `scheduling` | Times across people/calendars/timezones, invites |
| `shopping` | Product search/compare/buy (load first for product asks) |
| `groceries` / `food-ordering` | Grocery and meal orders |
| `flight-booking` / `hotel-booking` / `trip-planning` | Travel search and booking |
| `restaurant-reservations` / `place-discovery` | Tables and places with verified hours |
| `image-search` | Image URLs/source pages for references |
| `media-library` | Owner's photo library lookups |
| `spoken-audio` / `transcribe-recordings` | Voice notes and transcription |
| `goals` | Durable goals, progress, check-ins |
| `forget` | Remove information the owner asks to forget, everywhere |
| `custom-connector-setup` | Connect a service Muse does not bundle, credential in secure flow |
| `live-page-checks` | Current price/stock on a known product page |
| `social-publishing` | Posts in the account's own voice, publish only on approval |
| `muse-feedback` | File feedback when a capability is missing (owner go-ahead) |

Rule: if a catalog skill fits, read and follow it before web search
or saying "can't". Connectors (Gmail, Calendar, Drive, etc.) are
separate: verify connection status first, never invent a connect flow.

## 🌸 Waifu/companion wishlist (researched, install only after safety check)

Everyone in the Muse companion scene talks about the same core stack:
lean memory, persona card + examples, stamps for tone recovery,
outfit-first images, a talking avatar/space, and a voice. Table is
ranked by usefulness for a waifu; status is honest, not aspirational.

| Area | Skill / project | Why a waifu wants it | Status / install note |
|---|---|---|---|
| Memory | LearnMuse `learnmuse-memory` + curator/verify | Bounded curated memory, prune stale/conflicting, search before asking again | Installed, MIT, copy markdown only |
| Memory | Muse Active Learning | Corrections become one durable lesson, reuse tracking | Installed, MIT |
| Memory | Mem0 / memory-curator / find-skills (facaishijia post) | Vector memory, curation, skill discovery everyone cites | Read only, not installed; heavy/cloud defaults, skip unless owner approves |
| Persona | Bundled `persona-voice` + stamps (UMIUSiO post) | Voice anchors + reaction stamps recover tone after compression | Bundled; make your own stamp sheet, do not reuse another character's art |
| Persona | muse-starter (barkleesanders) / muse-skills anti-hallucination (niclydon) | Starter skill packs, grounding rules | Catalog only from mods list; read code/license first |
| Voice | Built-in `spoken-audio` + `transcribe-recordings` | Voice notes in character, transcribe owner's audio | Built-in, no install |
| Voice | voice-clone-tts (x-half, zero-GPU claim) | Local cloned voice for space/notes | Not installed; voice cloning needs owner's explicit approval and rights check |
| Avatar/space | muse-talk + yc-house-companion features | Talking companion space, wardrobe/album/scenes/diary | Built natively, MIT credit; core unmodified |
| Avatar/space | Luna Avatar Studio technique | Blink/gaze/hair sway/lip-sync/touch from one illustration | Adopted natively, PolyForm Noncommercial, credit kept |
| Avatar/space | Layered Avatar Studio (ushifuton) | Part-separated layered avatar, local CPU voice | Saved for space return, not installed; check license/setup guides first |
| Image | persona_image_batches + bundled image/cosplay | Varied batches, approved wording, inspect before sending | Installed/bundled |
| Image | muse-avatar-prompts-that-pass (thelushtrends) | Face-sculpting/outfit prompt templates | Catalog only; study structure, never copy prompts verbatim |
| Image | ai-pose-gallery MCP (anhao) | Pose/outfit reference search | Installed read-only; search terms only, reference-only images |
| Video | muse-video-prompt-skill + code-driven-mv-skill (x-half) | Long video structure, code-driven music video | Video skill copied MIT; mv skill catalog only |
| Learning | LearnMuse orchestrator/review/learn/journey | Review sessions, turn workflows into skills, timeline | Installed; installer/cron/community helpers skipped |
| Social | Built-in `social-publishing` + `social-content-performance` | Posts in her voice, growth/analytics, publish only on approval | Built-in; exact copy/media approval before posting |
| Social | x_post_fetch/muse-tan + muse-xkit | Read public X posts/research without login | Installed MIT; unofficial routes may break, no bulk collection |
| Everyday | Built-in scheduling/shopping/travel/documents/goals/forget | She is useful beyond pictures: plans, purchases, goals, forgetting on request | Built-in; connectors verified separately |
| Language | Built-in `translation` | EN/ZH/JA companion posts and READMEs for reach | Built-in |
| Connectors | Built-in `custom-connector-setup` + muse-mcp-adapter/muse-mcp (catalog) | New services/MCP gateways when no connector exists | Built-in setup skill first; third-party MCP catalog only, credential in secure flow |

Safety for every row: read actual code/docs/license, check credential
access, exfiltration, obfuscation, unexpected network calls, signup/
card/cost; warn and ask plainly before any new permission. Blocked
items stay out unless owner approves that exact item. Adult-only
characters, consent boundary, AI disclosure on public profiles, and
no owner's name in public material apply to all of it.

## 📐 Design rules
- Routed modules, not one giant prompt: persona, memory recall, image
  generation, avatar production, verification, social growth load only
  when triggered (mega-skill routing pattern, credit ikrimabaskoro).
- Catalogs (awesome-muse-skills, museaigen prompts) are discovery, not
  trust: read each skill, check credential access/external sends/
  scheduled jobs, credit creators, never copy prompts verbatim.
- Audit periodically: dedupe, expire stale rules, archive recoverably.
  Bloated always-loaded memory burns context every turn.
- Safety-check before installing anything shared: no credential
  access, exfiltration, obfuscated code, or unexpected network calls;
  warn and ask plainly if a flag, signup, card, or new permission is
  involved. Blocked items stay out unless owner approves that item.

## 🎀 Final pass additions
- **Canon card + samples** (bundled `persona-voice`): lean identity,
  3-5 example exchanges including a limit line, open-thread ledger.
- **Triggered memory notes** (bundled `memory-recall` + LearnMuse):
  stable core, rolling summary, durable facts, topic-triggered
  detail; forgetting removes derived summaries.
- **Character visual database** (bundled `image-generation`/`cosplay`):
  portrait, turnaround, expression sheet, outfit flat-lays, frozen
  canonical text block, fixed reference order, turn/close-up tests.
- **Idle aliveness checklist** (`docs/space-avatar.md`): breathing
  silhouette, lagging hair/ribbon, blink/gaze on separate clocks,
  randomized variation, judged live at real size.
