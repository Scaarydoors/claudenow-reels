# Work log

Append-only. Newest entries at the bottom.

---

## [2026-12-28] setup | docs/ wiki scaffolded

- Categories: concepts - architecture - subsystems - decisions - reference - operations - history
- Baseline commit: `259fa0c`
- Created: `docs/{CLAUDE,index,log}.md`, `raw/`, 4 `.claude/commands/docs-*`,
  and `.claude/scripts/docs-lint.py`

- Começado em modo grow: uma página, `operations/alojar-reels.md`, escrita a partir do fluxo de publicação usado hoje (README.md + link raw).

## [2026-12-30] reels | two-step codes + Impeccable

- Adicionados `claude_now_two_step_codes.mp4` e `claude_now_impeccable.mp4` (raw URLs devolvem 200).
- > ⚠️ `loudnorm` numa só passagem deu -16.2 LUFS; com duas passagens (`linear=true`, TP=-1) ficou em -14.4/-14.6.
- > ⚠️ YouTube no Buffer Free só aceita `schedulingType: notification` ("Notify Me").
