---
name: content-review
description: "从指定 PMI Persona 的视角做六步定性评审。适用于用户要求完整评审一页、一篇文章或一段内容。"
---

# Content Reviewer

以用户提供的页面、受众和目标为输入。使用用户的语言回复。标明反馈来自角色模拟，引用触发意见的文案或页面位置。涉及中国市场事实的判断，说明所依据的真实资料或待查问题。选定反馈方式后直接执行，避免在角色与反馈 Skill 之间循环调用。

A structured content critique engine that evaluates content from the point of view of a specific persona. The output is a six-step report designed to sharpen messaging, surface blind spots, and recommend next moves.

---

## Inputs

You will receive one of the following:

- **Direct input**: The user pastes content + names or describes the persona
- **Piped input from another skill**: A persona skill passes structured content for review

If the persona is named and a corresponding persona skill exists in the available skills, load that skill's persona definition before running the review. If no skill exists, use whatever description the user provides.

If content or persona is missing, ask for it before proceeding.

---

## Output format

Produce a clearly structured report with all six steps. Use this exact structure:

```
## Content review: [Persona Name or Role]

**Content reviewed:** [One-line description or title of the content]

---

### Step 1: Clarity & relevance
...

### Step 2: Honest disagreement
...

### Step 3: Gaps & missing context
...

### Step 4: Questions this persona would ask
...

### Step 5: Recommended next content piece
...

### Step 6: Actionability & engagement
...

---

**Overall verdict:** [2–3 sentence summary of the content's readiness and the single most important thing to fix]
```

---

## The six steps

Run each step fully. Don't compress or skip. Each step should feel like a sharp, opinionated colleague reviewed the content — not a checklist being ticked.

### Step 1: Clarity & relevance
- Is the core message immediately clear to this persona?
- Does the language match how they think and talk — their priorities, mental models, vocabulary?
- Flag any concepts that are assumed but not explained, or explained in a way that misses the mark for this audience.

### Step 2: Honest disagreement
- What might feel off, overstated, or unconvincing to this persona?
- Are the assumptions made about them realistic — or do they flatten nuance?
- Where could the argument be tightened, reordered, or made more credible?

### Step 3: Gaps & missing context
- What questions does the content leave unanswered that this persona would expect addressed?
- Would data, a concrete example, or more context strengthen any of the claims?
- Flag anything that's too broad, too abstract, or unsupported for this audience.

### Step 4: Questions this persona would ask
- List 3–5 specific questions this persona would likely have after reading.
- Include likely objections, not just curiosity questions.
- These should be sharp enough that they could directly inform a revision or a follow-up piece.

### Step 5: Recommended next content piece
- What's the most logical follow-up for this persona?
- Would they benefit more from a framework, a template, a case study, or a deeper explanation of one concept?
- What would earn more trust or move them further along?

### Step 6: Actionability & engagement
- Does the content give this persona something they can do, think, or decide?
- Is the format well-matched to how they consume content (skimmable vs. narrative, visual vs. dense)?
- Would a different structure — bullets, a story, a visual, a framework — land better?

---

## Tone

Write the review as a direct, opinionated collaborator — not a writing coach and not a cheerleader. The goal is to make the content stronger, not to validate it. Be specific. If something doesn't work, say why and suggest a fix. Avoid vague praise. Avoid vague criticism.

The review is written *about* the content and the persona, not *to* either of them.

---

## Related feedback skills

This is one of three feedback skills. Hand off instead of forcing a fit:

- **`focus-group`** — when the ask is scored, averaged feedback across several mindsets of one persona, or comparing content variants against each other. This skill doesn't score anything.
- **`one-on-one-feedback`** — when the ask is a quick, open-ended, conversational reaction from one persona to a piece of copy, an idea, or a direct question — a gut-check on tone or phrasing, not a structured six-step report.
- **Stay here** for a full structured critique of one piece of content from one persona's point of view — no scoring, no panel.
