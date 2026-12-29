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
