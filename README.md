# Rage Coding｜暴怒编程

哥布林式对话。**你只管压力，剩下的交给 AI。**（慎用）

![哥布林大喊 SWARM IT！](docs/swarm-it.svg)

看 xQc 做游戏，听他喊了半天 **SWARM IT！**

换我来喊大概就是「怎么就你一个人在干活？其他人呢？？？」

给 Codex 和 Claude Code 写了个中文 Skill。

## 比如你在做个游戏

> **我**　我就点了一下，怎么给我买了两顶帽子？？？
>
> **我**　全部启动！找个人修，其他人给我使劲点！
>
> **我**　等会儿
>
> **我**　留一个人就点一下
>
> **我**　我刚才真就点了一下
>
> **AI**　你没多点。我进了五次商店，点一下买了五顶。修完再进五次，点一下买一顶，连点八下也只买一顶。

「人呢」是问进度。「别停」是接着干。「全部启动」才是摇人。

第一版出来，能玩了。看了两眼，还是没忍住。

> **我**　Codex 水平只有这么点吗？让我看看你的极限！子代理给我拉满，我要精致画面！

能摇来几个人，得看你用的工具。反正扣的都是你的额度。

## 安装

在项目目录里挑一条跑。

**Codex**

```bash
npx skills add whitelonng/rage-coding --skill rage-coding -a codex
```

**Claude Code**

```bash
npx skills add whitelonng/rage-coding --skill rage-coding -a claude-code
```

在 [Codex](https://developers.openai.com/codex/skills/) 里用 `$rage-coding`，在 [Claude Code](https://code.claude.com/docs/en/skills) 里用 `/rage-coding`。后面直接说你要干嘛。

```text
$rage-coding 我都松开油门了，这车怎么还在加速？别废话，直接修。
找个人开一圈再回来，别什么事都来问我。我是 Boss，我只要结果。
```

[还有哪些话能喊](skills/rage-coding/SKILL.md) · [MIT](LICENSE)
