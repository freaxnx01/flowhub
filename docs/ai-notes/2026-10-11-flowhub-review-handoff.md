# FlowHub routing review 2026-10-11: handoff

**Phase:** the review is finished. What remains is decisions and operator steps, no implementation.
**Branch:** `chore/flowhub-review-2026-10-10` (worktree `.worktrees/check-captures`). Last content commit on `main`: 9f6dfa9.

## Done

- **Run 1** (finished the 2026-10-05 review): 8 ledger entries dated 2026-10-07, PR #145 merged (skill: OTel span check for Orphans), issues #143 and #144.
- **Run 2:** 7 captures reviewed, 6 flagged and resolved. Ledger entries dated 2026-10-11 in `docs/ai-notes/routing-review-ledger.md`.
  - #143 truncation, evidence added.
  - game-rhyflitzer #270 and #271.
  - ideas-lab#6, Vikunja 2271 closed, #140 evidence.
  - Vikunja 2273 (IT Homelab), #141 evidence.
  - #146 inventory rule: Snipe-IT asset → Paperless doc → `Handbuch` link.
  - HH-0006 Ofinto chair (Paperless 173/174, invoice 170) and HH-0007 LAKO doormat (Paperless 175). `verify.sh` 7/7 OK.
- **hlab-inventory skill:** fixed the break_glass SSH key in `verify.sh` and `import-pve-nodes.py`, added the Möbel and Wohntextilien categories.
- **2026-10-12 follow-ups:**
  - Comment on #146: keep only the German pages of multi-language manuals.
  - New issue **#147**: direct share from the Android scanner app (OSS Document Scanner) to FlowHub, as a PWA Web Share Target or like "Vikunja Quicktask". Label `needs-enrichment`. Replaces the open question whether Telegram or mail is safer for sensitive scans.

## Open (needs the operator)

1. **#143 mitigation not live:** `Ai__MaxOutputTokens=1500` was unset on CT 136 (container from 2026-09-29), but the ledger and #143 call it applied. Check `pct exec 136 -- docker inspect flowhub ... | grep MaxOutput`. Then either the operator applies it, or correct the ledger status line and #143.
2. **`pre-commit` failure on `main`:** `.github/workflows/agent.yml` has no trailing newline (from #139). Fix in a small PR, or park it.
3. **#147:** which app does "Quicktask Vikunja" mean? The self-hosted Vikunja manifest has no `share_target`.
4. **Manual steps handed to the operator** (status unknown):
   - Vikunja IT Homelab task for the Authentik passkey.
   - J/Juliska kaufen task for LEGO 31382.
   - Rotate the bot token after #144.
5. **Optional:** clean up the worktree with `/wt:finish`.

## Gotchas

- Read production with SQL piped over stdin: `ssh cirrus-pve "pct exec 136 -- docker exec -i flowhub-postgres psql -U flowhub -d flowhub -P pager=off -A -F '|'"`. It is read-only.
- Never print the Telegram bot token. Filter `url.full` out of `docker logs`.
- `docs/**` may be pushed straight to `main`. Everything else goes through a PR.
