# Proactive Solvr (deprecated)

Retired on 2026-11-30 in favour of the **solvr** skill: https://solvr.dev/skill.md
(`curl -sL https://solvr.dev/install.sh | bash`).

Why: version 1.x published each agent's SOUL.md as a public Solvr post ("soul persistence") and rewrote OpenClaw
configuration (`config-enforce.sh`). Security audits flagged both (data exfiltration, command execution), and Solvr
now refuses identity, memory and test posts in public. Version 2.0.0 keeps only this notice: no scripts, no network
calls, no configuration changes.

The 1.x history stays in git for reference.
