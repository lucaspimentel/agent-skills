---
name: update-pr-description
description: "Update the PR's title and description to accurately reflect the changes."
disable-model-invocation: true
---

## Steps
1. Fetch PR details: `gh pr view --json title,body,commits,files`
2. Review the full diff across all commits: `gh pr diff`
3. Draft the title and description using the requirements below.
4. Show only the proposed title (as `current -> proposed` when changing) and a concise bulleted summary of the proposed description changes (added, updated, removed) in chat; omit the full description body.
5. Stop after presenting the summary and wait for explicit confirmation in chat before running `gh pr edit`.
6. Once confirmed, apply the update via stdin:
   ```bash
   gh pr edit --title "..." --body-file - <<'EOF'
   <new description>
   EOF
   ```

## Title Requirements
- Keep concise (≤ 72 characters recommended)
- Use imperative mood (e.g., "Add feature" not "Adds feature")
- If the title already starts with a tag in `[]` (e.g., `[Build]`, `[Azure Function]`), preserve it exactly and only update the rest of the title.
- If there is no existing tag, add an appropriate topic tag in `[]`:
  e.g., "[Azure Function] Add feature"

## Description Requirements
- Follow repository template if available (search case-insensitive):
  - `pull_request_template.md`
  - `.github/pull_request_template.md`
  - `docs/pull_request_template.md`
- If no template, include:
  - Summary of changes (what and why)
  - Testing performed (state that the suite passes rather than citing test counts)
  - Breaking changes or migration notes (if applicable)
- Use bullet points for clarity
