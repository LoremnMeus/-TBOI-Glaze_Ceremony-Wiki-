---
title: 逃逸进程
description: "你不该找到这个"
slug: escaped-process
kind: collectible
internalKey: Escaped_Process
status: drafted
---
<p class="wiki-search-index" v-pre>逃逸进程 Escaped Process Escaped_Process escaped-process Escaped Process 你不该找到这个 You weren't supposed to find this 遇到 逃逸 保底池 30% Quality 0 0级道具 道具池 跟班 诱饵 传送 保护</p>

<PublicEntry slug="escaped-process" lang="zh" />

## 机制说明

## 效果

逃逸进程在被拾取前会多次逃往其他道具池，最终可以作为保护玩家的跟班被拾取。

## 特殊获取

- 遇到逃逸进程时，它会逃往其他道具池，并在原地留下一件来源池的随机 **0** 级道具。
- 若来源池中没有可用的 0 级道具，则从宝箱房道具池选取。若仍无可用道具，则留下 {{Collectible:258}}。
- 每次逃逸后，从宝箱房、商店和头目房道具池中随机选取一个保底池，排除本次逃离的来源池。
- 保底池的下一次有效抽取必定出现逃逸进程。其余道具池首次有效抽取时有 **30%** 概率出现逃逸进程，不受幸运影响。
- 本次逃离的来源池不会再次出现逃逸进程，直到下一次逃逸。
- 最多逃逸 **3** 次，第四次遇到时可以正常拾取。

贪婪模式使用对应的贪婪模式道具池。

## 逃逸保护

- 每个房间可以触发一次保护，离开并重新进入同一房间不会恢复次数。
- 触发时，玩家在房间内随机传送，并获得约 **1** 秒的受伤冷却。
- 跟班留在原位置，吸引原本以玩家为目标的敌人，持续 **3.5** 秒或直至房间清理完成。
- 诱饵结束后，跟班消失，进入仍有保护次数的房间时重新出现。
- 献血、献祭及诅咒房通行等代价型伤害不会触发保护。
