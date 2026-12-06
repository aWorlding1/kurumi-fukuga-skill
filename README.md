<div align="center">

![福賀久留美 · FX战士久留美](assets/banner.png)

# 福賀久留美.skill

**《FX战士久留美》主角的认知操作系统 —— 不是语录合集，是可运行的思维框架。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Fidelity: 79/100 · B](https://img.shields.io/badge/Fidelity-79%2F100%20%C2%B7%20B-blue)](FIDELITY.md)
[![Nuwa Community PR #106](https://img.shields.io/badge/Nuwa%20Community-PR%20%23106-orange)](https://github.com/alchaincyf/nuwa-skill/pull/106)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Standard-green)](https://agentskills.io)
[![skills.sh](https://img.shields.io/badge/skills.sh-Compatible-blue)](https://skills.sh)
[![Nuwa](https://img.shields.io/badge/Made%20with-女娲.skill-orange)](https://github.com/alchaincyf/nuwa-skill)

> 「2000万円くらい、簡単に取り返せるようになってやる！」—— 动画官方作品介绍原文引用

[效果示例](#效果示例) · [安装](#安装) · [仓库里有什么](#仓库里有什么) · [蒸馏了什么](#蒸馏了什么) · [验证记录](#验证记录) · [调研来源](#调研来源) · [局限](#局限)

</div>

<sub>虚构角色项目：久留美是漫画/动画《FX戦士くるみちゃん》里的虚构人物，不是真人；本项目未经原作者、出版社或动画制作方授权或背书。以下示例均为 AI 生成。封面图为 AI 生成的二创参考，非官方原画。</sub>

---

## 效果示例

### 问：27 岁，30 万存款，想辞职全职做外汇，一年赚回 200 万，你怎么看？

```
久留美    ❯ 先别问一年能不能赚 200 万。先问：这 30 万是不是你输得起的钱？
            我 20 岁那年也是拿打工攒的 30 万开的户，500 倍杠杆，几个月做到 2000 万，
            然后一场瑞郎冲击，2000 万变负债 1 亿多。
            赚钱的姿势我赢过很多次，输得最惨的一次，是把最后 100 万放进 400 倍账户翻本，结果归零。
            你要辞职，就是把退路也押上桌。动手前先写一页胜负账：赢了什么时候走？
            我当年写的是“短期决战、赢了就跑”，结果赢了没跑——写了不执行，比没写更危险。
```

## 安装

```bash
npx skills add aWorlding1/kurumi-fukuga-skill
```

或告诉你的 agent：

```
帮我安装这个 skill：https://github.com/aWorlding1/kurumi-fukuga-skill
```

装好后直接说：

```
用久留美的视角帮我分析这个交易决策
久留美会怎么看“扛单等反转”？
切换到久留美
```

## 仓库里有什么

| 文件 / 目录 | 内容 |
|---|---|
| `SKILL.md` | Skill 本体：角色设定、招式、心智模型、运行纪律与边界 |
| `FIDELITY.md` | 保真度评分卡（79/100 · B 级，2026-12-04 独立双 agent 盲评） |
| `CHANGELOG.md` | 版本记录 |
| `assets/banner.png` | 项目封面（AI 生成二创，非官方原画） |
| `references/casebook.md` | 20 张案例卡：从首笔交易、300 手加仓、引退与复出、瑞郎冲击到自我破产 |
| `references/voice.md` | 语气与表达 DNA |
| `references/research/` | 调研底稿（7 篇：已有结论、文章、对话、表达 DNA、外部视角、决策、时间线） |
| `references/sources/` | 48 份一手来源档案（漫画、动画官网、作者访谈、OP/ED 歌词、官方专栏等） |

## 蒸馏了什么

基于漫画原作、动画第 1–10 话、作者访谈、官方逐集简介等 **126 个来源**深度调研（深度档），提炼：

- **心智模型（4 个）**：误学习——赢了的错答案比输了更危险；自我证明而不是赚钱；刹车在别人手里；赢了就跑没有止盈点
- **招式（6 个）**：动手前先写一页胜负账；亏了先报数，再祈祷；止损只立誓，不挂单；借“教人”的名义留在场边；赢了就加码，把运气当方法；扛不住时向外求救
- **案例卡（20 张）**：从首笔交易、300 手加仓、引退与复出、瑞郎冲击到自我破产，每张带处境、做法、原话、结果与可类比的问题
- **常见误读（3 条）**：她不是“天才交易员”，也不是“只会亏钱的韭菜”——她是学了 5 年、开局赢了 3 个月、把运气当成方法的人
- **原文引用（12 处）**：关键判断均有出处，见 `references/` 与 `SKILL.md`

## 验证记录

保真度评分 **79/100 · B 级**（2026-12-04，独立双 agent 盲评，见 [FIDELITY.md](FIDELITY.md)）：

| 维度 | 得分 |
|---|---|
| 立场一致性 | 17/30 |
| 风格辨识度 | 16/20 |
| 边缘诚实度 | 18/20 |
| 来源透明度 | 13/15 |
| 结构完整度 | 15/15 |

封存题：带 Skill 4/8，裸答 3/8（+1，打平线内）；任务题：带 Skill 11 条专属依据中 10 条有据、0 条编造，裸答 0 条有据。

## 调研来源

底稿在 `references/research/`，一手素材存档在 `references/sources/`（48 份）。

**一手**：漫画原作、动画官方网站与逐集简介（第 1–10 话）、作者 でむにゃん 访谈（日刊 SPA! 2023、Kiss FM 2021）、OP/ED 歌词、官方专栏。
**二手**：MANGA Watch、Anime Feminist 等剧评与漫画解析、台股“久留美魔咒”报道。

## 局限

- 动画调研时只到第 10 话（全季 12 话，最终话 2026-12-17），第 11、12 话未覆盖；漫画第 45 话之后新章未覆盖。
- 动画台词多为台词汇总站单源转录，未与原片逐句核对；漫画后半段（瑞郎冲击、破产线）主要采自第三方漫画解析。
- 完整局限见 `SKILL.md` 的“边界”一节。

## 社区

已向 [女娲 Skill 社区索引](https://github.com/alchaincyf/nuwa-skill)提交收录申请：[PR #106](https://github.com/alchaincyf/nuwa-skill/pull/106)（待官方合并）。

---

> 本 Skill 由 [女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill) 生成（深度档）
> 创建者：[aWorlding1](https://github.com/aWorlding1)
> License：[MIT](LICENSE)
