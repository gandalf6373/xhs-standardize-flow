---
name: xhs-standardize-flow
description: Generate editable Xiaohongshu content packages from a domain and keywords: topic angles, rewrite prompts, title candidates, and draft body copy. Use when the user wants a standardized workflow for selecting a post angle, finding a reference structure, and producing original-but-editable copy.
---

# Xhs Standardize Flow

## Overview

Turn a domain plus keywords into a reusable Xiaohongshu content package. The output should be editable, not final-publish ready: a topic direction, a reference-finding prompt, a body rewrite prompt, an image rewrite prompt, title candidates, and a draft post.

## When To Use

- The user provides a domain, keyword, audience, or posting goal and wants content output.
- The user wants a repeatable workflow for selecting a topic, finding a reference post, rewriting the body, and reworking the images.
- The user asks for a standard package they can edit in another model or tool.

## Input Contract

- Required: domain and keywords.
- Helpful: target action, audience, tone, and any source/reference post.
- If the request is vague, ask one question only for the most important missing field, usually audience or posting goal.

## Example Inputs

- `儿童 牙齿 评论多`
- `宠物 驱虫 科普`
- `小红书 引流 口腔护理`
- `母婴 睡眠 经验分享`

## Workflow

1. Parse the domain, keywords, and goal into a clear content angle.
2. Produce 3 candidate topic directions, then pick 1 recommended direction.
3. Draft a reference-finding prompt for a model or human to locate a high-signal Xiaohongshu post.
4. Draft a body rewrite prompt that asks for an original structure inspired by the reference and the provided facts.
5. Draft an image rewrite prompt that keeps the visual idea but rewrites the visual presentation and text overlays.
6. Generate 5 title candidates and 1 editable body draft.
7. Finish with edit notes: what to verify, what to localize, and where to replace placeholders.

## Output Format

Always return these sections:

- `1. 推荐选题`
- `2. 备选选题`
- `3. 参考稿筛选提示词`
- `4. 正文洗稿提示词`
- `5. 图片洗稿提示词`
- `6. 标题候选`
- `7. 可编辑正文草稿`
- `8. 编辑备注`

Keep the draft modular. Use placeholders such as `[补充案例]`, `[补充数据]`, and `[更口语化表达]` when a detail should be edited later.

## Quality Rules

- Prefer original wording over copying.
- Use reference posts for structure, angle, and pacing, not for verbatim text.
- If the reference looks weak, say so and suggest a better angle.
- Keep the tone natural and concise; avoid inflated marketing language unless the user asked for that tone.
- Do not output content that clearly copies another author's exact wording or unique structure.
- If the user asks for a stronger commercial tone, make it explicit in the draft and title options.

## Reference Material

See [output-template.md](references/output-template.md) for a reusable answer structure and prompt patterns.
See [example-output.md](references/example-output.md) for a concrete end-to-end example.
