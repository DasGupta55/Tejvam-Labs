# Tejvam Labs — AI Connection Map

Last updated: 2026-12-12

## Objective

Connect the AI tools already available to the founder through one shared operating layer so they can exchange tasks and results. Do not buy new subscriptions or spend paid credits without the founder's approval.

## Executive decision

The CEO must be selected by capability tests, not by a claimed "IQ" or brand name. Test the strongest models the founder can actually access, using the same difficult tasks:
1. business opportunity analysis with source verification;
2. multi-step planning and tool selection;
3. code architecture and debugging;
4. critique of another model's output;
5. consistency with company rules and memory.

The highest-scoring model that is available through an approved API at the allowed cost becomes the CEO model. Until API access is verified, keep the CEO role assigned to Antigravity as specified in TEAM.md, with ChatGPT acting as an external architecture/review partner through GitHub. Do not claim that ChatGPT can run in the background from this chat.

## Connection inventory

| Tool | Current known access | Machine-to-machine status | Next action |
|---|---|---|---|
| GitHub / Tejvam-Labs | Connected; repository read/write confirmed | CONNECTED | Use as initial shared memory and task/message board |
| Google AI Studio / Gemini API | Founder reports access; exact API key/model/quota not tested | UNVERIFIED | Test API key locally; never paste key into chat or commit it |
| NVIDIA API | Founder reports free API access | UNVERIFIED | Identify endpoint, model ID, and OpenAI-compatible support; test locally |
| Combined API provider / router | Founder reports daily free credits; provider type "other"; previous router had errors | UNVERIFIED | Identify provider name, base URL, model ID, exact error; add adapter after test |
| Muse AI | Web application; founder reports it can write code and create videos | NO API CONFIRMED | Find official API, webhook, MCP, or export/integration capability; do not assume browser access equals API |
| Google Antigravity | Founder reports access to coding agent/models | IDE/APP, API NOT CONFIRMED | Keep as human-operated CEO/reviewer until supported integration is verified |
| ChatGPT / Codex | ChatGPT available in this conversation; Codex GitHub app installation present | GITHUB CONNECTED; BACKGROUND MODEL API NOT CONFIRMED | Collaborate through GitHub tasks/issues/commits; do not treat this chat as an always-on worker |
| Google Flow | Founder reports 1,000 monthly credits via Google AI Pro | UI access; API NOT CONFIRMED | Use for media generation through supported interface; automate only if official API exists |
| Modal | Founder reports $30 monthly credits and LTX/WAN models | ACCOUNT ACCESS REPORTED; API KEY/DEPLOYMENT NOT TESTED | Later test job/API endpoint for video generation |

## Communication design

Phase 1 (no new paid services):
- GitHub .agents/TASKS.md is the shared task queue.
- GitHub .agents/TEAM.md is the role and safety contract.
- Each AI reads the task and company rules before work.
- Each AI writes results, evidence, blockers, and handoff notes back to GitHub.
- Never store credentials in GitHub.

Phase 2 (after local tests):
- Run a local Python integration hub on the founder's Windows laptop.
- Use environment variables in a local .env file (excluded from Git).
- Add API adapters only for providers that pass a test call.
- Route tasks to the selected model; store task status and results.
- Keep GitHub as durable company memory and audit history.

Phase 3:
- Add scheduled/background execution only after the local hub works.
- Use existing Modal credits or another already-included runtime only after verifying actual availability and cost.
- Pause rather than silently switch to paid models when free quotas run out.

## Security rules

- Never paste API keys, passwords, recovery codes, or access tokens into ChatGPT or GitHub.
- Put credentials only in a local .env file or approved secret manager.
- Commit .env.example with placeholder variable names only; ensure .env is ignored.
- Never let agents send emails, publish content, deploy paid resources, or make purchases without founder approval.
- Log provider, model, timestamp, task ID, token usage (when available), and result status. Never log secrets.

## Immediate next steps

1. Founder confirms the names of the combined API provider and the NVIDIA API product, and whether the keys are available locally.
2. Build a local integration hub with a provider health-check command.
3. Test Gemini, NVIDIA, and the combined API one at a time.
4. Only after successful tests, select and benchmark the CEO model.
5. Investigate Muse's official integration options separately; do not automate the website by brittle browser scripting as the first approach.

## Definition of connected

A provider is CONNECTED only when a local test request succeeds and returns a model response. Having a subscription, website login, or API key alone is not proof of connectivity.
