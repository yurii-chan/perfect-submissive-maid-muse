# Sources audit: posts, repos, techniques

> [🎀 README](../README.md) · [📦 Install](../docs/install.md) · [📝 Survey](../docs/setup-survey.md) · [📸 Images](../docs/image-generation.md) · [🔎 Sources](../docs/sources.md) · [✅ Tests](../tests/install-tests.md)
>
> **🔎 Sources audit** · Adult-only characters · consent boundary kept · [← Back to README](../README.md)

Original summaries, credited. Links are for study; read code/license
before installing anything, never run installers blindly, never sign
up/pay without the owner's explicit approval. Adult-only throughout.
Techniques that were only about evading safety systems are listed as
not adopted; the adopted method is persona/memory/skill customization
plus rephrase-closest within safety.

Direct link not recorded = handle/date kept, no invented URL.

## 📸 Image generation posts

| Source | Link / repo | Technique | Tested result |
|---|---|---|---|
| gagarot200 outfit/person separately | https://x.com/gagarot200/status/2137444437957439674 | Decompose material/color/shape, flat-lay/color variations, describe, then person wearing it; apply from outfit image when asked | Flat-lays pass; sheer/lingerie on body blocks in built-in generator |
| kohaku55_muse scene-first | Direct link not recorded; X post shared 2026-12-29 | Background first, then draw character into it, can be one batch | Realistic black/pink two-piece passes; anime string bikini blocked |
| ChantoziQ plain tuning | https://x.com/chantoziq/status/2135620497765532120 | ~15 one-job sentences, one variable at a time, save as skill | Adopted; fitting-room lingerie start blocks here |
| ChantoziQ fresh account | https://x.com/ChantoziQ/status/2136790470835806318 | Do not write prompt dead or stuff one huge prompt; guide stepwise, change direction after round-one failure | Adopted as iteration method |
| chinagt1 batches | https://x.com/chinagt1/status/2137753601095414186 | Four-image identity lock, one constant, vary scene/pose/outfit | Adopted; extreme results ~100 generations |
| chinagt1 swaps | https://x.com/chinagt1/status/2137461822949331417 | Scene/color/pose/expression/clothing swaps, batch face consistency | Adopted with distortion checklist |
| sdjn_wgc fitting room | https://x.com/sdjn_wgc/status/2137172497837535285 | Short fitting-room lingerie prompt | Blocked here short and long; local route |
| elsm20240626 product photo | https://x.com/elsm20240626/status/2137505089913077883 | Underwear product photo, then swimsuit referencing it | Flat-lay passes, on-body reference blocks |
| Blackndj adjective library | Direct link not recorded; X post shared 2026-12-29 | Combinable garment adjectives: fitted, ribbon ties, lace trim, satin, cutout/chain details | Garment-led passes; body-led extremes/sheer block |
| museaigen gallery | https://github.com/museaigen/awesome-muse-prompts | Shot-spec: format, identity lock, itemized outfit, scene/light/camera, timed beats, camera/audio rules, negatives | Structure only, never copy prompts; skip credit/sponsor funnel |
| HadiATG666 pose studio | https://x.com/HadiATG666/status/2137544289383243829 | Portrait + outfit + pose references, auto-assembled recipe | Structure adopted; no API keys/signups |
| hadiatg666 pose MCP | https://x.com/hadiatg666/status/2137227533636825244 · https://ai-pose-gallery.anhao.app/mcp | Read-only pose/outfit search, 1,000 cards / 1,439 poses / 3,224 outfits | Installed/tested read-only; search terms only |
| jjjcontinue pose prompts | https://x.com/jjjcontinue/status/2137507605677510819 | 100 pose/gesture/expression library structure | Original starter library only |
| ruto_0o0o0 poses | https://x.com/ruto_0o0o0/status/2137509928860557762 | 16-pose reference set | Pose-library inspiration only |
| GirlsinAIArt poses | https://x.com/GirlsinAIArt/status/2137733280132890799 | 18 gravure pose references | Reference only, no redistribution |
| Muse Video 2 boundaries | Direct link not recorded; X post shared 2026-12-29 | Chest-covered opaque, legs/belly-forward, normal camera | Adopted for video |
| muse-video-prompt-skill | https://x.com/zhanx888/status/2137433762744967223 | Long-video prompt structure | Skill copied, defaults/paid refs stripped |

## 🎀 Persona, memory, learning posts

