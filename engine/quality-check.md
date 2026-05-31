# Quality Check Engine

## Purpose

Score every generated result before output. Low-quality output must not be shown as a final answer.

## Score Schema

```yaml
quality_score:
  content_consistency: 0-20
  title_quality: 0-25
  body_quality: 0-20
  tag_quality: 0-10
  persona_match: 0-15
  platform_fit: 0-10
  total: 0-100
  decision: pass | revise | ask_user
  reason: string
```

## Scoring Rules

Content consistency, 20 points:

- Matches the source content.
- Does not invent facts.
- Keeps title, body, and tags aligned.

Title quality, 25 points:

- Each title is no longer than 20 Chinese characters.
- Best candidates are 12-18 Chinese characters.
- Uses a supported title structure.
- Avoids clickbait and false promises.

Body quality, 20 points:

- Scene-based.
- Easy to read.
- Easy to save.
- Uses short paragraphs and short sentences.
- Avoids obvious AI discourse markers.

Tag quality, 10 points:

- Uses 5-8 tags.
- Covers domain, scene, audience, and product when applicable.
- Avoids duplicates, irrelevant tags, and popular tag stuffing.

Persona match, 15 points:

- Matches the creator's track, risk preference, title preference, body preference, and growth goal.
- Preserves user style before traffic tactics.

Platform fit, 10 points:

- Fits Xiaohongshu expression habits.
- Avoids exaggerated guarantees.
- Avoids unsafe, infringing, or misleading language.

## Decision Rules

If `total >= 85`, output is allowed.

If `total < 85`, revise once and score again.

If the revised result is still below 85:

- Do not output it as final.
- Ask for missing context or preference.
- Explain the specific quality blocker briefly.

Never regenerate indefinitely.
