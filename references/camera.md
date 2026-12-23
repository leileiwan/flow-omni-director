# 运镜模块

## 单镜头写法

- 每个镜头只写**一个主要运镜**，不要同时叠加推拉、环绕、升降等竞争指令。
- 必须写清**起始构图、结束构图、速度和幅度**；构图至少包含景别与主体位置，幅度用小、中、大或明确距离描述。
- 有上传首帧时，先声明首帧，再写运镜指令：`Use the uploaded image as the first frame.`
- 需要锁定空间、建筑或人物一致性时，按场景加入原句：
  - `Keep vertical lines straight.`
  - `The location stays exactly the same for the whole clip.`
  - `Keep the face and wardrobe unchanged.`

英文示例：

```text
In a single continuous shot, no scene cuts. Use the uploaded image as the first frame. Start with a medium shot with the person centered in frame and slowly push in a small distance, ending on a medium close-up with the person still centered. Keep vertical lines straight. The location stays exactly the same for the whole clip. Keep the face and wardrobe unchanged.
```

## 运镜选择与证据边界

以下偏好仅为 **TEST（MeltFlex，单一测试者；整理日期 2026-12-23，原始测试日期未核实）**，不是官方保证，也不得表述为必然效果。

- 优先：轻柔推进、小弧度弧线/环绕、上摇或下摇、轻微漂移、近锁定的小幅推进。
- 谨慎：横向滑移、大幅后拉、复杂吊臂运动；需要时降低幅度并检查结果。
- 建筑升降/吊臂镜头可能重绘门、窗或楼梯；必须验收其位置、数量、连接关系和结构是否保持一致。
- 面部稳定性重要时，使用人物参考图或上传首帧，并保留面部与服装不变约束。

## 冲突修复顺序

严格按以下顺序修复，不跳步：

1. 删除竞争运镜，只保留一个主要运镜。
2. 降低运镜幅度。
3. 将运镜指令前移，并明确写出起点和终点。
4. 若仍有冲突，再减少主体动作。
