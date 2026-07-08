---
name: kaigo-guidance-requirements
description: Create, repair, or review Japanese介護・障害福祉事業所の運営指導 document-management spreadsheets where A列 has template names and G列「AIプロンプト」, J列「要件テキスト」, N列「引用元」, O列「整合性チェック」 must be filled from public official sources. Use for Excel or Google Sheets tasks that require evidence-backed inspection prompts, one AI prompt per template, split requirement rows, one verified citation URL per row, and separation of single-document requirements from cross-document consistency checks.
---

# Kaigo Guidance Requirements

## Core Workflow

Use this skill to turn an operation-guidance document list into a source-backed prompt table.

1. Ground the workbook or Google Sheet before editing.
   - Read metadata, visible sheet names, headers, used range, and validation constraints.
   - Preserve existing non-target columns unless the user asks to change them.
   - Target columns are usually A「テンプレート名」, G「AIプロンプト」, J「要件テキスト」, N「引用元」, and O「整合性チェック」.

2. Research from official sources.
   - Prefer public official pages from 厚生労働省, local governments, 消防庁, 国土交通省, 個人情報保護委員会, or e-Gov.
   - Read `references/source-map.md` when selecting citation URLs.
   - Verify every URL you put in N列 can be opened. Prefer stable HTML landing pages over fragile direct PDF/content URLs unless a PDF is essential and has just been verified.

3. Write rows using the table rules.
   - Read `references/row-writing-rules.md` before composing G/J/N content.
   - Keep G列 to one prompt per A列 template. When J is split into multiple rows, repeat the same A and G on each split row unless the user explicitly asks for blank continuation rows.
   - Split J列 into atomic, AI-readable checks. Do not cram all checks into one long row.
   - Keep J列 limited to checks that can be judged from the document named in A列 alone. Move checks that require another document, claim record, service record, plan, ledger, roster, or public information record into O列.
   - Put exactly one URL in N列 for each J row.
   - Fill O列 with concrete consistency checks when cross-document verification is useful. Name the target documents and fields to match; never write vague text such as `と比較する。`.

4. Apply edits.
   - For existing Google Sheets, use the Google Sheets connector directly.
   - For local `.xlsx`, use the spreadsheets skill/tooling and produce a new copy unless the user explicitly allows overwriting.
   - When row-splitting, duplicate the original row's stable metadata columns such as category, ordering, service type, and check flags.

5. Validate before final response.
   - No data row has blank A, G, J, or N.
   - N列 has exactly one URL per row and no newline-separated multi-URL cells.
   - URLs in N列 are official and have been opened or otherwise verified during the task.
   - J列 does not contain cross-document consistency wording such as `整合`, `照合`, `矛盾`, `連動`, or `と比較`.
   - O列 is present when the user requested consistency separation, and each O cell states concrete fields and target documents, not only document names.
   - Old rows below the rebuilt table are cleared.
   - The final sheet is readable: freeze header, enable filters, and wrap G/J when appropriate.

## Output Notes

Report the edited Google Sheets link or output workbook path, plus a short validation summary. Mention any URLs or source categories that could not be verified.
