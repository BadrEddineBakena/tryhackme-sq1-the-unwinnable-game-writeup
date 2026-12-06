# SQ1 — The Unwinnable Game (Cypher Creek) — TryHackMe write-up

A first-person **TryHackMe Advent of Cyber 2026 Side Quest 1** write-up covering the full chain behind the Yeti's Ransom Portal in Cypher Creek: beating a client-side HMAC scoreboard, OS command injection, SSH key persistence, enumeration, cracking a deterministic password, and privilege escalation to root.

**Author:** Badr Eddine BAKENA (`Pedr0X`)
**Website:** https://badreddinebakena.github.io/tryhackme-sq1-the-unwinnable-game-writeup/

The five `THM{…}` flag values are intentionally withheld; screenshots that exposed a flag or the operator password are permanently redacted.

## Build locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
zensical build --clean                 # output in ./site
python3 -m http.server -d site 8000    # preview at http://127.0.0.1:8000/
```

## Publish

Push to `master` and set **Settings → Pages → Source** to **GitHub Actions**. The workflow in `.github/workflows/docs.yml` builds and deploys the Zensical site. Indexing is handled by the generated `sitemap.xml` (via `site_url` in `zensical.toml`) and `docs/robots.txt`.
