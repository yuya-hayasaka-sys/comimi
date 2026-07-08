# Row Writing Rules

## G列「AIプロンプト」

- Write one concise overview prompt per A列 template.
- Use the same G text for every split row of the same template.
- Describe what the inspector or AI should check, not only the document's title.
- Avoid making G列 the only place where cross-document consistency is described; put concrete consistency details in O列.
- Example: `重要事項説明書の説明・同意取得、記載項目、利用者負担・苦情窓口・緊急時対応の記載を確認する。`

## J列「要件テキスト」

- Split into one requirement/check per row.
- Prefer concrete evidence points visible in that document: dates, signers, roles, required items, logs, responsible persons, review history, and improvement status.
- Keep each row self-contained so an AI can judge the requirement without reading neighboring rows.
- Limit J列 to checks that can be completed by reading the document named in A列. Do not require another document, claim record, ledger, roster, plan, public information page, or external record to judge the J row.
- Move wording such as `整合`, `照合`, `矛盾`, `連動`, `反映`, `一致`, and `と比較する` to O列 when it means cross-document verification.
- Avoid unsupported legal claims unless the cited source supports them.

Good split for `重要事項説明書`:

1. `サービス提供開始前に、利用申込者又は家族へ重要事項を説明し、説明日、説明者、同意者、同意日が記録されているか確認する。`
2. `サービス内容、営業日・時間、利用料、通常の事業実施地域、苦情窓口、事故・緊急時対応、秘密保持、虐待防止の記載があるか確認する。`
3. `加算やその他費用を徴収する場合、根拠、金額、利用者同意、領収・説明方法が明確か確認する。`

## O列「整合性チェック」

- Add this column when the user asks to separate consistency checks.
- Write concrete cross-document checks with field names and target documents.
- Do not write only `○○と比較する。` or `○○との整合を確認する。`.
- Good: `利用者名、契約日、サービス種別、支給量、利用開始日が、契約書、受給者証、サービス提供記録、市町村提出済み契約内容報告書の該当項目と一致しているか確認する。`
- Good: `提供日、開始・終了時刻、サービス内容、担当職員、加算対象事実が、サービス提供記録、サービス提供実績記録票、請求明細書の該当項目と一致しているか確認する。`
- Bad: `契約書と比較する。`
- Bad: `請求根拠との整合を確認する。`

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
