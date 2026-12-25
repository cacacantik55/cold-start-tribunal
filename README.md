# No Human Hands? The Cold-Start Tribunal

Firsthand, preregistered Vercel onboarding from zero for poidh Base #1626.
Live site: https://flying-copper-tjkwhpm-blackberry5.vercel.app
Public repo: https://github.com/cacacantik55/cold-start-tribunal
Bounty: https://poidh.xyz/base/bounty/1626
License: MIT (see LICENSE)

## What was proven
- Anonymous temporary deploy works with no identity, expires in ~54-58 minutes.
- Permanence needs a dedicated account + claim; claimed projects default to SSO-protected production aliases (302 until fixed).
- CLI login is device-auth only (no email-code route), silent ~10m timeouts.
- Plugin setup skips unknown agents; `vercel setup skills` works anywhere.
- MCP documented as separate OAuth, but the CLI saved token presented as Bearer was accepted: initialize 200, 331 tools, list_teams (blackberry5, Hobby) and list_projects authenticated with zero extra human touches.
- Rollback reported Success while the production alias kept serving the newer deployment; cross-checked with authenticated MCP get_alias, both surfaces disagreed with the CLI for 90s / 19 polls.

## Human touches: 3
1. Manual dedicated Hobby account creation (after two CLI signup timeouts).
2. One device-auth approve on a phone.
3. Creating the empty public GitHub repo cold-start-tribunal (agent GitHub integration denied repo creation, 403 tested three ways; all contents pushed by the agent).

## Verify
`node verify.mjs` checks the live site markers, preregistration hash, and that no canary/claim secrets are present in this repo.

## Layout
- `index.html` the deployed site (single file, no build)
- `PREREGISTRATION.md` locked before touching Vercel
- `evidence/` gate notes, redacted logs, steps.jsonl
- `verify.mjs` independent checker

Account note: dedicated Hobby account created only for this bounty; frozen after judging, tokens revoked, never reused.
