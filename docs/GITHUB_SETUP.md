# GitHub Setup — night-focus-ios

## Step 1: Repository verified

Repository: https://github.com/yigityvz/night-focus-ios (PUBLIC, empty as verified 2026-11-27). Default branch `main`. Do not create another repository. Connected GitHub read access is working, but a file-write operation returned HTTP 403; use your own Mac terminal for the initial push.

**Public repo security:** Never commit passwords, keys, tokens, certificates, provisioning secrets or private design files. Review `git diff --cached` before every push.

## Step 2: Prepare Git on macOS Terminal

Unzip the supplied `Night_Focus_iOS_Repo_Starter.zip` and open Terminal in the extracted `night-focus-ios` folder. Check identity first:

```bash
git --version
git config --get user.name
git config --get user.email
```

If either identity is empty, set your name/email with `git config --global user.name "..."` and `git config --global user.email "..."` (use a GitHub noreply email if preferred).

## Step 3: Create first commit and push

```bash
cd /path/to/night-focus-ios
git init -b main
git status
git add README.md docs .github .gitignore design
git diff --cached --stat
git commit -m "docs: bootstrap IOS project roadmap and learning workflow"
git remote add origin https://github.com/yigityvz/night-focus-ios.git
git push -u origin main
```

GitHub CLI (`gh auth login`) or a credential helper may be required; GitHub no longer supports account passwords for HTTPS git pushes. **Do not paste tokens into chat or remote URL.**

Check: `git status` should be clean; GitHub web should show README, docs, .github, design. Record actual URL and commit SHA in `docs/PROJECT_STATE.md`, then create `SETUP-IOS-002` for labels, project board and branch workflow.

## Step 4: Learn GitHub on every phase

Create Issue → create branch named e.g. `docs/ios-setup` → make small change → commit with clear message → push → open PR against `main` → review diff and checks → merge → update `PROJECT_STATE.md`, `SESSION_LOG.md` and `LEARNING_LOG.md`. First PR can be a documentation-only fix to practice the flow before coding.

Later: milestone, labels, GitHub Projects, Actions CI, protected/ruleset branches, releases, tagged versions, and deployment store tracking. Never mark a step complete before seeing GitHub proof.
