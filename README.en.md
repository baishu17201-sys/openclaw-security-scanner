# OpenClaw Security Scanner

A bilingual (Chinese + English) security scanner for OpenClaw.

## Goal
Detect common high-risk issues in OpenClaw setups with one command:
- Plaintext API keys / tokens
- Risky skills / suspicious scripts
- Dangerous cron configurations
- Routing / permission overreach
- Public exposure risks
- Unsafe file operations and command execution

## Positioning
- Easy for Chinese users to adopt
- GitHub-friendly, target: 3000 stars
- Start with CLI, then expand to dashboard

## MVP
1. Secrets scan
2. Cron risk scan
3. Workspace path / naming compliance scan
4. Skill directory risk scan
5. Markdown / JSON reports

## Output
- `scan-report.md`
- `scan-report.json`

## Team Roles
- Seventeen: scope / README / acceptance
- zl: security rules
- cx: CLI implementation
- mt: packaging / messaging
- jg: competitor and market research

## Acceptance
- One-command local run
- Detects real risk items
- Actionable readable output
