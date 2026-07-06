# Row Writing Rules

## G列「AIプロンプト」

- Write one concise overview prompt per A列 template.
- Use the same G text for every split row of the same template.
- Describe what the inspector or AI should check, not only the document's title.
- Example: `重要事項説明書の説明・同意取得、記載項目、運営規程・契約書との整合を確認する。`

## J列「要件テキスト」

- Split into one requirement/check per row.
- Prefer concrete evidence points: dates, signers, roles, content consistency, logs, responsible persons, review history, and improvement status.
- Keep each row self-contained so an AI can judge the requirement without reading neighboring rows.
- Avoid unsupported legal claims unless the cited source supports them.

Good split for `重要事項説明書`:

1. `サービス提供開始前に、利用申込者又は家族へ重要事項を説明し、説明日、説明者、同意者、同意日が記録されているか確認する。`
2. `サービス内容、営業日・時間、利用料、通常の事業実施地域、苦情窓口、事故・緊急時対応、秘密保持、虐待防止の記載が運営規程・契約書と一致しているか確認する。`
3. `加算やその他費用を徴収する場合、根拠、金額、利用者同意、領収・説明方法が明確か確認する。`

## N列「引用元」

- Put exactly one URL per row.
- Do not place multiple URLs separated by newlines, commas, or spaces.
- Prefer stable HTML pages listed in `source-map.md`.
- Do not use a URL that returns 404. If a source moved, replace it with the current official landing page.

## Row Splitting

When one template needs multiple J rows:

- Repeat A列「テンプレート名」 on every split row.
- Repeat G列「AIプロンプト」 exactly on every split row.
- Preserve category/order/check flags from the original row.
- Leave unrelated generated columns unchanged or blank according to the source sheet's convention.
