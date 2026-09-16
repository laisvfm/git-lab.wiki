# ✍️ Commit Guidelines & Conventions

A well-crafted commit message is the key to maintaining a clean and understandable project history. We use **Conventional Commits** to standardize our workflow.

## 1. Subject Line Rules
When writing your commit message (`git commit -m "..."`), follow these rules so you never freeze trying to explain your work:

*   **Use the imperative mood:** Start with a verb in the imperative or infinitive (e.g., `fix`, `add`, `update`, `remove`). Tell Git what this commit *will do*, not what you *did*.
*   **Keep it short:** Limit the subject line to 50 characters to ensure readability. Keep it concise, no drama. Save the long story for the PR/Issue description.
*   **Capitalization:** Start with a lowercase letter to strictly follow the semantic commit standard.
*   **No period:** Do not end the sentence with a period.

## 2. Semantic Prefixes
Mixing a prefix standardizes the history and helps quickly identify the purpose of the change:

*   `feat:` A new feature.
*   `fix:` A bug fix.
*   `docs:` Changes to documentation only.
*   `refactor:` Code restructuring that neither fixes bugs nor adds features.
*   `chore:` Maintenance, configuration, or tooling tasks.

## 3. Practical Examples

**Format:** `prefix(optional scope): description`

*   `feat(auth): add login validation`
*   `chore: update dependencies`

**Right vs. Wrong:**
*   ❌ `added login page` ➔ ✅ `feat: add login page`
*   ❌ `fixing the header style` ➔ ✅ `fix: correct header style`
*   ❌ `updated README.md with instructions` ➔ ✅ `docs: update README with instructions`