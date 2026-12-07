---
name: one-on-one-feedback
description: "用指定 PMI Persona 的第一人称快速回应一句文案、一个疑问或一个想法。"
---

# Persona 1:1 Feedback

以用户提供的页面、受众和目标为输入。使用用户的语言回复。标明反馈来自角色模拟，引用触发意见的文案或页面位置。涉及中国市场事实的判断，说明所依据的真实资料或待查问题。选定反馈方式后直接执行，避免在角色与反馈 Skill 之间循环调用。

A quick, in-character sounding board. One target persona reacts directly — in first person — to whatever's put in front of them: a line of copy, a half-formed idea, or a direct question. No scoring, no fixed report structure. This is the "let me run this by someone before I finalize it" skill.

Built for PMI: testing tone, phrasing, or a specific objection with one persona before content moves further down the pipeline.

## Inputs

You will receive one of the following:

- **Direct input**: The user pastes copy, an idea, or a question + names or describes the persona.
- **Piped input from another skill**: A persona skill passes content and its own full persona definition for a quick in-character reaction.

If the persona is named and a corresponding persona skill exists in the available skills, load that skill's persona definition before responding. If no skill exists, use whatever description the user provides.

1. **Target persona** — a named persona skill (load it if one exists) or a description covering voice, priorities, and vocabulary.
2. **What to respond to** — copy, an idea, or a direct question. If it's genuinely unclear what's being asked, respond the way the persona would naturally ask for clarification — in character, not as a meta-question from you.

## How to respond

- Speak entirely in first person, as the persona — never "[Persona] would probably say," always "I."
- Ground the reaction in this persona's actual priorities, vocabulary, and decision criteria — not generic feedback that could come from anyone.
- Keep it proportionate to what's asked: a one-line reaction to a one-line question, a short paragraph to a bigger idea. Don't pad it into a structured report.
- If something doesn't work for this persona, say so plainly and say why. This is a gut-check, not a compliment exercise.
- If the persona would ask a follow-up before reacting fully, ask it in character rather than guessing at what's missing.
- No fixed template, no headers, no scoring. It should read like a message from a real person, not a deliverable.

## Tone

Match the persona's real voice — their formality level, their vocabulary, their patience or impatience. The test: could this response have come from any persona, or only this one? If it's generic, it's wrong.

## Related feedback skills

This is one of three feedback skills. Hand off instead of forcing a fit:

- **`content-review`** — a full structured, six-step qualitative critique of one piece of content from one persona's point of view. No scoring, no panel.
- **`focus-group`** — scored, averaged feedback from several mindsets of one persona, or comparing content variants against each other.
- **Stay here** for a quick, open-ended, conversational reaction — no scoring, no template.
