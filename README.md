# Awesome AI Song Prompts

[![Song Maker Online MCP connector](https://glama.ai/mcp/connectors/io.github.mellowrsa03/song-maker-online/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.mellowrsa03/song-maker-online)

A curated, open-source collection of tested prompts, genre/mood tags, structure markers, and lyric-writing formulas for generating full-length AI songs with vocals or instrumentals.

Try any prompt directly in your browser with **[Song Maker Online](https://songmakeronline.com)** — free to start, with commercial copyright & 100% royalty-free licensing on paid plans and **$9.90 non-expiring credit packs** — or generate songs straight from **ChatGPT, Cursor, Codex, OpenClaw, and Claude Code** via our [1-click OAuth Remote MCP Server](https://songmakeronline.com/mcp).

---

## Remote MCP Server & Open Agent Skill

Generate full MP3 songs with vocals, structured lyrics, and custom sound effects directly inside your AI assistant — **no manual API key setup required** (OAuth 2.1 + PKCE + Dynamic Client Registration):

- **Remote MCP Endpoint (Streamable HTTP):** `https://songmakeronline.com/api/mcp`
- **MCP Server Card:** `https://songmakeronline.com/.well-known/mcp.json`
- **Full MCP Setup & Tool Spec:** [https://songmakeronline.com/mcp](https://songmakeronline.com/mcp)
- **ChatGPT Song Guide:** [https://songmakeronline.com/chatgpt/make-a-song](https://songmakeronline.com/chatgpt/make-a-song)

### Install the Agent Skill (Codex, Cursor, Claude Code, OpenClaw, Windsurf)

```bash
npx skills add mellowrsa03/awesome-ai-song-prompts
```

The installable skill lives at [`skills/song-maker-online/SKILL.md`](skills/song-maker-online/SKILL.md).

### Quick Client Snippets

**Cursor (`.cursor/mcp.json`):**
```json
{
  "mcpServers": {
    "songmakeronline": {
      "url": "https://songmakeronline.com/api/mcp"
    }
  }
}
```

**Claude Code:**
```bash
claude mcp add --transport http songmakeronline https://songmakeronline.com/api/mcp
```

**OpenAI Codex (`~/.codex/config.toml`):**
```toml
[mcp_servers.songmakeronline]
url = "https://songmakeronline.com/api/mcp"
```

**ChatGPT:** Add `https://songmakeronline.com/api/mcp` as an OAuth MCP connector, sign in once, and click **Authorize**.

| MCP Tool | Cost | Description |
| --- | --- | --- |
| `create_song` | 3 credits (2 full songs) | Async SongMaker V6/V7 generation from prompt or custom lyrics (`instrumental` & `vocal_gender` supported) |
| `create_sound_effect` | 2 credits | Async custom sound effects & Foley from text |
| `get_song_status` | 0 credits | Polls `task_id` and returns permanent MP3 URLs, artwork, lyrics, and shareable links |
| `generate_lyrics` | 0 credits | Writes structured `[Verse]` / `[Chorus]` / `[Bridge]` lyrics |
| `get_account_credits` | 0 credits | Checks remaining credits and estimated song runs |
| `get_song_prompt_guide` | 0 credits | Genre/occasion prompt formulas & syllable rules |
| `get_pricing_and_licensing` | 0 credits | Live pricing, `$9.90` Mini pack (120 credits, never expires), and commercial rights |
| `list_audio_tools` | 0 credits | Canonical URLs for AI music tools & 25+ local zero-upload browser audio utilities |

---

## Quick Prompt Formula

```text
[Genre / Sub-genre] + [Mood / Energy] + [Lead Instruments] + [Vocal Style] + [Tempo / BPM] + [Story / Occasion]
```

**Example:**
> `80s dream synthwave, nostalgic and bittersweet, warm analog pads, gated snare, ethereal female vocals, 108 bpm — driving through a rainy city at midnight missing someone`

---

## Curated Prompts by Occasion & Genre

### 1. Personalized Birthday & Gift Songs
Works great with [Birthday Song with Name](https://songmakeronline.com/birthday-song-with-name) and [Custom Song Gift](https://songmakeronline.com/custom-song):

| Occasion | Style Tags | Prompt Template |
| --- | --- | --- |
| 30th Birthday Party | `upbeat pop, handclaps, bright synths, female vocals, 122 bpm` | An upbeat pop birthday song for my sister [Name] turning 30, who loves karaoke and dancing in the kitchen |
| Dad's 60th Birthday | `country pop, acoustic guitar, banjo, warm male vocals, 104 bpm` | A heartfelt country pop birthday song for my dad [Name] turning 60, mentioning fishing trips and terrible dad jokes |
| Wedding First Dance | `romantic soul ballad, piano, strings, duet vocals, 72 bpm` | A slow romantic duet for [Name 1] and [Name 2], telling how they met at a rainy bus stop |
| Baby Lullaby | `lullaby, soft piano, music box, gentle female vocals, 60 bpm` | A calm bedtime lullaby for [Baby Name] with stars, quiet clouds, and a sleepy moon |
| Coworker Farewell | `indie pop, jangly guitar, synth pads, mixed vocals, 112 bpm` | A warm indie pop goodbye song for [Name] leaving the office after [X] years of coffee runs and Monday meetings |

### 2. Pop, Indie & Synthwave
- **Midnight Synthwave**: `dreamy 80s synthwave, neon pads, pulsing bassline, shimmering arpeggios, airy female vocals, 110 bpm — late-night drive across wet city streets`
- **Bedroom Indie Pop**: `bedroom indie pop, chorus-drenched electric guitar, soft rimshots, intimate male vocals, 98 bpm — Sunday morning coffee and open windows`
- **Festival Dance Pop**: `dance pop, edm, euphoric build-up, festival synths, empowering female vocals, 124 bpm — celebrating a fresh start after a hard year`

### 3. Acoustic Folk & Country Storytelling
- **Nostalgic Acoustic Folk**: `warm acoustic folk, fingerpicked nylon guitar, light upright bass, storytelling male vocals, 88 bpm — childhood summers floating paper boats down a slow river`
- **Summer Country Romance**: `modern country ballad, steel guitar, acoustic strumming, warm baritone vocals, 92 bpm — driving down a gravel road to the county fair at dusk`

### 4. Hip-Hop, Rap & Lo-Fi Beats
- **90s Boom Bap**: `90s boom bap hip hop, dusty vinyl drums, jazzy Rhodes chords, confident male rap flow, 92 bpm — late-night studio hustle turning dreams into reality`
- **Study Lo-Fi Instrumental**: `calm lo-fi hip hop, vinyl crackles, muted jazz piano, mellow bass, instrumental only, 76 bpm — rain on library windows during late-night finals`

---

## Structuring Custom Lyrics

When pasting your own lyrics into [Lyrics to Song](https://songmakeronline.com/lyrics-to-song), bracketed metatags guide arrangement and dynamics:

```text
[Intro]
(Soft acoustic guitar, light rain ambience)

[Verse 1]
Four lines with consistent syllable count (8–10 syllables per line)

[Pre-Chorus]
Two to four lines building tension toward the hook

[Chorus]
Memorable, repeatable hook with clear imagery

[Bridge]
Shift in melody or perspective before the final chorus

[Outro]
Fading vocal motif or instrumental tag
```

---

## Useful Free & AI Audio Tools

- **[Song Maker Online](https://songmakeronline.com)** — Full songs with vocals or instrumentals from a sentence or lyrics
- **[Remote MCP Server & Agent Skill](https://songmakeronline.com/mcp)** — 1-click OAuth 2.1 music generation from ChatGPT, Cursor, Codex, OpenClaw, and Claude Code
- **[How to Make a Song in ChatGPT](https://songmakeronline.com/chatgpt/make-a-song)** — OAuth MCP walkthrough and 4 studio-tested prompt recipes
- **[Best AI Song Generators (2026 Lab Benchmark)](https://songmakeronline.com/benchmarks/best-ai-song-generators)** — 5 platforms tested across a 5-point rubric with playable audio demos
- **[Song Maker vs Suno](https://songmakeronline.com/vs/suno)** · **[vs Udio](https://songmakeronline.com/vs/udio)** · **[vs AImakesong](https://songmakeronline.com/vs/aimakesong)** — Objective pricing, licensing, and workflow comparisons
- **[Use My Voice](https://songmakeronline.com/singing-voice)** — Record a short sample of your own voice and hear AI songs sung in it
- **[AI Song Cover](https://songmakeronline.com/ai-song-cover)** — Reimagine a song in a different vocal style or arrangement
- **[Stem Splitter](https://songmakeronline.com/stem-splitter)** — Separate vocals, drums, bass, and instruments into up to 12 tracks
- **[Free Browser Audio Cutter](https://songmakeronline.com/audio-cutter)** — Trim MP3, WAV, and M4A locally in your browser with zero upload

---

## Contributing

Pull requests adding tested genre prompts, non-English lyric structures, or niche occasion templates are welcome!

## License

MIT
