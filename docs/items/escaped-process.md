---
title: 逃逸进程
description: "你不该找到这个"
slug: escaped-process
kind: collectible
internalKey: Escaped_Process
status: reviewed
---
<p class="wiki-search-index" v-pre>逃逸进程 Escaped Process Escaped_Process escaped-process Escaped Process 你不该找到这个 You weren&#x27;t supposed to find this 每个房间首次受到敌人伤害时，跟班会抵消伤害并将你随机传送 跟班留在原地吸引敌人，随后消失 拾取前会逃往其他道具池，最多3次 On the first hostile hit in each room, the familiar negates the damage and teleports you to a random spot The familiar stays behind to distract enemies, then vanishes Escapes to other item pools up to 3 times before pickup</p>

<PublicEntry slug="escaped-process" lang="zh" />

## 机制说明

## 效果

逃逸进程在被拾取前会多次逃往其他道具池，最终可以作为保护玩家的跟班被拾取。

## 特殊获取

- 遇到逃逸进程时，它会逃往其他道具池，并在原地留下一件来源池的随机 **0** 级道具。
- 若来源池中没有可用的 0 级道具，则从宝箱房道具池选取。若仍无可用道具，则留下 {{Collectible:258}}。
- 每次逃逸后，从宝箱房、商店和头目房道具池中随机选取一个保底池，排除本次逃离的来源池。
- 保底池的下一次有效抽取必定出现逃逸进程。其他道具池在本轮首次有效抽取时有 **30%** 概率出现逃逸进程，不受幸运影响。
- 最多逃逸 **3** 次，第四次遇到时可以正常拾取。

贪婪模式使用对应的道具池。

## 逃逸保护

- 每个房间可以触发一次保护，重复进入同一房间或持有多份逃逸进程均不会增加保护次数。
- 玩家被随机传送至房间内的安全位置，并获得约 **1** 秒的受伤冷却。
- 未获得飞行能力时，只会传送至能够步行抵达的区域。便便、火堆和 TNT 等可破坏障碍不阻隔可达区域。
- 跟班留在原位置吸引敌人，持续 **3.5** 秒或直至房间清理完成，随后消失。
- 进入仍有保护次数的房间时，跟班重新出现。
- 献血、献祭及诅咒房通行等代价型伤害不会触发保护。
