# Tag Rules

## Mandatory Profile Gate

Do not generate tags if `creator_profile.collection_state.status` is not `complete`.

If no readable creator profile exists, ask the next numeric profile question from `surveys/preference-survey.md` instead of generating tags.

Content confidence above 80 is not enough to generate tags.

## Core Purpose

Tags exist to hit Xiaohongshu search keywords and capture search traffic.

Tags must be based on the user's oral script. They should come from:

- Explicit tools or products in the script.
- The concrete content scenario.
- The user's stated problem.
- The tutorial/search intent.
- The target audience if clearly implied.

Do not add broad, generic, or unrelated tags just because they look popular.

## Required Keyword Sources

Extract tags from these layers, in priority order:

1. Product/tool entities from the script.
2. Specific technical topic or method.
3. Searchable tutorial intent.
4. Audience or role.
5. Content track.

For the sample topic in this project, good tags are closer to:

- `#UnderstandAnything`
- `#Cursor插件`
- `#AI编程`
- `#AI编程工具`
- `#项目知识图谱`
- `#上下文同步`
- `#多工具协同`
- `#ClaudeCode`
- `#Codex`
- `#保姆级教程`

Bad or weak tags:

- `#效率提升`
- `#编程学习`
- `#自我提升`
- `#小红书运营`
- `#效率神器`

These are too broad or detached from the oral script's search intent.

## Quantity

Use 5-8 tags for each group.

## Precise Search Tags

Precise search tags should capture exact search intent:

- Tool or product name.
- Specific use case.
- Concrete technical object.
- Tutorial keyword.
- Audience if relevant.

## Broad Traffic Tags

Broad traffic tags are still search tags. They may be wider than precise tags, but they must remain anchored to the script.

Allowed broadening:

- From `#Cursor插件` to `#AI编程工具`.
- From `#UnderstandAnything` to `#项目知识图谱`.
- From `#上下文同步` to `#多工具协同`.

Not allowed:

- Generic motivational or growth tags.
- Generic productivity tags with no search specificity.
- Platform operation tags unrelated to the script.

## Prohibitions

Do not use:

- Duplicate tags.
- Irrelevant tags.
- Popular tag stuffing.
- Tags not supported by the oral script.
- Tags that are only vaguely related, such as generic learning or self-improvement tags.
- Tags that imply unsupported claims.
