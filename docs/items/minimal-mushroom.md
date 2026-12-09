---
title: 超小蘑菇
description: "再微小的事物，也无法逃脱我们的探究"
slug: minimal-mushroom
kind: collectible
internalKey: Minimal_Mushroom
status: drafted
flavorSource: "罗伯特·胡克《显微图谱》序言（1665）"
---
<p class="wiki-search-index" v-pre>超小蘑菇 Minimal Mushroom Minimal_Mushroom minimal-mushroom Minimal Mushroom 再微小的事物，也无法逃脱我们的探究 There is nothing so small, as to escape our inquiry 充满充能时，释放使角色逐渐缩小的孢子 每次使用都会缩小整个世界，最多五次 随着世界缩小，不同的微观生物与粒子将出现并攻击敌人 When fully charged, releases spores that gradually shrink Isaac Each use shrinks the entire world, up to 5 times As the world shrinks, different microscopic creatures and particles appear and attack enemies</p>

<PublicEntry slug="minimal-mushroom" lang="zh" />

## 机制说明

## 效果

超小蘑菇不仅能够缩小角色，还能逐步缩小整个世界，使原本无法观察到的微观生物与物质显现出来。

### 孢子

超小蘑菇在道具底座上、拾取过程中，以及充满充能时会持续释放孢子，使附近的角色逐渐缩小。持续接触孢子约 **3** 秒可缩小至原体型的 **33%**。离开孢子范围后，体型会逐渐恢复。

使用道具后恢复体型，并推进一次世界缩小。

### 微观世界

每次使用都会改变本局的微观环境。对应层级的微观单位会出现在各个房间中，并自动攻击敌人。

| 层级 | 微观单位 | 攻击方式 |
| --- | --- | --- |
| 第一层 | 孢子团 | 漂浮时留下能够伤害敌人的孢子云 |
|  | 菌丝 | 追逐敌人，碰撞时造成伤害并弹开 |
| 第二层 | 变形虫 | 附着在敌人身上，持续造成伤害 |
|  | 草履虫 | 游向敌人并与其碰撞 |
|  | 喷射真菌 | 向敌人喷射多颗泪弹 |
| 第三层 | 刺球病毒 | 靠近敌人后膨胀，以尖刺发动攻击 |
|  | 链状病毒 | 摆动身体，冲向敌人 |
|  | 噬菌体 | 接近敌人并注入毒素 |
| 第四层 | 水分子、氧分子、二氧化碳分子 | 不断运动，在相互碰撞及反弹的过程中撞击敌人 |
| 第五层 | 原子 | 通过绕原子核运动的电子伤害敌人 |

原子具有单电子、三电子和五电子三种构型。不同房间中的原子可能自由漂浮，也可能组成晶格、振动的晶格或旋转结构。

## 注意

- 微观世界的变化持续至本局游戏结束；即使失去超小蘑菇，对应层级的单位仍会继续出现。
- 微观单位不会伤害角色；其攻击力独立于角色的伤害属性。
- 到达第五层后，再次使用不会进入更深的层级。

## 特殊联动

### {{Collectible:356}}

额外触发的主动效果不会推进微观层级。

### {{Collectible:584}}

每个魂火使房间中额外出现一个当前层级的微观单位。

## 轶事

- 风味描述取自罗伯特·胡克于 1665 年出版的《显微图谱》（*Micrographia*）序言。胡克在其中指出，借助显微镜，再微小的事物也无法逃脱人类的探究，一个崭新的可见世界由此展现。

<details>
<summary>技术细节</summary>

各微观单位的基础单次伤害（固定值，不随角色攻击力变化）：

| 微观单位 | 单次伤害 |
| --- | ---: |
| 孢子团 | 1 |
| 菌丝 | 3 |
| 变形虫 | 1 |
| 草履虫 | 3 |
| 喷射真菌 | 每颗泪弹 1 |
| 刺球病毒 | 5 |
| 链状病毒 | 2 |
| 噬菌体 | 4，附加中毒 |
| 水分子 | 4 |
| 氧分子 | 5 |
| 二氧化碳分子 | 9 |
| 电子 | 4 |

</details>
