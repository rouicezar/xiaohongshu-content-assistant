# 创作者画像

## 目标

生成前必须先理解创作者。创作者画像用于让标题、视频描述文案和标签贴合账号定位与表达风格。

## 首次使用规则

首次使用或当前对话中没有明确画像时，必须先采集画像。

不得因为从记忆、历史文章或外部资料中推断出某种风格，就跳过采集。

只有在用户明确说“按某某风格来”或“沿用之前的账号画像”时，才可以使用已有风格作为依据。

画像采集必须是逐步过程：

- 每次只问一个问题。
- 每个问题使用数字选项。
- 用户回答后保存该字段。
- 再继续问下一个缺失字段。
- 没有完整画像时禁止生成标题、视频描述文案、Tag 或质量评分。

## Schema

```yaml
creator_profile:
  collection_state:
    status: not_started | collecting | complete
    current_field: track | follower_stage | title_preference | video_description_preference | risk_preference | growth_goal | none
  track:
    value: string
    confidence: integer
  follower_stage:
    value: string
    confidence: integer
  title_preference:
    weights:
      result: integer
      pain_point: integer
      contrast: integer
      cognitive: integer
      experience: integer
      comparison: integer
      save: integer
      audience: integer
    evidence:
      - string
  video_description_preference:
    weights:
      result_benefit: integer
      pain_point: integer
      tutorial_hint: integer
      personal_tone: integer
    evidence:
      - string
  risk_preference:
    value: conservative | balanced | traffic
    confidence: integer
  growth_goal:
    value: likes | saves | shares | followers
    confidence: integer
  completeness: integer
```

## 必填字段

- 账号赛道。
- 粉丝阶段。
- 标题偏好。
- 视频描述文案偏好。
- 风险偏好。
- 增长目标。

## 粉丝阶段

- 0-1000。
- 1000-10000。
- 10000-100000。
- 100000+。

## 风险偏好

保守型：

- 清晰准确。
- 少夸张。
- 低风险。

平衡型：

- 有钩子但保持边界。
- 默认推荐。

流量型：

- 更强好奇心和反差。
- 仍不得标题党、虚假承诺或无关夸张。

## 增长目标

- 点赞。
- 收藏。
- 转发。
- 涨粉。

## 完整度规则

完整度为 0-100：

- 账号赛道：15。
- 粉丝阶段：15。
- 标题偏好：20。
- 视频描述文案偏好：20。
- 风险偏好：15。
- 增长目标：15。

如果 `completeness < 80`，不得生成最终结果，必须使用 `surveys/preference-survey.md` 继续采集。

不得说“60% 已足够驱动生成”。

如果 `collection_state.status != complete`，同样不得生成最终结果。

## 学习规则

只有真实输出了 A、B、C 三组完整候选后，才允许根据用户选择 A、B、C 更新偏好证据和权重。

如果没有三组候选，必须根据用户对具体标题、描述文案或 Tag 的自由反馈来保守更新偏好。

不得宣称永久记忆。只能说随着当前可用反馈增加，可以更贴近用户创作风格。
