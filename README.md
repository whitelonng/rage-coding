# Rage Coding｜暴怒编程

哥布林式对话。**你只管压力，剩下的交给 AI。**（慎用）

![哥布林大喊 SWARM IT！](docs/swarm-it.svg)

给 Codex 写了个中文 Skill，灵感来自 xQc 直播做游戏时喊的那句 **SWARM IT！**

换我来喊大概就是「怎么就你一个人在干活？其他人呢？？？」

## 比如你在做一个赛车游戏

> **我**　`$rage-coding` 我按了下喇叭，车怎么飞了？？？
>
> **我**　全部启动！找个人修喇叭，再找个人把剩下的键都按一遍
>
> **我**　等会儿
>
> **我**　飞这个留着，挺好玩的。单独给个键
>
> **我**　哪个键你自己定，别什么事都来问我，我还在天上
>
> **Codex**　先按 F 下来。以后 H 鸣笛，F 起降。

## 安装

在项目目录里跑一下（私有仓库需要读取权限）。

```bash
npx skills add whitelonng/rage-coding --skill rage-coding -a codex
```

在 Codex 里打 `$rage-coding`，后面直接说你要干嘛。

```text
$rage-coding 那就在天上也修个停车场。入口朝哪儿你自己定，我是 Boss，我只要结果。
```

开了多 Agent 的话，喊「全部启动」真能叫来帮手。用的都是你的额度。

[看看它还听得懂哪些话](skills/rage-coding/SKILL.md) · [MIT](LICENSE)
