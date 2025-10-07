# github-play
This will be demo git repo for experimenting


# Conventional Commits – Quick Guide

## Format
```
<type>(optional scope): <short, imperative summary>

[optional body]

[optional footer(s)]
```

### Examples
```
feat(form): add user details form with validation
fix(form): correct phone regex for 10–15 digits
docs(readme): add setup and run instructions
refactor(ui): simplify button styles
style(css): format file with Prettier
test(form): add unit tests for email validation
chore(deps): update bootstrap to v5.3.3
```

---

## Types (kab use karein)

- **feat** – naya feature  
- **fix** – bug fix  
- **docs** – sirf documentation changes  
- **style** – code formatting/whitespace, logic change nahi  
- **refactor** – code restructure without feature/fix  
- **perf** – performance improvement  
- **test** – tests add/update  
- **build** – build system ya tools (webpack, vite)  
- **ci** – CI config files/scripts (GitHub Actions, Jenkins)  
- **chore** – routine tasks (deps update, cleanup), **no src/test changes**  
- **revert** – previous commit ko revert karna

> Tip: UI-related scope ke liye `ui`, API ke liye `api`, auth ke liye `auth`, form ke liye `form` jaise **scope** use karein.

---

## Good commit message rules
- **Imperative voice**: “add”, “fix”, “update” (not “added”, “fixed”).  
- **Short summary**: ideally ≤ 50–72 chars.  
- **Scope optional but helpful**: `feat(form): ...`  
- Body me **why** + **what** (agar zaroori ho).  
- Related issue/PR ko footer me link karein.

### Body + Footer example
```
feat(form): add user details form with validation

Adds client-side checks for email, phone, ZIP and DOB (18+).
Saves data to localStorage and shows success toast.

Closes #42
```

---

## Breaking changes
Agar API/contract break ho raha ho, footer me likhein:
```
feat(api): change POST /users payload

BREAKING CHANGE: "phone" is now required and must be E.164 format.
```
> Tools isse **major** version bump samajh lete hain.

---

## Versioning hints (Semantic Versioning)
- `feat` → **minor** bump (1.2.0 → 1.3.0)  
- `fix` → **patch** bump (1.2.0 → 1.2.1)  
- `BREAKING CHANGE` → **major** bump (1.x → 2.0.0)

---

## Quick cheatsheet

**Nayi file/feature**  
```bash
git commit -m "feat(form): add user details form page"
```

**Bug fix**  
```bash
git commit -m "fix(form): correct DOB age calculation (18+)"
```

**Docs**  
```bash
git commit -m "docs(readme): add run steps for xampp"
```

**Refactor (no behavior change)**  
```bash
git commit -m "refactor(form): extract validatePhone into helper"
```

**Revert**  
```bash
git revert <sha>
git commit -m "revert: <original subject>"
```

---

## Optional: enforce karein (commitlint + husky)

1) **Dev deps install**  
```bash
npm i -D @commitlint/{config-conventional,cli} husky
```

2) **commitlint.config.js**  
```js
export default { extends: ['@commitlint/config-conventional'] };
```

3) **Husky hook**  
```bash
npx husky init
echo "npx commitlint --edit \$1" > .husky/commit-msg
```

Ab se galat format wale messages fail ho jayenge ✅

---

## Common scopes (suggested)
- `form`, `ui`, `api`, `auth`, `db`, `deps`, `build`, `ci`, `docs`

---

## Why use this?
✅ Consistent commit messages  
✅ Easy changelog generation  
✅ Automatic semantic versioning  
✅ Team collaboration clarity

