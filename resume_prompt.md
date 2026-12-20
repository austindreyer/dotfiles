# Resume prompt (updated 2026-12-20)

## Goal
Finish the dotfiles/Claude tooling setup, then move on to home network security, Nora's phone, and the home secret manager.

## Current state
- Done: personal marketplace `austindreyer/claude-marketplace` (private, local clone `~/claude-marketplace`), name `austin-plugins`. Default branch is `main`; Claude reads from it, so changes must be promoted dev to main to take effect.
- Plugins in it: `superpowers` (pinned to `22f0b463e7a5e579904dd6211a520321035526f7`, v7.0.2) and `adversarial-reviewer` (single skill vendored from alirezarezvani/claude-skills at `ea7b5ab8da93bbba8880152d9ccb8c9979f12252`, v2.9.0, MIT; upstream only ships it inside a 32-skill plugin with a hook). Both installed and enabled in `claude/settings.json`.
- Done: dotfiles PRs #1 and #2 merged into `dev`. `dev-container` renamed to `dev` everywhere; `origin/dev-container` deleted. Model default is sonnet.
- Done: `thinking-red-team` vendored (tjboudreaux/cc-thinking-skills at `7b8fece345dfaa11773be7152ccd194589cb5437`, v1.0.0, MIT), installed and enabled. Promoted to marketplace `main`.
- Done: quota status line wrapper split out of tracked settings (dotfiles PR #4). `CLAUDE_SETTINGS_FILE` now points at untracked `~/.config/herdr-agent-quota/claude-settings.json`; a `claude()` function in `~/.zshrc` adds `--settings` for it. Verified: quota shows in the herdr agents panel. Backups of the pre-split files are in the session scratchpad (may be cleared).
- Local branch: dotfiles `dev` (up to date after PR #5 merge). All merged feature/chore branches deleted in both repos.
- Homelab repo is also on `dev` now (renamed 2026-11-27); it is a separate project at `~/Documents/projects/homelab`, edit only with explicit permission.
- Done: herdr quota rows, kitty splits and icon font, nvim terminal and markdown config committed in four groups (dotfiles PR #5). Working tree is clean; `resume_prompt.md` is now tracked in the repo.

## Next steps (in order)
1. Optional: search for Home Assistant skills. `thinking-red-team` is installed (user-invoked; authorized security review, exploit-path-or-drop rule) and ready for the network review.
2. Home network security and recovery work lives in the homelab project; read `~/Documents/projects/homelab/resume_prompt.md` (rewritten 2026-12-20) first. Done there since 2026-12-09: ISSUES #90 (Alertmanager loopback) is resolved, pinned images, Docker engine updates, Terraform and Ansible archived, off-site bundle script, Omada exporter fork. Planned for 2026-12-21: the homelab `dev` to `main` PR (so Dependabot's first run is Monday 06:00 Central), TrueNAS snapshots, the DR runbook rewrite plus a rehearsed restore, and a final check. Still unchecked in this file: WireGuard peer scoping, MQTT topic ACLs (see homelab ISSUES #91 and #15).
   - Context lives in the homelab project (its `resume_prompt.md`, `docs/network.md`, `ISSUES.md`, memory); do not re-ask for setup details. No cloud services rule applies (exceptions: Cloudflare for Jellyfin, Ente Auth sync). Editing the homelab repo needs the user's explicit permission; they gave it for #90.
3. Nora's phone (homelab resume next-step 2 and the "Nora's phone setup" paragraph): WireGuard via a spare peer (10.13.13.3) with on-demand off for all five home SSIDs, plus a non-admin HA login and Companion app (internal URL `http://192.168.2.6:8123`, SSIDs `busted` and `busted5g`). Instructions were given 2026-11-09, completion not confirmed, paused 2026-11-12. Verify handshake from the `network` LXC (104), delete `services/network/peer2-qr.png` (private key) after scanning. Check peer numbering: the homelab notes call peer2 both the user's computer (#31) and the spare used for Nora.
4. Finalize the home secret manager = Vaultwarden on LXC 106 (`vault.sphodros.com`), `ISSUES.md` #84 in the homelab repo. Built, backing up nightly with verified NAS pull, restore tested. Remaining: imports (Apple Passwords, LastPass), Nora's account, Household collection, weekly vzdump, stale-backup alert, off-site rotated USB with encrypted export, emergency kit, Terraform, then SOPS + age phase 2.

## Key decisions
- Own marketplace. Third-party plugins pinned by full `sha`; exception: a single skill that upstream only ships inside a larger plugin may be vendored under `plugins/<name>/` unmodified with LICENSE and upstream commit recorded.
- Model default is sonnet, never opus.
- Branches: work from `dev`; feature/fix/chore branches off `dev`; PRs to `dev`; promote to `main` only when asked. When the user explicitly asks, I create and merge PRs.
- Checking out `dev` with uncommitted files can fail; use `git fetch origin dev:dev` then checkout.
- herdr defaults: prefix `ctrl+b`; split right `v`, split down `-`, close pane `x`, new tab `c`, close tab `shift+x`, `?` lists bindings.

## Open questions
- Make the marketplace repo public if private updates ever fail?
- Design decision before handing Nora a key: scope her WireGuard peer to Home Assistant only (per-peer FORWARD rules on LXC 104) or accept full-LAN like the other peers?

## File map
- `claude/settings.json`: tracked Claude settings (plugins, model, plain ccstatusline status line)
- `claude/CLAUDE.md`: global instructions
- `readme.md`: new-machine setup steps (step 2 shell env incl. `claude()` function, step 5 quota via untracked settings file, step 6 plugins)
- `herdr/config.toml`: herdr config incl. quota sidebar rows and custom keys
- `~/claude-marketplace/.claude-plugin/marketplace.json`: the marketplace
- `~/claude-marketplace/plugins/{adversarial-reviewer,thinking-red-team}/`: vendored skills plus LICENSE and provenance README
- `~/claude-marketplace/plan/marketplace-setup.md`: the plan
