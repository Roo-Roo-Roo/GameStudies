# 20 Game Mechanics That Make Games Fun

[English](20-game-mechanics.en.md) · [简体中文](让游戏变得有趣的20种机制.md)

How do you make a shortcut worth finding, a loss worth retrying, or a power-up worth remembering? Each of these 20 mechanics comes with a diagram, three implementation steps, an AI prompt, a game example, and a common pitfall.

如何让玩家愿意寻找捷径、失败后再试一次，或记住一次短暂的强化？这里整理了 20 种游戏机制，每节都有示意图、三步实现方法、AI 提示词、游戏实例和常见误区。

<p align="center">
  <a href="assets/mechanics-01-10.png"><img src="assets/mechanics-01-10.png" width="49%" alt="Mechanics 01–10, from Risk and Reward to The Power Spike"></a>
  <a href="assets/mechanics-11-20.png"><img src="assets/mechanics-11-20.png" width="49%" alt="Mechanics 11–20, from The Comeback to Systems That Collide"></a>
</p>

## All 20 mechanics / 20 种机制一览

| # | Mechanic / 机制 | How it works / 玩法举例 |
|---:|---|---|
| 1 | [Risk and Reward](20-game-mechanics.en.md#risk-and-reward)<br>[风险与回报](让游戏变得有趣的20种机制.md#风险与回报risk-and-reward) | Put three coins above the spikes and one on the safe path.<br>尖刺路线上有三枚金币，安全路线上只有一枚。 |
| 2 | [Press Your Luck](20-game-mechanics.en.md#press-your-luck)<br>[见好就收，还是再搏一次](让游戏变得有趣的20种机制.md#见好就收还是再搏一次press-your-luck) | Bank your points now or risk them all on the next move.<br>现在收下分数，还是押上全部分数再搏一次？ |
| 3 | [The Combo Meter](20-game-mechanics.en.md#the-combo-meter)<br>[连击计量条](让游戏变得有趣的20种机制.md#连击计量条the-combo-meter) | Each hit resets the timer and raises the score multiplier.<br>每次命中都重置倒计时并提高得分倍率。 |
| 4 | [Perfect Timing](20-game-mechanics.en.md#perfect-timing)<br>[完美时机](让游戏变得有趣的20种机制.md#完美时机perfect-timing) | A well-timed strike deals triple damage in a 100 ms window.<br>在 100 毫秒的完美窗口内出招，打出三倍伤害。 |
| 5 | [Pick One of Three](20-game-mechanics.en.md#pick-one-of-three)<br>[三选一](让游戏变得有趣的20种机制.md#三选一pick-one-of-three) | Offer three upgrades at each level-up and let players keep one.<br>每次升级给出三个选项，玩家只能选一个来塑造本局玩法。 |
| 6 | [Synergy](20-game-mechanics.en.md#synergy)<br>[协同效应](让游戏变得有趣的20种机制.md#协同效应synergy) | Oil and fire deal 10 and 15 damage alone, but 80 together.<br>油和火单独造成 10 点和 15 点伤害，组合起来却能打出 80 点。 |
| 7 | [Hard Counters](20-game-mechanics.en.md#hard-counters)<br>[硬克制](让游戏变得有趣的20种机制.md#硬克制hard-counters) | Fast units catch ranged units, ranged units outrange tanks, and tanks withstand fast attackers.<br>快速单位追上远程，远程靠射程压制重装，重装又能扛住快速单位的攻击。 |
| 8 | [One Resource, Two Uses](20-game-mechanics.en.md#one-resource-two-uses)<br>[一种资源，两种用途](让游戏变得有趣的20种机制.md#一种资源两种用途one-resource-two-uses) | Healing and special attacks draw from the same energy bar.<br>治疗和特殊攻击共用一管能量，玩家得在保命和进攻之间取舍。 |
| 9 | [Telegraphed Danger](20-game-mechanics.en.md#telegraphed-danger)<br>[危险预警](让游戏变得有趣的20种机制.md#危险预警telegraphed-danger) | A windup cues the dodge, and recovery gives players time to strike back.<br>敌人前摇时提醒玩家闪避，收招时留下反击机会。 |
| 10 | [The Power Spike](20-game-mechanics.en.md#the-power-spike)<br>[短时爆发](让游戏变得有趣的20种机制.md#短时爆发the-power-spike) | For ten seconds, the enemies chasing you turn and run.<br>用十秒强化让追着你跑的敌人掉头逃命。 |
| 11 | [The Comeback](20-game-mechanics.en.md#the-comeback)<br>[翻盘机会](让游戏变得有趣的20种机制.md#翻盘机会the-comeback) | Give trailing racers stronger items as the gap grows.<br>落后越远，拿到的道具越强，追上后帮助随之减少。 |
| 12 | [The Closing Space](20-game-mechanics.en.md#the-closing-space)<br>[不断收缩的空间](让游戏变得有趣的20种机制.md#不断收缩的空间the-closing-space) | Shrink the safe zone in stages to bring everyone into a final showdown.<br>安全区分阶段缩小，把分散各处的玩家逐渐聚到一起决战。 |
| 13 | [So Close](20-game-mechanics.en.md#so-close)<br>[就差一点](让游戏变得有趣的20种机制.md#就差一点so-close) | Show players they made it 94% of the way before losing.<br>失败时标出已完成的 94%，让玩家看见离胜利还差多远。 |
| 14 | [Instant Retry](20-game-mechanics.en.md#instant-retry)<br>[即时重试](让游戏变得有趣的20种机制.md#即时重试instant-retry) | Put players back at the challenge in under a second with one button.<br>失败后一键重试，一秒内回到挑战起点。 |
| 15 | [The Surprise Reward](20-game-mechanics.en.md#the-surprise-reward)<br>[惊喜奖励](让游戏变得有趣的20种机制.md#惊喜奖励the-surprise-reward) | Give every chest a reward, with a small chance of a jackpot.<br>每个宝箱都有收获，偶尔开出一次大奖。 |
| 16 | [Race Your Ghost](20-game-mechanics.en.md#race-your-ghost)<br>[与自己的幽灵竞速](让游戏变得有趣的20种机制.md#与自己的幽灵竞速race-your-ghost) | Replay the player’s best run as a ghost and show the live time gap.<br>用半透明幽灵回放个人最佳成绩，实时显示领先或落后的秒数。 |
| 17 | [The Hidden Shortcut](20-game-mechanics.en.md#the-hidden-shortcut)<br>[隐藏捷径](让游戏变得有趣的20种机制.md#隐藏捷径the-hidden-shortcut) | Hint at a tricky shortcut that saves 10–15% of the level time.<br>用细微线索暗示一条考验操作的近路，走通后可节省 10%～15% 的通关时间。 |
| 18 | [Tension and Release](20-game-mechanics.en.md#tension-and-release)<br>[紧张与释放](让游戏变得有趣的20种机制.md#紧张与释放tension-and-release) | Give players 20–30 quiet seconds after a big fight before raising the stakes.<br>大战后留出 20～30 秒喘息时间，再迎来更难的战斗。 |
| 19 | [Tools That Open the World](20-game-mechanics.en.md#tools-that-open-the-world)<br>[打开世界的工具](让游戏变得有趣的20种机制.md#打开世界的工具tools-that-open-the-world) | Show an unreachable ledge early, then let players return with a grappling hook.<br>先让玩家看见够不到的高台，拿到抓钩后再回来探索。 |
| 20 | [Systems That Collide](20-game-mechanics.en.md#systems-that-collide)<br>[系统碰撞](让游戏变得有趣的20种机制.md#系统碰撞systems-that-collide) | Burning grass creates an updraft that players can ride with a glider.<br>点燃草地会产生上升气流，玩家可以借它撑起滑翔伞升空。 |

## Free use / 自由使用

For all material we have the right to license, we grant everyone permission to use, copy, modify, translate, redistribute, and sell it worldwide, free of charge, for any purpose. We impose no conditions. You do not need to credit us, link back, keep this notice, or disclose changes. This permission does not cover rights held by others that we cannot license.

对于我们有权授权的内容，任何人都可以在全球范围内免费使用、复制、修改、翻译、转载和销售，用途不限。我们不附加任何条件，无需署名、链接回本仓库、保留本声明或说明修改情况。本声明不涵盖我们无权授予的第三方权利。
