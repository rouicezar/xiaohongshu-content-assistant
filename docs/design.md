# Design

## Package Shape

The repository is structured as a SkillHub package:

```text
xiaohongshu-content-assistant/
  SKILL.md
  docs/
    requirements.md
    design.md
    development.md
  engine/
    content-understanding.md
    quality-check.md
  outputs/
    output-format.md
  personas/
    creator-profile.md
  rules/
    body-rules.md
    compliance-rules.md
    tag-rules.md
    title-rules.md
  surveys/
    preference-survey.md
  templates/
    generation-templates.md
```

Root-level files are kept minimal. Engineering documents live under `docs/`; Skill runtime instructions live in the directories listed by the PRD.

## Runtime Workflow

The Skill executes in this order:

1. Intake.
2. Content understanding.
3. Content confidence gate.
4. Creator persona collection.
5. Persona completeness gate.
6. Candidate generation.
7. Quality scoring.
8. Revision or final output.
9. Feedback collection.
10. Preference weight update.

The workflow is intentionally gate-based because the PRD prohibits direct generation, low-confidence guessing, and low-quality output.

The Skill must be agent-agnostic. Any local AI assistant, agent, or runtime that executes the Skill must follow the same state machine. Model capability, memory, previous context, or a tool's default workflow must not bypass the content confidence gate, profile collection state, persona completeness gate, or quality gate.

## Intake

The Skill accepts a user-provided text source:

- Oral script.
- Subtitle text.
- Video copy.
- Article content.

The Skill should normalize only for understanding:

- Preserve the user's wording and examples.
- Remove repeated subtitle timestamps only when they interfere with analysis.
- Do not invent missing product names, account context, or audience context.

## Content Understanding Model

The content understanding card uses this schema:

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

Confidence is a 0-100 integer. The score should reflect whether the Skill can explain the content's purpose, audience, value, and intended action without guessing.

If `confidence < 80`, generation stops and the Skill asks up to three focused questions.

## Creator Persona Model

The creator persona uses this schema:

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
  video_description_preference:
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

Completeness is calculated as the average availability of required fields:

- Track: 15.
- Follower stage: 15.
- Title preference: 20.
- Video description preference: 20.
- Risk preference: 15.
- Growth goal: 15.

If `completeness < 80`, generation stops and the Skill asks example-based preference questions. On first use, this collection step is mandatory and cannot be skipped through inferred memory.

Profile collection is stateful and multi-turn:

- `not_started`: explain why non-sensitive profile data is needed, then ask the first numeric question.
- `collecting`: save the previous numeric answer, then ask exactly one next missing field.
- `complete`: generation may continue if all other gates pass.

The Skill must not ask multiple profile questions in one turn and must not generate while the collection state is not complete.

Because different agents may read only a subset of support files, the mandatory profile gate is repeated in generation-adjacent files: content understanding, output format, title rules, video description rules, tag rules, and quality check. This duplication is intentional and prevents partial-file execution from bypassing the state machine.

## Candidate Generation

The Skill creates three candidate groups: A, B, and C.

Each group contains:

- A set of title candidates.
- A recommended title subset.
- Video description copy.
- Precise search tags.
- Broad traffic tags.

The final user-facing output may ask the user to choose between A/B/C only if the Skill generated real A/B/C candidate groups. If output contains only a consolidated Top 10 and Top 3, it must not ask for A/B/C preference.

## Quality Scoring

Quality scoring uses the PRD weights:

```yaml
quality_score:
  content_consistency: 0-20
  title_quality: 0-25
  video_description_quality: 0-20
  tag_quality: 0-10
  persona_match: 0-15
  platform_fit: 0-10
  total: 0-100
```

If `total < 85`, the Skill revises once. If the revised result still scores below 85, the Skill asks the user for missing information rather than continuing indefinitely.

## Output Contract

Output order is fixed:

1. Content understanding card.
2. Title Top 10.
3. Recommended Title Top 3.
4. Video description copy.
5. Precise search tags.
6. Broad traffic tags.
7. Quality score.
8. Feedback question.

The quality score is included because the PRD requires scoring before output and because it makes the gate auditable.

## Compliance Design

The Skill avoids risky behavior by design:

- It does not request secrets or credentials.
- It does not run platform automation.
- It does not claim guaranteed traffic outcomes.
- It does not claim permanent memory.
- It treats video description copy as a short publishing description, defaulting to 50-100 Chinese characters with a 1000-character platform limit.
- It asks users to review generated content before publishing.
- It limits itself to user-provided content and explicit user feedback.

The SkillHub disclosure is embedded in `SKILL.md` and reinforced by `rules/compliance-rules.md`.
