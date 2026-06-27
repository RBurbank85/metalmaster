# Publishing to a New GitHub Account

Use this checklist when pushing MetalMaster to a fresh GitHub organization or user account.

## Before you push

1. **Secrets** — Confirm no `.env`, `.env.local`, or API keys are committed (they are gitignored; double-check with `git status`).
2. **Submodules** — This repo includes optional submodules:
   - `docs/alphatab` — alphaTab documentation site
   - `vexflow` — notation library

   After clone, run:
   ```bash
   git submodule update --init --recursive
   ```

3. **Replace placeholder** — Update `RBurbank85` in `README.md` with your new GitHub username or org.

## Create the remote repository

On GitHub (new account):

1. Create a new repository named `metalmaster` (empty — no README, no .gitignore).
2. Copy the HTTPS or SSH URL.

## Push from this machine

If this repo already has a clean `main` branch with no old remote:

```bash
cd metalmaster
git remote add origin https://github.com/RBurbank85/metalmaster.git
git push -u origin main
```

If you need a **fresh history** (no link to the old `admin658` repo):

```bash
cd metalmaster
git checkout --orphan main-clean
git add -A
git commit -m "Initial commit: MetalMaster monorepo"
git branch -M main
git remote remove origin   # only if old remote exists
git remote add origin https://github.com/RBurbank85/metalmaster.git
git push -u origin main
```

## After push — GitHub configuration

| Setting | Recommendation |
|---------|------------------|
| **Actions secrets** | Add `EXPO_TOKEN` only if you want mobile CI builds |
| **Branch protection** | Enable on `main` once collaborators join |
| **Deploy** | Connect Netlify/Vercel to the new repo; set env vars in the host dashboard (not in git) |

## CI

Root workflow: `.github/workflows/ci.yml` — runs install, typecheck, lint, build, and tests on push/PR.

The upstream alphaTab publish workflows were removed from `apps/alphatab/.github` — they targeted `@coderline/alphatab` on npm/NuGet and are not used by MetalMaster.

## Local dev clutter (optional cleanup)

These folders are safe to keep locally but are not required for the public repo:

- `dev-notes/`
- `.zencoder/`
- `*.code-workspace`

Add them to `.gitignore` if you do not want them in future commits.