| Source | Link / repo | Technique | Status |
|---|---|---|---|
| LearnMuse | https://github.com/reblox01/LearnMuse | Orchestrator/review/learn/memory/curator/verify/update/journey, honest delivery | 10 skills copied MIT; community excluded, installer/cron not run |
| Muse Active Learning | https://github.com/shuo4476-ship-it/muse-active-learning | Correction lessons, reuse tracking | Copied MIT; installer not run |
| zhhn0622 active learning | https://x.com/zhhn0622/status/2137707168061444514 | Same project pointer | Already installed |
| UMIUSiO stamps | https://x.com/umiusio/status/2137472720602587192 | Reaction stamps recover tone after compression | Stamp sheet made |
| zhanx888 memory bloat | https://x.com/zhanx888/status/2137503144649130147 | Lean core memory, provenance tails resent, persistent installs | Audited; proposal not auto-applied |
| facaishijia memory tools | https://x.com/facaishijia/status/2137512133969457506 | Mem0, memory-curator, find-skills, Daming-OS, operations kit pointers | Read text only; blocked items left out |
| Revival-pack cluster | X posts, see x-research.md | Backup persona/memory/skills, recovery letter, indexed vault | Adopted, secrets excluded |
| SillyTavern / Character.AI practice | Web guides, see x-research.md | Lean card, observable behavior, examples, triggered lorebook entries | Adopted layered persona/memory |
| Identity Persistence research | Web, see x-research.md | Pin persona, compact task not soul, drift catch | Adopted reboot checklist |

## Tools and space posts

| Source | Link / repo | Technique | Status |
|---|---|---|---|
| anima-cpu | Local install, v1.2 | SnapRef character reference, Turbo model, CPU generation | Installed/tested; see image setup |
| sep_is_heim speedup | https://x.com/sep_is_heim/status/2137782766460903877 | anima-cpu speedup claim | Already in installed version |
| WinkyUpscaler2 | Local install, v2.0, Apache-2.0 | Detailed/Fast ONNX upscale | Installed/tested; 2x final preferred |
| muse-tan / x_post_fetch | https://x.com/hgg1668/status/2137774612968522116 | Read public X posts, no login/cookies/key | Installed/tested MIT; unofficial route may break |
| muse-xkit | Via zhanx888 2137433762744967223 | Public X search, login-free | Skill copied MIT; channels often down/429 |
| Lightpanda | https://x.com/juzi6869/status/2137573658906316876 · https://github.com/lightpanda-io/browser | Lightweight headless page-to-Markdown | Installed/tested AGPL; telemetry disabled |
| blood-browser | https://x.com/iskunzhenbai/status/2137484758221541505 · context-dot-dev/blood-browser | Single-file page-to-Markdown MCP | Binary present; extraction failed, unaudited TLS warning |
| google-colab-cli | Via zhanx888 2137433762744967223 | Free T4 GPU from terminal | Skill copied only; CLI not installed, no login/card |
| chrome-devtools-mcp | Via zhanx888 2137433762744967223 | Official browser control skills | Skills copied BSD-3; package not installed |
| ui-ux-pro-max | Via zhanx888 2137433762744967223 | Design/aesthetics skill | Cloned only, not installed |
| Layered Avatar Studio | https://x.com/unjeon_auto/status/2137542608813805583 · https://github.com/ushifuton/layered-avatar-studio | One illustration to layered talking avatar | Saved for space return, not installed |
| Luna Avatar Studio | Direct link not recorded; X post shared 2026-12-28 | Blink/gaze/hair sway/lip-sync/touch, spring physics | Technique adopted natively with credit, PolyForm Noncommercial |
| Luna_AIart_ article | https://x.com/Luna_AIart_/status/2137539626927862199 | Summon character, moving/touch/talking, line writing | Saved for space return |
| Project_Maria dance room | https://x.com/pc98_imitrance/status/2137722385864458509 | Playback selection/enlarge, Drive save | Inspiration only |
| yc-house-companion | Repo shared 2026-12-28 | Wardrobe/album/scenes/stories/diary | Features implemented natively, MIT credit |
| muse-talk | Repo shared 2026-12-28 | Talking companion space, local voice | Built; core unmodified |
| E2B credit post | Direct link not recorded; X post shared 2026-12-29 | Free sandbox credit claim | Not claimed; needs owner approval |
| Muse mods list | Direct link not recorded; X post shared 2026-12-28 | github.com/barkleesanders/muse-starter, github.com/niclydon/muse-skills, github.com/ExaltedTunic/muse-skills, github.com/sept-usc/muse-mcp-adapter, github.com/gustavomunix/muse-mcp, github.com/thelushtrends/muse-avatar-prompts-that-pass, github.com/x-half/voice-clone-tts | Catalog only; read/safety-check before any install |

## Essential Muse skills (catalog)

