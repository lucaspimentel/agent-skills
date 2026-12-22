---
name: update-pr-description
description: "Update the PR's title and description to accurately reflect the changes."
disable-model-invocation: true
---

Update the PR's title and description to accurately reflect the changes.

## Analysis Steps
1. Fetch PR details: `gh pr view --json title,body,commits,files`
2. Review all commits and changes: `gh pr diff`
3. Understand the full scope of changes (not just latest commit)

## Title Requirements
- Keep concise (≤ 72 characters recommended)
- Use imperative mood (e.g., "Add feature" not "Adds feature")
- Accurately summarize the overall change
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
  - Testing performed (do not include test counts such as "23 tests passed"; state that the suite passes instead)
  - Breaking changes or migration notes (if applicable)
- Keep concise but complete
- Use bullet points for clarity

## Updating PR
1. Present the proposed title (showing `current -> proposed` when changing) and a concise bulleted summary of the proposed description changes (added, updated, removed) in chat, without printing the full description body.
2. Ask for confirmation in chat and wait for the user's reply before modifying the PR.
3. Once confirmed, apply the update directly via stdin:
   ```bash
   gh pr edit --title "..." --body-file - <<'EOF'
   <new description>
   EOF
   ```
