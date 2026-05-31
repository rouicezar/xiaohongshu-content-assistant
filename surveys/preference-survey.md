# Preference Survey

## Purpose

Collect creator preferences without asking abstract questions that users cannot answer reliably.

Use example-based choices.

## First-Use Questions

Ask only what is needed to reach persona completeness 80.

Track:

- Which track best matches your account: AI tools, AI programming, workplace productivity, knowledge sharing, photography and design, digital technology, outfit, beauty, parenting, travel, food, or other?

Follower stage:

- Which stage is closest: 0-1000, 1000-10000, 10000-100000, or 100000+?

Risk preference:

- Choose a title direction:
  - A. Stable and accurate.
  - B. Balanced hook and accuracy.
  - C. Stronger curiosity and traffic orientation.

Growth goal:

- Which goal matters most for this post: likes, saves, shares, or follower growth?

## Title Preference Examples

Ask the user to choose one:

- A. Result-oriented: `3步搭好AI工作流`
- B. Pain-point: `别再手动整理资料了`
- C. Contrast: `用了才懂差距在哪`

Map:

- A increases result and save weights.
- B increases pain-point weights.
- C increases contrast and cognitive weights.

## Body Preference Examples

Ask the user to choose one:

- A. Sharing style: personal, natural, experience-based.
- B. Tutorial style: steps, checklist, practical workflow.
- C. Review style: use case, strengths, limits, recommendation.

Map:

- A increases sharing weight.
- B increases tutorial weight.
- C increases review weight.

## Feedback Question

After output, ask:

> Which result direction do you prefer this time: A, B, or C?

Update title, body, and tag preference weights according to the chosen direction and the explanation attached to each candidate group.

If the user gives free-form feedback, extract preference evidence and update weights conservatively.
