# Generation Templates

## Candidate Group Pattern

Generate three candidate directions:

```yaml
groups:
  A:
    direction: stable_accuracy
    best_for: conservative or clarity-focused users
  B:
    direction: balanced_growth
    best_for: balanced users
  C:
    direction: stronger_hook
    best_for: traffic-oriented users, while still avoiding clickbait
```

## Title Template Inputs

Use:

- Content track.
- Content type.
- Core value.
- User benefit.
- Save-worthy value.
- Creator title preference weights.
- Risk preference.
- Growth goal.

Do not use unsupported facts.

## Body Template Inputs

Use:

- User content.
- Content type.
- Core emotion.
- Creator body preference weights.
- Reader benefit.
- Risk preference.

Keep the body short, readable, and save-worthy.

## Tag Template Inputs

Use:

- Domain.
- Scene.
- Audience.
- Product or tool, if present.
- Content type.

Create separate precise search tags and broad traffic tags.

## Revision Template

When quality score is below 85:

1. Identify the lowest scoring dimension.
2. Revise only that dimension unless alignment requires a broader change.
3. Re-score.
4. If still below 85, ask the user for missing information.

Do not loop indefinitely.
