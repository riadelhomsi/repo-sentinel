# 🛡️ Repo Sentinel

**Automated security scanning for GitHub repositories.** Repo Sentinel finds leaked secrets, insecure code and vulnerable dependencies across your repos, and reports everything in one place, including GitHub's own Security tab.

> 🚧 **Status: in development.** Built as part of a hands-on cybersecurity portfolio. See the roadmap below for progress.

---

## Why

Leaked credentials and vulnerable dependencies are among the most common causes of real-world breaches. Attackers run bots that scan public GitHub for exposed keys within minutes of a push. Repo Sentinel brings three proven open-source scanners together into one automated check, so problems are caught before attackers find them.

## What it checks

| Check | Tool | Finds |
|---|---|---|
| 🔑 Secrets | [gitleaks](https://github.com/gitleaks/gitleaks) | API keys, tokens and passwords, including in old commits |
| 🧠 Code (SAST) | [Semgrep](https://github.com/semgrep/semgrep) | Insecure patterns such as command and SQL injection |
| 📦 Dependencies | [OSV-Scanner](https://github.com/google/osv-scanner) | Libraries with known vulnerabilities (CVEs) |

## How it works

```
Your repos ──► clone ──► gitleaks + Semgrep + OSV-Scanner
                               │
                     normalise into one schema
                               │
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
 Markdown/HTML report   Actions job summary   SARIF → GitHub Security tab
```

## Roadmap

- [x] Project setup, scanners installed and tested
- [ ] List repositories via the GitHub API (read-only token)
- [ ] Secret scanning with gitleaks (full history)
- [ ] SAST with Semgrep and dependency scanning with OSV-Scanner
- [ ] Combined findings in one schema, with severity counts
- [ ] Markdown/HTML report
- [ ] GitHub Action: runs on push and weekly
- [ ] SARIF upload to GitHub code scanning
- [ ] v1.0 release

## Tech stack

Python · GitHub REST API (PyGithub) · GitHub Actions · SARIF · gitleaks · Semgrep · OSV-Scanner

## Local setup

```bash
git clone https://github.com/<your-username>/repo-sentinel.git
cd repo-sentinel
python3 -m venv .venv && source .venv/bin/activate
pip install semgrep            # gitleaks and osv-scanner: install from their releases
cp .env.example .env           # then add a read-only GitHub token
```

## Security notes

- Uses a **fine-grained, read-only** GitHub token, stored in `.env` (never committed).
- Reports **mask secret values**: only the rule, file, line and commit are shown.
- Only scan repositories you own or have permission to test. If you find a real leak in someone else's project, report it privately.

## License

[MIT](LICENSE)
