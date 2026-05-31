# Development

## Stage 1: Requirements

Completed in `docs/requirements.md`.

The requirements merge the PRD and SkillHub platform constraints into testable acceptance criteria.

## Stage 2: Design

Completed in `docs/design.md`.

The design defines:

- Skill package structure.
- Gate-based runtime workflow.
- Content card schema.
- Creator profile schema.
- Quality score schema.
- Output contract.
- Compliance boundaries.

## Stage 3: Implementation Plan

Implement a minimal SkillHub package with Markdown-based instructions and rules.

Files to create:

- `SKILL.md`.
- `engine/content-understanding.md`.
- `engine/quality-check.md`.
- `outputs/output-format.md`.
- `personas/creator-profile.md`.
- `rules/body-rules.md`.
- `rules/compliance-rules.md`.
- `rules/tag-rules.md`.
- `rules/title-rules.md`.
- `surveys/preference-survey.md`.
- `templates/generation-templates.md`.

No executable code is required for V1. Keeping V1 as a rule-driven Skill package reduces SkillHub security review surface and matches the PRD's emphasis on workflow and generation quality.

## Stage 4: Testing Plan

Testing is file and rule validation for V1:

- Required files exist.
- `SKILL.md` references all supporting modules.
- Content confidence gate uses 80.
- Persona completeness gate uses 80.
- Quality threshold uses 85.
- Output order matches the PRD.
- Feedback learning asks for A/B/C preference only when real A/B/C candidate groups exist.
- Compliance language avoids permanent memory and guaranteed outcomes.

Manual scenario tests:

- Low content confidence should ask questions and stop generation.
- Low persona completeness should ask preference questions and stop generation.
- Passing gates should generate title/video-description/tag output and score it.
- First-use persona collection should stop generation until completeness reaches 80.
- Persona collection should ask one numeric-choice question per turn and save each answer before continuing.
- Missing persona data should block all generation output.
- Mandatory profile gate should be duplicated in files commonly read by partial Skill loaders.
- Video description copy should default to 50-100 Chinese characters and must not become a long post body.
- Tag output should be validated against oral-script search keywords, not generic traffic words.
- A/B/C feedback should be blocked unless real A/B/C candidate groups exist.
- Failed score should revise once, then ask for more information if still below threshold.

## Commit and Push Notes

The current working directory was not a Git repository at the start of this work. Commit and push can only be completed after a repository and remote are available.
