# 🌿 Branch Management

The branch naming convention uses **only the developer’s name** to keep it  as simple as possible.

## Branch Naming Convention
```
<username>
```
Examples:
- `paul`
- `jean`
- `bernard`

Each developer works exclusively on their own branch.

## Creating Your Branch
```bash
git checkout -b <username>
```

## Pushing Changes
```bash
git add .
git commit -m "Description of changes"
git push --set-upstream origin <username>
```

---

# ✍️ Commit Naming Convention

To maintain clarity and consistency, commit messages follow a simple structure.

## Commit Format
```
<prefix>: <short description>
```

## Examples
```
feat: added new sales calculation
fix: corrected DAX error in revenue measure
refactor: cleaned Power Query steps
docs: updated workflow section in README
```

## Allowed Prefixes
| Prefix | Meaning |
|--------|---------|
| `feat` | New functionality, visuals, DAX, model elements |
| `fix` | Bug fixes, broken visuals, DAX corrections |
| `refactor` | Internal cleanup (DAX, PQ, naming) |
| `style` | Formatting, naming, layout updates |
| `docs` | Documentation updates |
| `perf` | Performance optimizations |
| `chore` | Minor maintenance tasks |

## Guidelines
- Keep messages short and descriptive.
- Use English.
- Avoid vague messages such as "update" or "changes".

---

# 🔀 Merge Requests (Pull Requests)

All changes must go through a Merge Request.

## Creating a Merge Request
1. Push your branch.
2. Open GitHub.
3. Select **New Pull Request**.
4. Set:
   - Source → your branch
   - Target → `develop` or `main`

## Review Checklist
- Visuals render correctly.
- Dataset refreshes without errors.
- **No sensitive data included.**
- Temporary files removed.

## Completing the Merge
- Use **Squash & Merge**.
- Delete the branch afterward.

---

# 🔧 ASCII Workflow Diagram
```
                               ┌──────────────────────────┐
                               │        MAIN BRANCH       │
                               │     (Stable Production)   │
                               └───────────────┬───────────┘
                                               │
                                          (Merge MR)
                                               │
                               ┌───────────────▼──────────────┐
                               │            DEVELOP            │
                               │       (Integration branch)    │
                               └───────────────┬──────────────┘
                                               │
                                      (Create branch)
                                               │
         ┌───────────────────────────┬─────────┴───────────┬───────────────────────────┐
         │                           │                     │                           │
   ┌────────────┐             ┌────────────┐        ┌────────────┐             ┌────────────┐
   │    PAUL    │             │    Jean    │        │  Bernard   │             │   OTHER    │
   │ (personal) │             │ (personal) │        │ (personal) │             │ developers │
   └─────┬──────┘             └─────┬──────┘        └─────┬──────┘             └─────┬──────┘
         │                            │                      │                           │
   (Commits)                    (Commits)              (Commits)                   (Commits)
         │                            │                      │                           │
         └───────────────┬────────────┴──────────────┬───────┴───────────────┬──────────┘
                         │                           │                        │
                         └──────────────►   Merge Request   ◄──────────────────┘
```

---

# 📬 Support
For questions or issues, open an Issue or contact the project maintainer.
