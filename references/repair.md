# 生成失败修复

每次修复只改**一个主要变量**，不要同时重写多个相互独立的原因。若有多个症状，先处理最可能的主因，重新生成并验收后再处理下一项。

解释使用中文；写入提示词的镜头、画面、声音及约束语句使用英文；用户提供的中文对白逐字保留，不翻译成英文。

| 症状 | 最可能原因 | 本次唯一主要修改 |
|---|---|---|
| 不需要切镜却出现切镜，单镜头被破坏 | 缺少明确的连续镜头约束 | 只改镜头连续性，原样保留其他内容，加入 `In a single continuous shot, no scene cuts.` |
| 想要多镜头叙事，输出却被锁成单镜头 | 沿用了单镜头锁定，且未明确换镜 | 只改镜头结构：删除 `In a single continuous shot, no scene cuts.`，并明确写出换镜，例如 `Use multiple shots with clear cuts between the wide shot, medium shot, and close-up.` |
| 场景漂移：人物位置、出入口或陈设前后变化 | 固定空间布局及全片保持约束不清 | 只改空间连续性：重述固定布局，并加入 `Preserve this exact fixed layout and all fixed objects throughout the entire clip.` |
| 出现额外人物、车辆或动物 | 当前演员阵容和排除范围不明确 | 只改主体阵容：列出当前出场者，并加入 `The only people present are the current cast listed above. No other people, vehicles, or animals.` |
| 动作被忽略：主体未执行关键动作 | 提示词过长，主动作被次要描述淹没 | 只改动作优先级：缩短提示词、删去非必要描述，把一个主动作放到开头，例如 `The woman immediately opens the red door.` |
| 面部漂移，前后不像同一人 | 重复或冲突的外貌描述削弱身份一致性 | 只改身份锚定：减少重复外貌描述，复用当前参考图或帧，并加入 `Match the face in the supplied reference images or frames throughout the clip.` |
| 对白不完整、漏词或没说清 | 台词过长、说话人过多或附加动作争抢注意力 | 只改对白负载：缩短可改写的台词，减少说话人和附加动作；用户已提供的中文对白仍原样保留。可写 `Keep each line short, reduce the number of speakers, and remove competing actions.` |
| 声音缺失，或对白、音效、环境声不符合要求 | 当前音频设置异常，或音频方向互相矛盾 | 只改音频配置：检查当前音频设置，并消除 `Dialogue`、`SFX`、`Ambience` 之间的冲突方向；不要臆造设置项。 |
| 不需要的文字、字幕、标志或时间码进入画面 | 缺少排字约束，或颜色代码、时间码被当作画面内容 | 只改画面文字约束：加入 `No text, captions, subtitles, logos, or timecodes in the video.`，并移除可能渗入画面的颜色代码和时间码。 |
| 第一秒构图或动作失败，影响后续 | 起始段不可用 | 只改起始素材：必须先在 Scenebuilder 中裁掉不良首秒并验收，不要立即重新生成；仅当裁切无法解决时才重新生成，且不改变其他提示词变量。 |
| 策略拦截或生成被拒 | 某个具体内容触发安全策略 | 只改风险内容：指出具体的人物、动作或画面风险，写成合规替代方案；不得原样机械重试或尝试绕过策略。 |
| 界面与文档或回答不一致 | 文档过期，或把未证实能力当成可用 | 只改能力表述：以当前 UI 为准，明确说明差异；不得虚构按钮、参数、设置或能力。 |

不要添加未经证实的 seed、设置、外部工具、API 或额度信息；不得提供来源标识去除方法或血腥暴力内容。

## 强制输出格式

每次修复必须依次给出以下四项：

1. `最可能原因`
2. `本次唯一主要修改`
3. `完整替换提示词`
4. `重新生成后的验收重点`

其中 `完整替换提示词` 必须是可直接整体替换原提示词的完整文本，保留与本次主因无关的有效内容；不得只给片段、补丁或修改建议。

仅修剪修复也必须给出完整替换提示词，但它仅作为修剪失败后才可能使用的重生成备选；本次先验收修剪结果，不立即重新生成。
