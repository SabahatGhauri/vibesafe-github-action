# VibeSafe GitHub Action

Automatically scan your code for security vulnerabilities on every push and pull request — and post results directly as a PR comment.

![VibeSafe](https://img.shields.io/badge/VibeSafe-Security%20Scanner-00D4FF?style=flat-square)

## What it does

- Scans every changed file on push or PR
- Posts a formatted comment on PRs with a score, issue table, and critical issues listed
- **Blocks the merge** if any critical issues are found
- Updates the same comment on each new push (no spam)
- Scores each file 🟢 🟡 🔴

**Example PR comment:**

```
✅ VibeSafe scan passed

| File         | Score     | Critical | Warnings |
|--------------|-----------|----------|----------|
| `api/auth.js`| 🟢 88/100 | 0        | 1        |
```

## Setup (2 steps)

### Step 1 — Add the workflow file

Copy `.github/workflows/vibesafe-scan.yml` from this repo into your project, or create it manually with the contents below.

### Step 2 — Add your API key as a GitHub secret

1. Go to your repo → **Settings** → **Secrets and variables** → **Actions**
2. Click **New repository secret**
3. Name: `VIBESAFE_API_KEY`
4. Value: your VibeSafe API key (get one at [vibesafe.info](https://vibesafe.info))
5. Click **Add secret**

That's it. Push any code change and VibeSafe will scan it automatically.

## Supported languages

| Language | Extensions |
|----------|------------|
| JavaScript | `.js` `.jsx` |
| TypeScript | `.ts` `.tsx` |
| Python | `.py` |
| Java | `.java` |
| C# / .NET | `.cs` |

## Behaviour

| Event | What happens |
|-------|-------------|
| Push to `main`/`master` | Scans changed files, fails build on critical issues |
| Pull request | Scans changed files, posts PR comment, fails build on critical issues |
| No scannable files changed | Skips silently |

## Get your API key

Sign up at [vibesafe.info](https://vibesafe.info) — free tier includes 3 scans/month. Pro gives unlimited scans.

## Links

- [vibesafe.info](https://vibesafe.info)
- [Documentation](https://vibesafe.info)
- [Report an issue](https://github.com/SabahatGhauri/vibesafe-github-action/issues)
