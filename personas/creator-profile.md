# Creator Profile

## Purpose

The Skill must understand the creator before generating final content. The creator profile keeps generation aligned with account positioning and user style.

## Schema

```yaml
creator_profile:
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
  body_preference:
    weights:
      sharing: integer
      tutorial: integer
      review: integer
      opinion: integer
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

## Required Fields

- Track.
- Follower stage.
- Title preference.
- Body preference.
- Risk preference.
- Growth goal.

## Follower Stages

- 0-1000.
- 1000-10000.
- 10000-100000.
- 100000+.

## Risk Preferences

Conservative:

- Clear and accurate.
- Low exaggeration.
- Lower traffic ambition.

Balanced:

- Strong hooks with clear boundaries.
- Good default for most creators.

Traffic-oriented:

- Stronger curiosity and contrast.
- Still no false promises, clickbait, or irrelevant exaggeration.

## Growth Goals

- Likes.
- Saves.
- Shares.
- Follower growth.

## Completeness Rule

Completeness is a 0-100 score:

- Track: 15.
- Follower stage: 15.
- Title preference: 20.
- Body preference: 20.
- Risk preference: 15.
- Growth goal: 15.

If `completeness < 80`, do not generate final output. Ask example-based questions using `surveys/preference-survey.md`.

## Learning Rule

After the user chooses A, B, or C, update preference evidence and weights.

Do not claim permanent memory. Say that the Skill can better match the user's creator style as more usable preference information becomes available during use.
