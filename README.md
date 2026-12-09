# claude-skills

Backup of the agent skills installed on my machine (156 skills, snapshot 2026-12-09).

Sources merged into `skills/`:

- `~/.claude/skills` (symlinks into `~/.agents/skills` stored as real files)
- `~/.agents/skills` (`skill-lock.json` records where those were installed from)
- `~/.codex/skills`

Most of these are third-party skills and remain under their original authors' licenses.

## Restore

```sh
cp -R skills/* ~/.claude/skills/
```

## Third-party sources

| Skills | Source | License |
|---|---|---|
| `open-code-review`, `open-code-review-delegate` (need the `ocr` CLI: `npm i -g @alibaba-group/open-code-review`) | alibaba/open-code-review @ 9bfa726 | Apache-2.0 |
| `agentic-actions-auditor`, `audit-context-building`, `c-review`, `codeql`, `constant-time-analysis`, `cvss-scoring`, `patching-bugs`, `post-patch-validation`, `rust-review`, `semgrep-rule-creator`, `semgrep-rule-variant-creator`, `spec-to-code-compliance`, `supply-chain-risk-auditor`, `vulnerability-triage-brocards`, `zeroize-audit` | trailofbits/skills @ 149d7b2 | CC BY-SA 4.0 |
| `sentry-security-review` (upstream name `security-review`, renamed to avoid the Claude Code built-in), `gha-security-review`, `django-access-review`, `secret-serialization`, `security-model`, `skill-scanner`, `find-bugs` | getsentry/skills @ a582c51 | Apache-2.0 |
| `security-audit` | cloudflare/security-audit-skill @ c1c8a8c | MIT |

## Skills

- .system
- afk
- agentic-actions-auditor
- amc-run-auto-calibration
- animate
- animate-expo
- animation-performance
- animation-vocabulary
- anti-ui-slop
- apple-design
- ask-emil
- ask-matt
- ask-sonner
- audit-context-building
- banner-design
- better-accessibility
- better-colors
- better-interface
- better-layout
- better-typography
- better-ui
- better-writing
- brand
- break
- break-ui
- build-design
- c-review
- choreograph
- claude-handoff
- code-review
- codebase-design
- codeql
- constant-time-analysis
- cvss-scoring
- deepstream-audit-config
- deepstream-build-compute-stack
- deepstream-dev
- deepstream-eval-and-finetune
- deepstream-generate-config
- deepstream-generate-pipeline
- deepstream-import-vision-model
- deepstream-inspect-rtsp
- deepstream-inspect-stack
- deepstream-profile-pipeline
- deepstream-run-mv3dt
- deepstream-setup-on-wsl
- deepstream-sop
- design
- design-system
- design-taste-frontend
- diagnosing-bugs
- differential-review
- django-access-review
- domain-modeling
- emil-design-eng
- explain-interface
- find-animation-opportunities
- find-bugs
- find-skills
- fix-layout-shift
- flutter-m3-expressive
- fp-check
- frontend-design
- game-engine
- generate2dsprite
- gestures
- gha-security-review
- git-guardrails-claude-code
- golang-security
- grill-me
- grill-with-docs
- grilling
- hallmark
- handoff
- impeccable
- implement
- implement-spec
- improve-animations
- improve-codebase-architecture
- inference-builder
- interface-review
- karpathy-guidelines
- learn-taste
- logo-design
- loop-me
- make-interfaces-feel-better
- marketing
- material-3
- migrate-to-shoehorn
- mobile-native
- oil-ui
- omc-reference
- open-code-review
- open-code-review-delegate
- owasp-security
- patching-bugs
- pick-ui-library
- post-patch-validation
- prototype
- remove-animations
- research
- resolving-merge-conflicts
- retro
- review-animations
- rtvi-cv-customize-model
- rtvi-cv-scaffold-vss-service
- rtvi-vlm-customize-model
- rust-review
- sarif-parsing
- scaffold-exercises
- scrutinize
- secret-serialization
- security-audit
- security-model
- semgrep
- semgrep-rule-creator
- semgrep-rule-variant-creator
- sentry-security-review
- setup-matt-pocock-skills
- setup-pre-commit
- setup-ts-deep-modules
- sharp-edges
- skill-scanner
- slides
- spec-to-code-compliance
- stageshow
- state-machine
- supply-chain-risk-auditor
- synced
- tdd
- teach
- teardown
- thinkui
- thinkui-anti-slop
- to-questionnaire
- to-spec
- to-tickets
- transitions-dev
- transitions-polish
- transitions-ui-generation
- triage
- ui-styling
- ui-ux-pro-max
- variant
- variant-analysis
- vulnerability-triage-brocards
- wait-what
- wayfinder
- web-design-guidelines
- wizard
- write-swift
- writing-beats
- writing-for-agents
- writing-fragments
- writing-shape
- zeroize-audit
