[中文](intro.zh.md) | **Introduction** | [v0](v0.en.md) | [v1](v1.en.md) | [v2](v2.en.md) | [v3](v3.en.md) | [v3.1](v3.1.en.md) | [Summary](summary.en.md)

# Introduction: Getting AI to Sing

Over the New Year holiday I tried using AI to make music and sing. Demo first: [listen online](https://wupujun.github.io/songremix-demo/)

- **Bring in the Wine (将进酒)**: AI wrote the song. I gave the tool a 46-second phone recording, and it replaced the AI singer's voice with that one for the whole song.
- **Wishing We Last Forever (但愿人长久)**: AI covers Faye Wong's version, then Su Shi's lyrics are swapped for Xin Qiji's poem to the same tune pattern, Shui Diao Ge Tou (水调歌头).

The goal was to try AI song generation, and to explore different AI development processes along the way.

## First version: 9 days of on-and-off chat

Starting December 19, I built the first version by chatting with an agent (freechat): about 180 commits and 20,000 lines of code.

| Date | What I did | Result |
| --- | --- | --- |
| Dec 19–20 | Had AI write and sing songs on my own computer, then switched the voice to mine | Usable quickly |
| Dec 21 | Tried "song cloning" on Red Bean (红豆), then asked: "change only the lyrics; keep the character count and phrase breaks the same as the original" | Four settings, 30 seconds each; none sang the new lyrics |
| Dec 22 | Stretched finished vocals, tuned how closely to follow the original, aligned line by line, switched models: a dozen or so approaches | No full song passed |
| Dec 22–26 | Extracted the score from the original vocal first, then found a model that accepts a score | Red Bean passed in full; a batch of 45 previews did not meet the bar |
| Dec 27 | Voice swap, lyric swap, a listening and rating page | Voice swap passed on a full song; lyric swap was "basically usable" |

I logged 18 problems in those 9 days. Three kept coming back:

- Tuning parameters before checking what the model does and does not accept as input.
- Songs that used to sound good got worse, and nobody noticed in time.
- A home-made score. Tested against 78 lines I had labelled, its accuracy was 0.50 to 0.54, the same as a coin flip, yet it had been used as the gate all along.

Based on these problems, I designed a series of experiments to test different AI development processes.

## How the experiment works

Start over, and build the same requirement twice:

- **FreeChat**: talk to the AI directly; the AI agent decides how to implement it. [Code](https://github.com/wupujun/songremix-by-freechat)
- **SDD** (spec-driven development): specs, tasks and code are reviewed gate by gate, using [Signal Harness](https://github.com/salesforce-misc/signal-harness). [Code](https://github.com/wupujun/songremix-by-sdd)

Both sides use the same model and the same machine, start from the same point, and cannot see each other. The exam questions were written in advance and kept from both. What I learned in the nine days of the first version serves as the third-party judge of each process's results.

I state the requirements and listen to the results, and in later rounds I also review specs. Writing the exams, answering questions, reviewing code and keeping records are done for me by another AI.

Tools used:

AI agent + model:

- **First version**: [Codex](https://github.com/openai/codex) (GPT-6.3 Astra) first, [DeepSeek](https://www.deepseek.com) for a while in the middle, then [Claude](https://claude.com) (Opus 5.6).
- **Experiment**: Claude (Opus 5.6) on both sides. The SDD side adds [Signal Harness](https://github.com/salesforce-misc/signal-harness) 0.9.0, which manages the process and writes no code itself.

Third-party open-source software:

| Software | What it does | Used by |
| --- | --- | --- |
| [ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5) | Writes and sings songs. It wrote Bring in the Wine | First version, FreeChat, SDD |
| [SoulX-Singer](https://github.com/Soul-AILab/SoulX-Singer) | Sings from a score and lyrics; can also swap voices | First version, FreeChat, SDD |
| [Seed-VC](https://github.com/Plachtaa/seed-vc) | Voice swap | First version, FreeChat, SDD |
| [YingMusic-SVC](https://github.com/GiantAILab/YingMusic-SVC) | Voice swap | FreeChat |
| [YingMusic-Singer-Plus](https://github.com/ASLP-lab/YingMusic-Singer-Plus) | Sings new lyrics following the original vocal | SDD |
| [Demucs](https://github.com/adefossez/demucs) | Separates vocals from accompaniment | First version, FreeChat |
| [MelBand Roformer](https://github.com/KimberleyJensen/Mel-Band-Roformer-Vocal-Model) | Separates vocals from accompaniment | SDD |
| [Whisper](https://github.com/openai/whisper) | Transcribes lyrics to check how clearly they are sung | FreeChat, SDD |
| [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR) | Transcribes lyrics | First version |

## One article per requirement

| Article | Requirement | What to look for |
| --- | --- | --- |
| [v0](v0.en.md) | Which tools are available | The request could be read three ways; the AI picked one |
| [v1](v1.en.md) | Re-sing a song in the voice from a recording | Does writing lessons into the process help |
| [v2](v2.en.md) | Sound like the real person, low notes included, with no dropped words | Fixing one problem brought in another |
| [v3](v3.en.md) | Sing new lyrics in the original voice | Machine scores and ears disagreed |
| [v3.1](v3.1.en.md) | Fix what failed in v3 | Why the phrase breaks kept coming out wrong |
| [Summary](summary.en.md) | All four versions together | Why SDD beat FreeChat, and why the first version still beat SDD |

## Limits

Each side ran each version only once. This is what I saw this time, not a general rule. Several things went wrong during the experiment, including a leaked exam question, a run stopped by mistake, and material that should have been provided but was not. Each is described in the article it belongs to.
