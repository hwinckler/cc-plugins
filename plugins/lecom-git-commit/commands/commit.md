# Commit Command

Create a git commit following LECOM standards.

## Usage

```bash
/commit                    # Extract CARD-ID from current branch
/commit PLT-1234          # Use provided CARD-ID
```

## Behavior

When this command is invoked, you should:

1. **Determine CARD-ID:**
   - If CARD-ID is provided as argument, use it directly
   - Otherwise, extract from current branch name by running: `git rev-parse --abbrev-ref HEAD`
   - Supported patterns: `topic/PLT-8042`, `feature/PLT-8042`, `bugfix/PLT-8042`, `hotfix/PLT-8042`
   - If no match, ask user for CARD-ID

2. **Analyze changes:**
   - Run `git status` to see all files
   - Run `git diff` to see changes
   - Run `git log --oneline -5` to see recent commit style

3. **Generate commit message:**
   - Format: `[CARD-ID] Description`
   - Use Portuguese for description
   - Start with action words: "Implementação", "Correção", "Refatoração", "Adição", "Remoção", "Atualização"
   - Keep it concise (1-2 sentences)
   - Focus on WHAT changed, not HOW

4. **Create commit:**
   - Stage relevant files: `git add <files>`
   - Commit: `git commit -m "[CARD-ID] Description"`
   - Verify: `git status`

## Important Rules

- **NEVER** include Claude authorship or co-author tags
- **NEVER** use emojis in commit messages
- **DO NOT** commit sensitive files (.env, credentials.json, etc.)
- Warn if trying to commit secrets
- Don't create empty commits

## Examples

**Command:** `/commit`
**Branch:** `topic/PLT-8042`
**Result:** `[PLT-8042] Implementação de validação de entrada para integrações`

**Command:** `/commit PLT-9999`
**Branch:** Any
**Result:** `[PLT-9999] Correção de memory leak no carregamento dinâmico`
