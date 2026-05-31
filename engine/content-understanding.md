# Content Understanding Engine

## Mandatory Profile Gate

Before generating titles, recommended titles, video description copy, tags, quality scores, or final output, check whether `creator_profile.collection_state.status` is `complete`.

If there is no readable `creator_profile`, or if the profile is incomplete, stop after content understanding and ask only the next numeric profile question from `surveys/preference-survey.md`.

Content confidence above 80 only allows moving to profile collection. It does not allow generation without a complete profile.

Never say "confidence is above 80, start generating" unless the creator profile is also complete.

## Purpose

Analyze the user's content before any generation. The Skill must understand what the content is about, why it matters, and what the user can gain from it.

## Output Schema

```yaml
content_card:
  track: string
  content_type: string
  core_value: string
  core_emotion: string
  save_value: string
  user_benefit: string
  confidence: integer
  missing_information:
    - string
```

## Supported Tracks

- AI tools.
- AI programming.
- Workplace productivity.
- Knowledge sharing.
- Photography and design.
- Digital technology.
- Outfit.
- Beauty.
- Parenting.
- Travel.
- Food.
- Other.

## Supported Content Types

- AI news.
- Tool review.
- Tutorial.
- Project practice.
- Opinion content.
- Resource recommendation.

Map descriptive labels into these supported types. For example, "保姆级教程" should be classified as "Tutorial" rather than treated as a new content type.

## Field Guidance

`core_value` should describe the main useful point of the content.

`core_emotion` should describe the emotional angle, such as surprise, relief, anxiety, excitement, curiosity, confidence, or reflection.

`save_value` should explain why a Xiaohongshu user would save the post.

`user_benefit` should explain what the reader can do, learn, avoid, decide, or improve after reading.

`confidence` should be a 0-100 integer.

## Confidence Gate

If `confidence < 80`, stop generation and ask up to three questions.

Ask only questions that directly improve understanding. Examples:

- What audience is this content mainly for?
- What result should readers get after reading this post?
- Is this content mainly a tutorial, review, opinion, news update, or resource recommendation?

Do not guess missing product names, reader profiles, or creator goals.
