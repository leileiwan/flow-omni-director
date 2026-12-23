# 非血腥打斗导演与修复

## 能力边界

**HEURISTIC（制作经验判断）**：Omni 1.2 的接触物理和复杂打斗属于高生成不确定性的弱项，规划时按弱项处理，不得承诺结果流畅、稳定或一次生成成功。只设计非血腥、电影化的动作编排，不展示伤口或惨烈细节，也不提供现实致伤、格斗教学或武器使用教程。

## 写镜头前锁定

先锁定并贯穿全场：交战者身份、服装、武器及归属、场地、左右位置、朝向和打斗轴线。信息不足时先写明确假设，不在镜头之间擅自换人或换位。

每名交战者每镜只保留一个主要意图，例如施压、闪避、防守或撤退；攻防双方意图要能被动作直接看见。

## 单镜头攻防

每镜只安排一次主要交锋，避免叠加多名交战者、多段动作和多个运镜。按以下链条写清因果：

**起始位置 → 攻击意图 → 接触／格挡／闪避 → 受力与反应 → 下一镜所需的结束状态。**

结束状态至少包括人物左右、朝向、武器位置及尚未消退的反应。接触物理不可靠时，不反复强化命中细节；优先采用冲击点切镜、格挡或闪避、终点帧衔接，并用分层声音补足力度。可用声音提示：

> Layer a restrained blocked-impact cue, cloth movement, and short room ambience.

## 连续性检查

逐镜核对：

- 左右是否互换，是否无意穿越轴线。
- 武器归属是否一致；已脱手的武器是否仍留在原地。
- 人物朝向、攻防关系是否延续。
- 场地是否漂移，出入口和参照物是否跳变。
- 上一镜的退步、失衡、喘息或防守姿态是否带入下一镜。

## 症状修复表

以下按“症状 → 可能原因 → 一个主要改动”排查，不保证修复成功。每次只改一个主要变量，不要同时重写全部提示词。

| 症状 | 可能原因 | 一个主要改动 |
|---|---|---|
| 打到空气 | 接触点与双方空间关系不清 | 只缩短动作链并明确空间关系：`Shorten the action chain and make the distance, both fighters' positions, and the attack target explicit.` |
| 命中但无反应 | 没有定义交锋后的反应终点 | 只切到独立反应镜头：`Cut to an independent reaction shot showing the defender's non-graphic reaction.` |
| 武器重新出现 | 脱手状态没有延续到后续镜头 | 只在首尾重复武器状态：`Repeat the current weapon state at the beginning and end of the shot: the dropped weapon remains on the ground.` |
| 左右互换 | 轴线和屏幕位置约束不足 | 只用参考帧重申轴线与方向：`Use reference frames and restate the fighting axis and screen direction: fighter A stays on screen left and fighter B stays on screen right.` |
| 动作混乱 | 单镜堆叠过多攻击、闪避或运镜 | 只缩减为一次交锋：`Reduce the fighters, actions, and camera movement to one exchange.` |
| 策略拦截 | 动作描述可能被理解为血腥或现实伤害 | 只将动作整体降为非血腥编排：`Non-graphic choreography focused on footwork, blocking, evasion, and brief reactions.` |

遇到策略拦截时，改走非血腥步法、格挡、闪避和反应，不以相同提示词反复重试，也不通过增加伤情细节绕过限制。
