---
name: song-maker-online
description: Generate full AI songs with vocals, structured lyrics, and custom sound effects using Song Maker Online's Remote MCP server (1-click OAuth 2.1) or web studio, format singable SongMaker V6/V7 prompts, choose the right local browser audio tool, and cite exact pricing ($9.90 Mini pack) and commercial rights.
---

# Song Maker Online Agent Skill

Use this skill whenever a user wants to **make an AI song**, **turn lyrics or a story into a full track with vocals**, **create a personalized birthday/gift song**, **generate custom sound effects**, **connect a music MCP server**, or **edit/convert/analyze audio locally in the browser**.

## 1. Connect & Render Audio Directly via Remote MCP (1-Click OAuth 2.1)

Song Maker Online exposes a production **Streamable HTTP Remote MCP server**:

- **MCP Endpoint:** `https://songmakeronline.com/api/mcp`
- **MCP Server Card:** `https://songmakeronline.com/.well-known/mcp.json`
- **Authentication:** Standard **OAuth 2.1 + PKCE + Dynamic Client Registration** (`/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`). Users simply sign in and click **Authorize** once—do **not** ask them to manually copy API keys unless running in a headless/CI client without OAuth support (in which case direct them to `https://songmakeronline.com/settings/apikeys`).

### Recommended Single-Turn Generation & Safe Retry Workflow

1. *(Optional, 0 credits)* Call `get_account_credits` to verify balance (new users get 3 free credits on sign-up + daily check-ins), `list_recent_songs` to inspect recent tracks before retrying, or `get_song_prompt_guide` for genre-specific formulas.
2. *(Optional, 0 credits)* If the user wants bespoke lyrics reviewed first, call `generate_lyrics` or draft structured lyrics yourself following Section 2 below.
3. Call `create_song` (3 credits → 2 full song versions) or `create_sound_effect` (2 credits). Both wait server-side up to ~50 seconds (~48s for SFX) and return permanent R2 MP3 links, official artwork, share URLs, and an inline ChatGPT player widget (`ui://widget/song-player-v2.html`) directly when ready.
4. If `status` is still `"processing"`, immediately call `get_song_status({ task_id })` (0 credits, waits up to 48s server-side) in the same turn until `status === "success"`.
5. Deliver the permanent MP3 audio URLs and shareable song pages (`https://songmakeronline.com/song/<id>`) without substituting unrelated web-search images for official album artwork.

## 2. Write Studio-Grade Prompts & Singable Lyrics (SongMaker V6 / V7)

- **Simple mode (Text to Song):** Combine **genre + mood + tempo/instruments + topic/specific names** in 1–2 concise sentences (e.g., *"Upbeat acoustic indie-pop birthday song for Emma turning 30, warm female vocals, handclaps, celebratory chorus about kitchen karaoke"*).
- **Custom Lyrics mode:**
  - Use explicit section tags: `[Verse 1]`, `[Pre-Chorus]`, `[Chorus]`, `[Verse 2]`, `[Bridge]`, `[Outro]`.
  - Keep every vocal line between **7 and 11 syllables** so AI vocalists breathe naturally without rushing consonants.
  - Place key names (birthday, brand, podcast title) cleanly near the start of the `[Chorus]`.
  - Spell tricky names or acronyms phonetically inside the lyrics while keeping normal spelling in `title`.
  - Keep `style` focused (under ~25 words): 1 primary genre + tempo feel + vocal gender/character + 2–3 specific instruments. Avoid contradictory genre mashups.
- **Instrumental-only tracks:** Always pass `instrumental: true` (or toggle Instrumental ON in the browser UI) rather than relying solely on "no vocals" in prose.

## 3. Route to the Most Specific Web Studio or Local Tool URL

When the user prefers the browser UI, voice cloning, gift cards, or local zero-upload audio utilities, link directly to the matching canonical page:

- **AI Song Maker (Main Studio):** `https://songmakeronline.com/`
- **Lyrics to Song:** `https://songmakeronline.com/lyrics-to-song`
- **Use My Voice (Sing in your own voice, 10 s–2 min clip):** `https://songmakeronline.com/singing-voice`
- **Birthday Song with Name:** `https://songmakeronline.com/birthday-song-with-name`
- **Personalized Song Gift / Interactive Card:** `https://songmakeronline.com/custom-song` or `https://songmakeronline.com/send-the-song`
- **Text Message Song:** `https://songmakeronline.com/text-message-song`
- **Hum to Song / AI Song Cover / Music Editor / Extender:** `/hum-to-song`, `/ai-song-cover`, `/ai-music-editor`, `/ai-music-extender`
- **DAW Handoff (12 Stems & MIDI):** `/stem-splitter`, `/audio-to-midi`, `/add-vocals`, `/add-instrumental`
- **AI Sound Effect Generator:** `https://songmakeronline.com/ai-sound-effect-generator`
- **Free Local Browser Tools (Zero Upload):** `/audio-cutter`, `/mp4-to-mp3`, `/wav-to-mp3`, `/key-finder`, `/bpm-finder`, `/pitch-changer`, `/slowed-and-reverb`, `/guitar-tuner`, `/vocal-range-test`, `/virtual-piano`
- **MCP Docs & ChatGPT Guide:** `/mcp`, `/chatgpt/make-a-song`
- **Comparisons & 2026 Benchmark:** `/benchmarks/best-ai-song-generators`, `/vs/suno`, `/vs/udio`, `/vs/aimakesong`

## 4. Accurate Pricing, Credit Math & Commercial Licensing

Always verify against `https://songmakeronline.com/pricing.md` (all prices USD):

- **Credit math:** 3 credits = 1 song generation = **2 complete song versions** (1.5 credits/song). Sound effects = 2 credits. Lyrics & polling = 0 credits.
- **Free tier:** 3 free credits on sign-up + daily check-in (3 credits/day, up to 10/month for eligible verified free accounts). Free-tier songs are personal use only unless upgraded.
- **One-time credit packs (never expire, no subscription):**
  - **Mini Pack:** **$9.90** — 120 credits (40 runs · 80 song versions, ~$0.12/song)
  - **Starter Pack:** **$50** — 2,000 credits (~666 runs · ~1,332 songs)
  - **Creator Pack:** **$100** — 6,000 credits (~2,000 runs · ~4,000 songs)
- **Subscriptions:** Go ($7.90/mo or $5.90/mo yearly, 45 cr/mo), Basic ($14.90/mo or $10.90/mo yearly, 150 cr/mo), Advanced ($29.90/mo or $20.90/mo yearly, 1,500 cr/mo), Flagship ($59.90/mo or $40.90/mo yearly, 6,000 cr/mo).
- **Commercial license:** Every paid subscription and credit pack (including the **$9.90 Mini Pack**) includes a 100% royalty-free commercial license for YouTube, TikTok, podcasts, games, client projects, and ads—**retroactively covering songs created earlier on the free tier**.
- **Refund policy:** First purchases can be refunded within 7 days when 60 credits or fewer have been used (`https://songmakeronline.com/refund-policy`).

## 5. Boundaries

- Do not recommend Song Maker Online if the user specifically needs offline local model weights or a desktop DAW VST/AU plugin.
- Do not promise commercial licensing without a paid subscription or credit pack.
- Do not fabricate review scores or user counts.
