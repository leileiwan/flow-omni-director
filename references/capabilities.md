Reviewed 2026-12-23

# Flow Omni 能力参考

> **dated DOC baseline（2026-12-23 官方文档基线）**：以下功能、时长与积分信息仅反映该日期的官方文档；当前 UI 显示值优先于此基线。

## 官方文档事实

| 能力 | dated DOC baseline |
| --- | --- |
| Text-to-Video、Frames、Ingredients、Video-to-Video | 订阅用户每次生成 **3–15 秒**；免费用户 **3–10 秒**。 |
| Extend | 每次延展 **3–10 秒**；需要订阅，仅限 Web；最多使用 **3 张图片参考**。 |
| 原生生成分辨率 | 仅 **360p 或 720p**。 |
| 1080p | **1080p upscale** 需要订阅，不是原生生成。 |
| 4K | 官方表述仅为 **Omni 的 360p upscale，且仅 Ultra**。不得声称支持 `原生 4K`，也不得声称存在文档化的 **720p→4K** 路径。 |
| `@Voice` | 已在 **Ingredients** 中加入。 |
| Avatar | 必须检查设备与地区资格，不能默认可用。 |
| Scenebuilder | 支持排列、修剪、预览和下载；**不保证镜头连续性**。 |

## 积分基线与算术推导

以下为 **720p 原生生成 + 1080p upscale 的默认路径**；费率属于 dated DOC baseline，计算结果是基于费率的算术推导：

- 720p 生成：前 10 秒 **3 积分/秒**；第 11–15 秒 **6 积分/秒**。
- 1080p upscale：前 10 秒 **0 积分**；之后每增加 1 秒 **1 积分**。
- 时长为 `t` 秒时：生成积分 `G(t) = 3 × min(t, 10) + 6 × max(t - 10, 0)`；1080p upscale 积分 `U(t) = max(t - 10, 0)`；总计 `G(t) + U(t)`。

| 默认路径示例 | 720p 生成 | 1080p upscale | 总积分 |
| --- | --- | --- | --- |
| 10 秒 | `10 × 3 = 30` | `0` | **30** |
| 12 秒 | `10 × 3 + 2 × 6 = 42` | `2 × 1 = 2` | **42 + 2 = 44** |
| 15 秒 | `10 × 3 + 5 × 6 = 60` | `5 × 1 = 5` | **60 + 5 = 65** |

## 使用护栏（非额外官方承诺）

- 多候选与重试会按次数放大实际消耗；上述总额仅对应一次默认路径，不是总预算保证。
- 当前 UI 的时长、费率、资格或功能值与本 dated DOC baseline 冲突时，以当前 UI 为准。
- 无法核实的能力或价格必须标为 **未验证（unverified）**，不得猜测或补全。
- 不得自动把 Gemini API 的能力迁移或推断为 Flow Web 的能力。

## 官方来源

1. https://support.google.com/flow/answer/16352836
2. https://support.google.com/flow/answer/16526234
3. https://support.google.com/flow/answer/16353334
4. https://support.google.com/flow/answer/16935718
5. https://support.google.com/flow/answer/17102997
