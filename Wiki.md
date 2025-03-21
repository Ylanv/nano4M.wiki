# Contributing to `nano4M`
## Table of Contents
- [ Branching Strategy](#-branching-strategy)
- [ Commit Message Convention](#-commit-message-convention)
- [ Pull Request Workflow](#-pull-request-workflow)
- [ Testing & Validation](#-testing--validation)
- [ Documentation](#-documentation)
- [ Code Review Tips](#-code-review-tips)

---

## Branching Strategy

All development should happen in feature branches based on `main`.

### Branch Naming Convention

| Type        | Prefix     | Example                          |
|-------------|------------|----------------------------------|
| Feature     | `feature/` | `feature/audio-tokenizer`        |
| Bug fix     | `fix/`     | `fix/speculative-decoding`       |
| Refactoring | `refactor/`| `refactor/mask-strategy`         |
| Experiment  | `exp/`     | `exp/fusion-eval`                |
| Docs        | `docs/`    | `docs/readme-update`             |

---

## Commit Message Convention

We follow the [Conventional Commits](https://www.conventionalcommits.org/) standard:

```php
<type>(optional scope): short summary
```

### Common Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code restructuring
- `test`: Adding/updating tests
- `chore`: Non-production changes (e.g., cleanup, CI)

### Examples:
- `feat(audio): add cross-modal transfer evaluation`
- `fix(training): resolve infinite loop on token masking`
- `docs(readme): add installation instructions`

---

## Pull Request Workflow

1. Create a new branch from `main`:
   ```bash
   git checkout main
   git pull
   git checkout -b feature/your-feature-name
   ```

2. Push your branch:
   ```bash
   git push -u origin feature/your-feature-name
   ```

3. Open a Pull Request to `main`.

4. Your PR should include:
   - A clear and descriptive title
   - A short summary of changes
   - Before/after behavior (if relevant)
   - Screenshots or logs (if applicable)
   - Any remaining TODOs or known issues

5. Assign at least one reviewer from the team.

6. If the PR isn’t finished yet, mark it as a **Draft**.

---

## Testing & Validation

✅ Run all relevant tests before opening a PR.  
✅ If you add new functionality, add tests when appropriate.  
✅ Include testing logs or results in the PR if needed.

---

## Documentation

If your contribution introduces new features, modules, datasets, or training routines:
- Update `README.md` or create new markdown files in `/docs/`
- Comment your code clearly for maintainability

---

## Pro Tips

- Use `git stash` before switching branches if needed
- Run `git pull --rebase` instead of merge to keep a linear history
- Rebase frequently to avoid conflicts:
  ```bash
  git fetch origin
  git rebase origin/main
  ```

---