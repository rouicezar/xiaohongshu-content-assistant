# Requirements

## Scope

Build a SkillHub-ready Skill package for Xiaohongshu content packaging.

The Skill covers only Skill 1 from the PRD:

- Xiaohongshu title generation.
- Xiaohongshu video description copy generation.
- Xiaohongshu tag generation.

The Skill does not cover image generation, cover design, publishing automation, account operation automation, scraping, engagement automation, or data collection beyond the user-provided content and explicit feedback.

## Platform Context

The package is intended for upload to Xiaohongshu SkillHub. SkillHub distributes Skills through an installation command that users install into their local AI assistant runtime.

The Skill package must therefore include:

- `SKILL.md` as the primary Skill definition.
- Supporting rule, persona, engine, survey, template, and output files.
- Clear user-facing disclosures about function, scope, limits, risks, and third-party model assumptions.

## Functional Requirements

The Skill must accept these content inputs:

- Oral scripts.
- Subtitle files or subtitle text.
- Video copy.
- Article content.

The Skill must produce, only after passing gate checks:

- A content understanding card.
- Title Top 10.
- Recommended Title Top 3.
- Xiaohongshu video description copy.
- Precise search tags.
- Broad traffic tags.

The Skill must first understand the content before generating any output. Direct generation is prohibited.

The Skill must be compatible with different local AI assistants and agent runtimes. Requirements are expressed as hard state-machine gates, not as tool-specific behavior. No agent may skip profile collection because it can infer style from memory or previous context.

## Content Understanding Requirements

The Skill must identify:

- Content track.
- Content type.
- Core value.
- Core emotion.
- Save-worthy value.
- User benefit.
- Content understanding confidence.

Supported tracks:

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

Supported content types:

- AI news.
- Tool review.
- Tutorial.
- Project practice.
- Opinion content.
- Resource recommendation.

If content understanding confidence is below 80, the Skill must not generate titles, video description copy, or tags. It must ask clarifying questions.

## User Persona Requirements

On first use, the Skill must establish a creator persona.

The persona must cover:

- Track.
- Follower stage.
- Title preference.
- Video description preference.
- Risk preference.
- Growth goal.

Follower stages:

- 0-1000.
- 1000-10000.
- 10000-100000.
- 100000+.

Risk preferences:

- Conservative.
- Balanced.
- Traffic-oriented.

Growth goals:

- Likes.
- Saves.
- Shares.
- Follower growth.

On first use, the Skill must explicitly ask to collect non-sensitive creator profile data before generation. It must not infer enough persona data from memory, previous writing, or external style references unless the user explicitly asks to use that source.

Profile collection must be a step-by-step multi-turn process:

- Ask only one profile question per turn.
- Use numeric options such as 1, 2, and 3.
- Store the user's answer before asking the next missing field.
- Never present the full profile survey in one message.
- Never generate titles, video description copy, tags, or quality scores before profile data is complete enough to pass the gate.

The profile gate must be duplicated in all generation-adjacent instruction files so agents that only read partial Skill files still cannot generate without complete profile data.

Title and video description preferences must be collected through examples or choices, not by asking the user to describe abstract preferences.

If persona completeness is below 80, the Skill must not generate final content. It must continue persona collection.

## Generation Requirements

Titles must:

- Be no longer than 20 Chinese characters.
- Prefer 12-18 Chinese characters.
- Match the content.
- Follow Xiaohongshu expression habits.
- Respect user style before traffic tactics.

Supported title structures:

- Result-oriented.
- Pain-point.
- Contrast.
- Cognitive.
- Experience.
- Comparison.
- Save-worthy.
- Audience-specific.

Titles must not:

- Be clickbait.
- Make false promises.
- Use irrelevant exaggeration.
- Conflict with video description copy.

Video description copy means the short text entered before publishing a Xiaohongshu video.

Video description copy must:

- Default to 50-100 Chinese characters.
- Stay within the 1000-character platform limit.
- State the video hook, core value, or viewer benefit.
- Avoid becoming a full post body, tutorial steps, or long article unless the user explicitly requests a long version.

Video description copy must avoid obvious AI discourse markers such as:

- First.
- Second.
- Finally.
- In conclusion.
- To summarize.

Tags must:

- Include 5-8 tags.
- Be based on product/tool entities, specific scenarios, user problems, tutorial intent, and search keywords from the user's oral script.
- Avoid generic low-intent tags such as broad productivity, learning, self-improvement, or platform-operation tags unless the oral script is actually about those topics.
- Prioritize Xiaohongshu search traffic over decorative popularity.

## Quality Requirements

Every generated result must be scored before output.

Weights:

- Content consistency: 20%.
- Title quality: 25%.
- Video description quality: 20%.
- Tag quality: 10%.
- User persona match: 15%.
- Platform fit: 10%.

If the total score is below 85, the Skill must regenerate or revise before final output.

To prevent loops, a generation attempt limit must be enforced by the Skill workflow. If the result still fails after the allowed attempts, the Skill must explain the blocking reason and ask for user input.

## Feedback Learning Requirements

After output, the Skill must ask which result group the user prefers:

- A.
- B.
- C.

The Skill must use the answer to update:

- Title preference weight.
- Video description preference weight.
- Tag preference weight.

The Skill must reduce repetitive questions over repeated use when enough preference evidence is available.

The Skill must not claim permanent memory. It may say that it will better understand the creator style as more usable preference information becomes available.

## SkillHub Compliance Requirements

The Skill must:

- Clearly disclose major functions, scope, limits, and risks.
- Avoid guarantees such as viral growth, guaranteed traffic, or guaranteed follower increase.
- Avoid claiming permanent memory.
- Avoid collecting secrets, passwords, API keys, private keys, or credentials.
- Avoid automation that simulates engagement, manipulates statistics, or bypasses platform controls.
- Avoid illegal, infringing, misleading, or unsafe content guidance.
- Respect third-party model and API authorization requirements.
- Avoid copying proprietary templates, paid course material, or unauthorized third-party content.

## Acceptance Criteria

The package is acceptable when:

- `SKILL.md` exists and defines the complete workflow.
- Supporting module files exist under the existing directories.
- The Skill has hard gates for content confidence below 80 and persona completeness below 80.
- The output format follows the PRD order.
- The quality scoring threshold is 85.
- The feedback learning flow asks for A/B/C preference and updates weights only when real A/B/C candidate groups exist.
- A/B/C feedback is allowed only when real A/B/C candidate groups were generated.
- SkillHub disclosures are present.
- Local validation confirms required files and required gate rules.
