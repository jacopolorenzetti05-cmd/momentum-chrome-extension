# Publication audit: Touch Grass Tab (Momentum Dash replica)

Sanitized record of the pre-publication audit required by the course. No secret values or
personal contact details appear in this file.

| | |
|---|---|
| **Audited** | `main` and all remote branches, 9 commits, 29 tracked files |
| **Tool** | Claude Code, using the course audit prompt, plus manual review by the team |
| **Rounds** | Round 1 found the issues → fixes applied → round 2 re-ran every check |
| **Result** | ✅ No secrets anywhere. The extension needs none and makes zero network requests. All confirmed issues fixed. |

## What was checked

| Check | How |
|---|---|
| Secrets and credentials | Pattern scan of the **full Git history on every branch** for API keys, tokens, JWTs, cloud keys and private-key headers |
| Sensitive files ever committed | List of every path ever tracked, searched for `.env`, `.pem`, `.crx`, keys and databases |
| Personal data | E-mail addresses in file contents and history. What the extension stores about its user. |
| Exclusions | `.gitignore` compared to what Node tooling and Chrome's *Pack extension* produce |
| Permissions | `manifest.json` permissions and host access |
| Dependencies and setup | README install steps followed from a clean clone. `npm run check` and `npm run e2e` run. |
| README | The 7 required sections: purpose, data collection, persistence, interaction, setup, learning, limitations |
| Code security (extra) | `innerHTML` use, message listeners, outbound requests |

## Round 1: findings

### Confirmed issues (action required)

| # | Issue | Location | Fix | Status |
|---|---|---|---|---|
| R1-1 | **`.gitignore` did not exclude extension signing keys.** Chrome's *Pack extension* creates a private key (`.pem`) and a `.crx` next to the folder. Committing that key would let anyone publish updates as us. `.env` and editor folders were not excluded either. | `.gitignore` | Added `*.pem`, `*.crx`, `.env`, `.env.*`, `package-lock.json`, editor/log rules | ✅ Fixed |
| R1-2 | README missing required sections: Data collection, Data persistence, Learning, Limitations and assistance | `README.md` | Rewritten around the 7 required sections. Data collection is marked *Not applicable* with the reason. | ✅ Fixed |
| R1-3 | README links (CI badge, ZIP download) pointed to the teammate's upstream repository instead of this submission repository | `README.md` | Links now point to this repository | ✅ Fixed |
| R1-4 | README check counts were out of date (said 22 static checks; there are 23) | `README.md` | Counts corrected after re-running: 23 static, 47 end-to-end | ✅ Fixed |

### Possible concerns (reviewed)

| # | Concern | Decision |
|---|---|---|
| R1-5 | `boss.js` builds the fake document with `innerHTML` | **Accepted.** Every value comes from hard-coded word lists in the file. No user or network input reaches it, so it can't carry injected markup. User-typed quests are rendered with `textContent`. |
| R1-6 | `background.js` listens for runtime messages | **Accepted.** The manifest has no `externally_connectable`, so only the extension's own pages can send them. Unknown message types are ignored. |
| R1-7 | The user's name and quests are stored | **Accepted.** `chrome.storage.local` only, never transmitted. Settings → Reset clears it. Documented in the README. |
| R1-8 | The end-to-end test isn't in CI | **Accepted.** It needs a browser. It is run locally and documented under Limitations. |

### Checked, no issue found

- **No secret appears anywhere in the history**, and no `.env`, `.pem`, `.crx` or `.zip` was ever committed.
- Permissions are minimal: `storage`, `alarms`, `notifications`. No host permissions, no `tabs`, no content scripts.
- No remote scripts, styles, fonts or network calls (static check AC-12). The e2e run confirms **0 outside requests**.
- Manifest V3's default Content-Security-Policy applies (scripts only from the extension itself).
- CI workflow uses `permissions: contents: read` and no secrets.

## Round 2: re-check after fixes

| Check | Result |
|---|---|
| History secret scan (all patterns, all branches) | 0 matches |
| `git check-ignore` on `key.pem`, `ext.crx`, `.env`, `node_modules/` | All ignored |
| `npm run check` | **23 / 23 pass** |
| `npm run e2e` (real Chromium) | **47 / 47 pass**: all 16 acceptance criteria, 0 outside requests, 0 console errors |
| README | All 7 sections present. Install steps re-tested. |

## Could not verify

- Behaviour in browsers other than Chromium (Edge/Brave should work but weren't tested).
- The real operating-system notification, and how the audio sounds on real speakers.
- GitHub Actions runs on this fork (the workflow is identical to upstream, where it was set up).

*Finding no secrets does not prove the project is safe. It means none of the checks above found one.*
