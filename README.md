# Agent Skill Marketplace

The **Personal** marketplace contains two independently installable plugins: **Portable Agent Skills** and **External Agents** for Chat, Work, and Codex. **Portable Agent Skills** includes [skill-authoring](#skill-authoring), three writing skills, imozuru research, optional formatting, and UI audits without an MCP dependency. Install or select the plugin, then describe the task; the host uses the request intent and skill descriptions to choose the appropriate skill. ChatGPT may show only the plugin in its picker, so individual skill entries are not guaranteed. GitHub is the source of truth; installed plugins are snapshots that need refreshing after updates.

**External Agents** adds `ask-claude`, `design-review`, `x-research`, and `ask-external-agent`. They share one authenticated MCP tool, `call_external_agent`, with registry-controlled routing, selection and privacy. Its separate local service requires setup; installing the plugin does not start or deploy the backend. See [setup and architecture](docs/external-agents.md) and [verification status](docs/external-agents-verification.md). Paid calls are disabled by default.

## Contents

- `.agents/plugins/marketplace.json`: the Personal marketplace catalog.
- `plugins/external-agents/`: the separate External Agents portable package and thin workflow skills.
- `services/external-agents/`: the gateway, registry, provider adapters, mock tests and local setup CLI.
- `plugins/portable-agent-skills/plugin.json`: the portable plugin manifest.
- `plugins/portable-agent-skills/.codex-plugin/plugin.json`: the Codex compatibility manifest and plugin display name.
- `plugins/portable-agent-skills/skills/skill-authoring/`: the skill creation and evaluation guide, comparison template, sources, and its own MIT license.
- `plugins/portable-agent-skills/skills/humanizer/SKILL.md`: the Humanizer routing wrapper; `upstream.md` preserves the original instructions.
- `plugins/portable-agent-skills/skills/natural-japanese/`: the Natural Japanese skill and its required support files.
- `plugins/portable-agent-skills/LICENSE`: the Humanizer upstream MIT license.
- `plugins/portable-agent-skills/skills/natural-japanese/LICENSE`: the Natural Japanese upstream MIT license.

## Humanizer source

The instructions in `skills/humanizer/upstream.md` are an unchanged copy of [`blader/humanizer` v3.0.0](https://github.com/blader/humanizer/tree/v3.0.0), commit `9862685f575c65a8247f90369951df1b3416e3d6`. Copyright © 2025 Siqi Chen. The MIT license is included beside the plugin. The upstream skill is self-contained, so it needs no references or scripts at runtime.

For a future Humanizer update, review the new upstream version and license, replace the skill and license, update the plugin manifests, validate, then commit and push this repository.

## Natural Japanese source

The instructions in `skills/natural-japanese/upstream.md` and its support files are unchanged copies from [`coji/natural-japanese` v1.5.0](https://github.com/coji/natural-japanese/tree/v1.5.0/skills/natural-japanese), commit `21e632661a910bf97289c501089ad11eb8b4d85f`. Copyright © 2026 coji; its MIT license is included with the skill. The package includes the referenced materials, style template, and runtime scripts used by the skill. Development-only calibration and fixtures are excluded.

In Codex and other hosts with script execution and `uv`, Natural Japanese can run `lint.py` and its other mechanical checks; its experimental semantic check is opt-in and may download a model. In ordinary Chat, iOS, or any host without arbitrary script execution, use the included `references/manual-checklist.md` review fallback. Script execution is optional and strengthens quality checks where available. No Natural Japanese-specific MCP server is included.

## Install from GitHub in the desktop Codex environment

1. Add this GitHub repository as a marketplace: `codex plugin marketplace add IsseiMatsuzoe/agent-skill-marketplace --ref main`.
2. Restart the ChatGPT desktop app. Open the Plugins Directory, select the **Personal** marketplace, and install **Portable Agent Skills**.
3. Start a new chat with **Portable Agent Skills** selected and describe the writing task. The host chooses a bundled skill from the request intent and skill descriptions.

After a GitHub update, run `codex plugin marketplace upgrade personal`, refresh or reinstall **Portable Agent Skills**, and start a new chat. An older standalone **Humanizer** plugin, if installed, may appear as a separate picker entry.

## Install in ChatGPT Web

Package the contents of `plugins/portable-agent-skills/` as a ZIP with `plugin.json` at the ZIP root. Upload it to install or update the existing **Portable Agent Skills** plugin in ChatGPT. In a new chat, select the plugin if needed and describe the task; the internal skill is chosen from the request intent and skill descriptions. Individual skills may not appear in the `@` picker.

The ChatGPT upload is a snapshot. Pushing GitHub changes does not update that cloud copy automatically; update the existing plugin with a new archive after each reviewed update. A GitHub marketplace alone does not publish the plugin to the universal directory.

## Writing-skill selection and yomiyasu source

Portable Agent Skills v0.7.0 includes three writing skills. For writing tasks, explicit skill names override these defaults:

| Task | Default skill |
| --- | --- |
| Rewrite existing Japanese prose for readability or remove AI-sounding language | yomiyasu |
| Create a Japanese document from requirements, notes, or a transcript | natural-japanese |
| Diagnose/score Japanese prose without rewriting, or build a writing-style profile | natural-japanese |
| Edit English or other non-Japanese prose | humanizer |

The target text determines the language. Japanese instructions asking to edit English still select Humanizer. Do not translate mixed-language text implicitly. Do not apply multiple writing skills to the same passage automatically. An explicit comparison uses separate copies of the original; sequential processing requires an explicit request.

Each of these three writing skills has a `skills/<name>/SKILL.md` that serves as a thin, local routing and host-compatibility wrapper. The complete upstream instructions are preserved byte-for-byte beside it as `upstream.md`, with the original support-file paths intact. These instructions guide host selection; they are not a deterministic runtime router, and host behavior still needs a smoke test after plugin refresh.

`skills/yomiyasu/` includes the runtime files from [nanaism/yomiyasu](https://github.com/nanaism/yomiyasu), pinned to release v1.0.7, commit `8dc47e2594dc63f3dc37cd2c36eaf549e54b4678`. Its MIT license and `SOURCE.json` record attribution and upstream Git blob hashes. Only the entrypoint instructions, runtime references, linter, diff checker, and license are included; upstream plugin manifests, duplicate skill directories, marketing assets, and development corpora are excluded.

Yomiyasu v1.0.7's Python linter and diff checker use the standard library. When script execution is unavailable, review manually using the bundled instructions; do not report a linter pass or numeric score. Meaning preservation takes precedence over stylistic warnings. No MCP dependency or paid external-agent call is added.

Validate offline with `python scripts/update_portable_skills.py --check`. Build the upload archive with `python scripts/update_portable_skills.py --check --zip dist/portable-agent-skills-v0.7.0.zip`. Only an explicit `--write` imports the pinned upstream files; review the commit and hashes before changing that pin. The ZIP has `plugin.json` at its root. GitHub updates do not refresh an installed ChatGPT snapshot: update the existing Portable Agent Skills plugin with the new ZIP, then start a new chat.

## Optional i-have-adhd formatting

The instruction-only formatting skill comes from [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd), commit `839872f9d1cd634fed642b4589ce7226199cc15f`. Its original instructions are unchanged in `skills/i-have-adhd/upstream.md`; `SOURCE.json` records the Git blob hashes and path mapping. The MIT license credits Ayoub Ghriss (2026).

Invoke `$i-have-adhd` explicitly for a response, or explicitly request a session-wide mode. This does not imply an ADHD diagnosis. The wrapper preserves uncertainty, safety-relevant detail, the user's language and requested artifact format. It does not change the three writing skills' selection. `agents/openai.yaml` sets `allow_implicit_invocation: false`; hosts without this metadata must follow the wrapper's explicit-only description. The upstream's own small evaluation did not pass its release gate, so this packaging makes no quality guarantee.

No upstream plugin hooks, SessionStart scripts, Node runtime, dependencies, accounts, or settings are imported. Check with `python scripts/update_i_have_adhd.py --check`; use its explicit `--write` only to re-import the reviewed files. Then run the bundle check and archive command above. Update the existing Portable Agent Skills cloud plugin with that ZIP, refresh the desktop snapshot, and start a new chat.

## Optional Hallmark UI audit

Hallmark is an explicit-only, read-only UI design audit by default. Invoke `$hallmark` or `hallmark audit` with a target page, source file, URL, or screenshot. Generic design requests do not activate it. Claude remains the design lead; Hallmark supplies evidence and recommendations within the accepted design direction. Design changes require an explicit request.

The complete Markdown skill from [Nutlope/hallmark](https://github.com/Nutlope/hallmark), upstream version 1.1.0 at commit `13ac0ec7e148655948100b6396439e481361d690`, is preserved unchanged: the entrypoint is `upstream.md`, alongside 106 reference files and the MIT license (Hallmark contributors, 2026). `SOURCE.json` records all 108 upstream Git blob hashes and path mappings. Repository-level demo/guide links are recorded as commit-pinned URLs in `SOURCE.json`; those optional site files are not bundled. The thin local wrapper and `agents/openai.yaml` enforce explicit activation, evidence-based severity, Japanese typography checks, and no automatic writes or paid assets/services. Upstream aesthetic heuristics are not objective authorship or AI-quality measurements.

No upstream hooks, runtime dependencies, site files, external fonts, or generated images are included. Audit findings cite observed source locations or screenshot regions; untested viewports and interactions remain unverified. Check all pinned files and local links offline with `python scripts/update_hallmark.py --check`. Its `--write` re-imports only the reviewed, hash-pinned instruction files. Use the bundle ZIP procedure above to update the existing cloud plugin, and the supported Codex marketplace/plugin commands to update the local installed plugin.

## Imozuru research skill

Imozuru is included from https://github.com/MaryCache/imozuru at commit 808407e501bc5a1e596655b0a6d62e1f3b20ba1b, with its MIT license. The skill traces sources and includes Python scripts for retrieval, citation checking, and reports. Script execution, network access, PDF tools and OCR depend on the host; report when scripted checks and reports were not run. GitHub is the source; the cloud plugin is updated separately from the reviewed package.

## Skill authoring

Use [skill-authoring](plugins/portable-agent-skills/skills/skill-authoring/SKILL.md) to create, revise, or evaluate an agent skill. The Japanese guide separates two questions: did the agent select the right skill, and did the skill improve the result? Use the [comparison card](plugins/portable-agent-skills/skills/skill-authoring/templates/check.md) to test intended requests, similar but out-of-scope requests, missing information, and a held-out example.

Example: “Use skill-authoring to revise my caption skill. It invents results for apparatus diagrams. Suggest a minimal change and tests for both diagrams and data plots. Do not edit files.”

The guide works without scripts or MCP. Hermes-specific tools and imozuru are optional. See the [design references](plugins/portable-agent-skills/skills/skill-authoring/references/basis.md) and the [MIT license for this skill](plugins/portable-agent-skills/skills/skill-authoring/LICENSE).
