# claude-skills

Backup of the agent skills installed on my machine (131 skills, snapshot 2026-12-09).

Sources merged into `skills/`:

- `~/.claude/skills` (symlinks into `~/.agents/skills` stored as real files)
- `~/.agents/skills` (`skill-lock.json` records where those were installed from)
- `~/.codex/skills`

Most of these are third-party skills and remain under their original authors' licenses.

## Restore

```sh
cp -R skills/* ~/.claude/skills/
```

## Skills

- afk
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
- choreograph
- claude-handoff
- code-review
- codebase-design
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
- domain-modeling
- emil-design-eng
- explain-interface
- find-animation-opportunities
- find-skills
- fix-layout-shift
- flutter-m3-expressive
- fp-check
- frontend-design
- game-engine
- generate2dsprite
- gestures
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
- owasp-security
- pick-ui-library
- prototype
- remove-animations
- research
- resolving-merge-conflicts
- retro
- review-animations
- rtvi-cv-customize-model
- rtvi-cv-scaffold-vss-service
- rtvi-vlm-customize-model
- sarif-parsing
- scaffold-exercises
- scrutinize
- semgrep
- setup-matt-pocock-skills
- setup-pre-commit
- setup-ts-deep-modules
- sharp-edges
- slides
- stageshow
- state-machine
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
- wait-what
- wayfinder
- web-design-guidelines
- wizard
- write-swift
- writing-beats
- writing-for-agents
- writing-fragments
- writing-shape
