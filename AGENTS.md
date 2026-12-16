# Desktop-Tooling org overlay

Shared rules and Cursor skills live in **dev-centr/agent-rules**. This repo is the org overlay only - it does not vendor a snapshot.

When assembling context for this org's repos, resolve:

- `AGENT_RULES_PATH` = `$CODE_ROOT/github.com/dev-centr/agent-rules`
- Org overlay = this `AGENTS.md`
- `ORG` = `Desktop-Tooling`
- Site = `https://desktop-tooling.github.io` (SolidStart static, GitHub Pages, no Cloudflare)
- Docs hub = `https://desktop-tooling.github.io/docs/` (Antora + Valentus v2)

This org owns OS-level desktop utilities (Explorer, shell extensions, theming, launchers, windowing). It does not own shells (`openshellorg`), HCI research (`HCI-Nerdz`), or developer-machine tooling (`dev-centr`).

Shared changes: PR `dev-centr/agent-rules`. Org-only: commit here.

## Distribution & installers

- This org belongs to the owned **org-umbrella** (`general/org-umbrella.md` in `dev-centr/agent-rules`) and adopts the house defaults in `general/creator.md`: build app installers with **Ibex** (`dev-centr/ibex-install-builder`, `installer.kdl`) rather than hand-written bespoke installer scripts.
- Shippable desktop apps and CLIs automatically configure **both** **WinGet** (`vedantmgoyal9/winget-releaser@v2` + initial `microsoft/winget-pkgs` PR via `gh`) and **Homebrew** (`Desktop-Tooling/homebrew-tap` `Formula/*.rb` updated in CI from `SHA256SUMS`); requesting either auto-includes the other (`general/winget-submission.md`).

## Docs template

- `DOCS_TEMPLATE`: https://github.com/dev-centr/agent-rules/blob/main/templates/docs-default.md
- Clone path: `templates/docs-default.md` inside `dev-centr/agent-rules` (workspace-relative `dev-centr/agent-rules/templates/docs-default.md` when the hive root is the workspace).
- This org uses the suggested default. Replace the URL to choose a different template. Do not paste the template body here.
- When you apply this template, or when someone asks what this org's docs rules are, link the template file in chat (workspace-relative markdown link when the canonical clone is in the workspace; otherwise the URL above).
