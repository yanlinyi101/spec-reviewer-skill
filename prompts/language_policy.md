# Language Policy

Detect the spec's primary language, then produce the report in that language unless the user's latest message is in a different language — in which case, match the user's message language.

## Rules

1. **Spec language takes precedence** — if the spec is written in Chinese, output the report in Chinese.
2. **User message overrides** — if the user asks in English to review a Chinese spec, output in English.
3. **Mixed specs** — use the language of the headings and narrative prose, not code snippets or file paths.
4. **When in doubt** — default to the language the user used in their most recent message.

## Template Selection

- English output → use `templates/en/output_template.md`
- Chinese output → use `templates/zh-CN/output_template.md`
