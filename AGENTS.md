# AGENTS.md

## Repository instructions

1. Read `app.yml`, [the adoption and handoff notes](docs/GHOBS.md), and [the browser route and access policy](docs/PUBLIC_API.md) before modifying the Worker.
2. The [repo Issues](https://github.com/Honey-House/Halo-PSA-Client-Mapper-in-Cloudflare-Workers/issues) list is the authoritative tracker for public-safe work. Use its repository-qualified issue number, and keep the active item and [handoff](docs/GHOBS.md#handoff) there. Follow [SECURITY.md](SECURITY.md) for sensitive reports; do not open a public issue or mention any private case.
3. Resume the GHOBS rollout from [docs/GHOBS.md](docs/GHOBS.md). For other unfinished work, the relevant issue or draft PR is the current handoff: record the repo/branch/commit or shared patch, owner, last verified result, blockers and next step. Check who is active and whether the remote branch moved before resuming.
4. Run `node --test tests/worker-smoke.test.mjs` locally. The smoke test needs Node 22.18+ and uses no external services.
5. This Worker has browser transport routes, not a supported integration API. Do not add public OpenAPI, Swagger or MCP endpoints to satisfy the standard. Preserve Cloudflare Access and the disabled `workers.dev` and preview URLs. Adoption itself does not authorize a deployment or access change.

<!-- GHOBS:BEGIN v0.2.0 -->
## Good Heart Open Build Standard (GHOBS)

A reference for best practices, not a gate. Nothing checks it, and nothing syncs it. The rules are one short page each: https://github.com/Good-Heart-Tech/Good-Heart-Open-Build-Standard (`llms.txt` lists them; private repo, usually also cloned next to this one). Before you build or change something a rule covers, read that rule. Follow it unless there is a good reason not to, and say so when you don't. This repo's own notes always win. If you can't open the standard, continue with the lines below.

Always:
- Never commit secrets, databases or client data (SEC-001).
- Ask for the least access that works: API permissions, tokens, roles and workflows (SEC-002).
- Admin and internal pages sit behind Cloudflare Access, on every hostname that reaches them (SEC-003).
- Public forms have a captcha that the server verifies (SEC-005).

Usually:
- Where one sign-in method is enough, use Cloudflare instant authentication with Entra. People already signed in to Microsoft skip the extra login screen, with the same policy and MFA (SEC-003).
- Keep the code simple, so a future volunteer or AI can update it (SIM-001). Build the API first when a UI and an API share work (API-001).
- Follow the brand of the organization the app is built for, named in `app.yml` if there is one (UI-003).
- Use made-up names in examples, and update the docs in the same change.
<!-- GHOBS:END -->