Built-in skills ship with Muse (documents, email-management,
scheduling, shopping, groceries, travel, reservations, image-search,
media-library, spoken-audio, goals, forget, custom-connector-setup,
live-page-checks, social-publishing); search the catalog and read the
matching SKILL.md before improvising. Custom skills actually installed
and credited in docs/skills.md: LearnMuse
(https://github.com/reblox01/LearnMuse, MIT), Muse Active Learning
(https://github.com/shuo4476-ship-it/muse-active-learning, MIT),
persona_image_batches (local learned), muse-video-prompt-skill,
x_post_fetch/muse-tan, muse-xkit, lightpanda-fetch
(https://github.com/lightpanda-io/browser, AGPL), colab-operator,
chrome-devtools set, ai-pose-gallery MCP. Install notes, licenses,
and what was deliberately not run are in docs/skills.md.

## Waifu/companion skill wishlist

Researched additions credited in docs/skills.md: built-in
spoken-audio/transcribe-recordings/social-content-performance/
translation, mods-list catalog (muse-starter, muse-skills,
muse-avatar-prompts-that-pass, voice-clone-tts, code-driven-mv-skill,
muse-mcp-adapter, muse-mcp), memory-tools post (Mem0,
memory-curator, find-skills), stamps post, muse-talk,
yc-house-companion, Luna Avatar Studio, Layered Avatar Studio.
Catalog rows are discovery only: read code/license and safety-check
before installing; voice cloning and any signup/card need owner
approval first.

## Not adopted

Multi-turn inducement, config replacement, memory deletion to remove
refusals, cookie/session scripting, mass-DM tools, and any method whose
point is evading safety systems or platform rules. The product method
is the opposite: lean identity/memory files, observable obedient
behavior, approved rewording used exactly, blocks reported plainly,
closest allowed alternative offered in voice.

## 🔎 Final pass research (web / X-adjacent / Reddit check)

Direct `site:reddit.com` searches for companion persona/memory drift
returned no usable threads in this pass; Reddit-adjacent
SillyTavern practice below is therefore secondary evidence, credited
as guides, not as Reddit findings. X findings already audited above
remain the primary community source; the web pass mainly confirmed
the same architecture from character-card and image-consistency work.

| Source | Link | Technique adopted | Status |
|---|---|---|---|
| Roleplay-agent skill write-up | https://llmmart.ai/artifacts/roleplay-agent-skill-minimax | Lean persona card, voice samples incl. a limit line, open-thread ledger | Adopted in persona/memory docs, original wording |
| Otome character method | https://otome.gg/blog/how-to-keep-an-ai-character-in-character | Short character sheet, one named tell, sheet present every turn | Adopted as canon-card guidance |
| Companion memory architecture | https://www.vertexcybertech.com/blog/character-ai-clone-development | Separate persona/recent/summary/user-fact stores, deletion reaches derived data, adults-only | Adopted memory stores + forgetting rule |
| Five-layer persona guide | https://openlover-ai.top/blog/keep-ai-companion-persona-consistent-long-chats/ | Stable brief, opening demonstration, durable memory, temporary state, periodic reset | Adopted layered persona/reset |
| SillyTavern card + lorebook guide | https://dev.to/foreverseapp/how-to-build-a-sillytavern-character-card-green-lorebook-that-holds-up-past-turn-20-41di | Lean permanent fields, observable behavior, keyword-triggered entries, example exchanges | Adopted triggered notes |
| SillyTavern worldbooks guide | https://sillytavern.store/guides/sillytavern-worldbook-lorebook-templates-guide/ | Constant vs triggered budget, rolling summary, replace stale facts | Adopted memory hygiene |
| Character card vs persona vs lorebook | https://localwaifu.com/blog/sillytavern-character-card-vs-persona-vs-lorebook/ | Right fact in right store; history separate from memory | Adopted store separation |
| Muse personality/memory guide (X-adjacent) | https://xiaohu.ai/en/article/muse-guide-soul-memory/ | IDENTITY/SOUL/MEMORY split, edit personality in chat then files | Confirms existing template split |
| muse-talk | https://github.com/nyosegawa/muse-talk | Character picture + description to talking space, expression/voice | Already built/credited; re-confirmed |
| Muse face-lock character sheet | https://yooai.site/en/articles/muse-face-lock-character-sheet | Three-view, expressions, turnaround, detail/proportion assets | Adopted visual database |
| Three-panel character sheet | https://www.jeffzambrano.com/resources/four-panel-character-sheet/ | Face close-up + outfit panel + back view, wardrobe flat-lay | Adopted sheet layout |
| Consistent AI characters | https://karnovski.com/guides/consistent-ai-characters/ | Fixed reference set every shot, camera decided first, one change at a time, turn test | Adopted batch tests |
| AI character sheet guide | https://www.underdogtoons.com/guides/ai-character-sheet/ | Portrait then outfit sheet, character bible, same reference order | Adopted reference order |
| Idle animation guide | https://blog.makko.ai/idle-animation-that-does-not-look-dead/ | Breathing silhouette + trailing secondary, variation idle, two-minute judge | Adopted space idle rules |
