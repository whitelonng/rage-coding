# Rage Coding｜暴怒编程

哥布林式对话。**你只管压力，剩下的交给 AI。**（慎用）

![哥布林大喊 SWARM IT！](docs/swarm-it.svg)

看 xQc 做游戏，听他喊了半天 **SWARM IT！**

换我来喊大概就是「怎么就你一个人在干活？其他人呢？？？」

给 Codex 和 Claude Code 写了个中文 Skill。[先玩一把《别把老板甩下去！》](https://whitelonng.github.io/rage-coding/)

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

能摇来几个人，得看你用的工具。反正扣的都是你的额度。

## 别把老板甩下去！

第一次喊 **SWARM IT！**，Codex 做了个 2D 版。

<details>
<summary>当时就发了这么一段</summary>

> $rage-coding SWARM IT！给我做个点开就能玩的网页小游戏，叫《别把老板甩下去》！我开皮卡冲下山，老板坐在后斗那把带轮子的办公椅上，一拐弯他就往外滑，急刹他就撞车窗，嘴还不停，一直催我快点！画面给我整漂亮点，翻车得让我笑出声，输了还想再来一把。别什么事都来问我，你们自己先玩几把，不好玩就接着改！

</details>

后来想玩 3D 的，又催了一句。

> **我**　Codex 水平只有这么点吗？让我看看你的极限！子代理给我拉满，我要精致画面！

现在你要是一直踩着刹车，老板会自己抢油门。不信你试试。

[![点图试玩《别把老板甩下去！》3D 版](docs/boss.jpg)](https://whitelonng.github.io/rage-coding/)

← → 转向，空格刹车。手机上直接按屏幕按钮。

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
