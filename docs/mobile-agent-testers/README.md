# AI agent testing for Chorevo

Vendored from [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) (MIT, see `LICENSE`).
Each persona is a Claude Code agent driving its own Android emulator on a GitHub Actions runner.
It uses the app like a new user and writes a bug report with screenshots.

Chorevo defaults are set in `.github/workflows/agent-testers.yml`: app at repo root,
`app_id=com.example.chorevo`, Android only (`ios_personas=none`).

## One-time setup (on your machine)

`results_public.pem` is deliberately not committed: reports are encrypted to *your* key.

```bash
./setup.sh      # needs gh + openssl; creates the key pair, ARTIFACT_PASSPHRASE and your Claude token secret
git add results_public.pem && git commit -m "Add results public key" && git push
```

## Run

```bash
gh workflow run agent-testers.yml -f android_personas=anna,malik
bash scripts/collect.sh <run id>    # decrypts reports to runs/<id>/SUMMARY.md
```

Chorevo feature run (auth, feed, practice, upload, profile): `-f brief=briefs/chorevo.md`. Reproduce a bug: `-f bug_report="steps..."`.
All inputs: `configuration.md`.

## Notes

- iOS is off by default: Chorevo's `iosApp` is generated from `project.yml` (XcodeGen), which the auto-build may not handle. Try `-f ios_personas=clara` and set `ios_build`/`ios_app_path` if it fails.
- Chorevo uses Firebase; agents hit the real backend configured in `app/google-services.json`. Point the build at a test project if you don't want test data in production.
- Cost is roughly $0.15 to $0.55 per phone in model usage.
- Workflows only run once on the default branch (or via `gh workflow run --ref <branch>` once the file exists there).
