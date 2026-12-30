[English](intro.en.md) | **引言** | [v0](v0.zh.md) | [v1](v1.zh.md) | [v2](v2.zh.md) | [v3](v3.zh.md) | [v3.1](v3.1.zh.md) | [小结](summary.zh.md)

# 引言： 让AI 张口唱歌

趁元旦休假，尝试了一下用AI做音乐唱歌，先挂demo：[在线试听](https://wupujun.github.io/songremix-demo/)

- **《将进酒》**：歌是 AI 写的。我给了一段 46 秒的手机录音，工具用这个声音替换AI的嗓音唱完整首。
- **《但愿人长久》**：把王菲版本的歌让AI翻唱，再把苏轼的词换成辛弃疾的《水调歌头》。

目的是试一下AI生歌曲，顺便探索不同的AI开发流程。

## 第一版：9 天断续的聊天式开发

从12 月 19 日开始，我用跟 Agent 聊天（freechat）方式做了第一版，约 180 次提交，2 万行代码。

| 时间 | 做什么 | 结果 |
| --- | --- | --- |
| 19–20 日 | 在自己的电脑上让 AI 写歌、唱歌，再换成我的声音 | 很快能用 |
| 21 日 | 拿《红豆》做“歌曲克隆”，然后提出：“只改歌词，字数、句断跟原来的一样” | 四种参数各唱 30 秒，都没有唱出新词 |
| 22 日 | 拉伸唱好的声音、调跟随强度、按句对齐、换模型，十来条路 | 整首没有通过 |
| 22–26 日 | 先从原唱里扒出谱子，再找一个收谱子的模型来唱 | 《红豆》整首通过；批量做的 45 个预览没有达标 |
| 27 日 | 换嗓音、换词、听评页面 | 换嗓音整首通过；换歌词“基本可用”。 |

9 天里记下 18 个问题。反复出现的有三个：

- 没有先查模型收什么、不收什么，就开始调参数。
- 以前唱得好的歌，后来变差了，没有及时发现。
- 自己造的评分，拿我标过的 78 句去考，准确度 0.50 到 0.54，和扔硬币一样，之前却一直用它把关。

根据这些问题，我设计了一个系列实验来验证不同的AI开发流程。

## 实验怎么做

从头再来，同一个需求做两遍：

- **FreeChat**：直接和 AI 对话，怎么实现由 AI Agent 决定。[代码](https://github.com/wupujun/songremix-by-freechat)
- **SDD**：规格、任务、代码逐关审核，工具用 [Signal Harness](https://github.com/salesforce-misc/signal-harness)。[代码](https://github.com/wupujun/songremix-by-sdd)

两边用同一个模型、同一台机器，从同一个起点出发，互相看不到。考题先写好，不给它们看。用第一版的九天的开发积累的经验作为第三方裁判，来评估流程的执行结果。

方法上，我提需求、听声音，后期也审规格。出题、答疑、审代码和记录，由另一个 AI 代做。

用的工具：

AI Agent + Model:

- **第一版**：先用 [Codex](https://github.com/openai/codex)（GPT-6.3 Astra），中间用过 [DeepSeek](https://www.deepseek.com)，后面是 [Claude](https://claude.com)（Opus 5.6）。
- **实验**：两边都是 Claude（Opus 5.6）。SDD 这边多一个 [Signal Harness](https://github.com/salesforce-misc/signal-harness) 0.9.0，它管流程，自己不写代码。

第三方的开源软件：

| 软件 | 做什么 | 谁用了 |
| --- | --- | --- |
| [ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5) | 写歌、唱歌。《将进酒》就是它写的 | 第一版、FreeChat、SDD |
| [SoulX-Singer](https://github.com/Soul-AILab/SoulX-Singer) | 按谱子和歌词唱，也能换嗓音 | 第一版、FreeChat、SDD |
| [Seed-VC](https://github.com/Plachtaa/seed-vc) | 换嗓音 | 第一版、FreeChat、SDD |
| [YingMusic-SVC](https://github.com/GiantAILab/YingMusic-SVC) | 换嗓音 | FreeChat |
| [YingMusic-Singer-Plus](https://github.com/ASLP-lab/YingMusic-Singer-Plus) | 照着原唱唱新词 | SDD |
| [Demucs](https://github.com/adefossez/demucs) | 把人声和伴奏拆开 | 第一版、FreeChat |
| [MelBand Roformer](https://github.com/KimberleyJensen/Mel-Band-Roformer-Vocal-Model) | 把人声和伴奏拆开 | SDD |
| [Whisper](https://github.com/openai/whisper) | 听写歌词，检查唱得清不清楚 | FreeChat、SDD |
| [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR) | 听写歌词 | 第一版 |

## 按需求分篇

| 篇 | 需求 | 主要看什么 |
| --- | --- | --- |
| [v0](v0.zh.md) | 有哪些工具可以用 | 需求有三种理解，AI 选了一种 |
| [v1](v1.zh.md) | 用一段录音的声音重唱一首歌 | 教训写进流程，有没有用 |
| [v2](v2.zh.md) | 要像本人，低音也要像，不能漏字 | 修好一个毛病，带出另一个 |
| [v3](v3.zh.md) | 用原来的声音唱新词 | 机器评分和耳朵相反 |
| [v3.1](v3.1.zh.md) | 修 v3 没通过的地方 | 断句为什么一直错 |
| [小结](summary.zh.md) | 四版放在一起看 | SDD 为什么比 FreeChat 好，第一版为什么又比 SDD 好 |

## 限制

每一版两边各只跑一次，写的是这次看到了什么，不是规律。实验中间出过几次差错，包括考题泄露、运行被误停、该给的材料没有给，都写在对应的那一篇里。
