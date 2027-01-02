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

## [2026-12-31] reels | year recap + Agent Skills

- Adicionados `claude_now_year_recap.mp4` (Reflect, intervalo "Past year") e `claude_now_agent_skills.mp4` (addyosmani/agent-skills).
- > ⚠️ loudnorm linear com alvo I=-13.2/TP=-0.3 dá ~-14.5 LUFS reais (os silêncios entre falas baixam a média).

## [2027-01-02] reels | January deadlines + Matt Pocock skills

- Adicionados `claude_now_january_deadlines.mp4` e `claude_now_mattpocock_skills.mp4` (raw URLs devolvem 200).
- > ⚠️ loudnorm linear com alvo I=-12.0/TP=-0.5 deu -14.5/-14.6 LUFS reais; com -13.2 ficou em -15.1.
- > ⚠️ O Kokoro corre devagar com outro render em paralelo: gerar as vozes de cada reel em segundo plano (o limite de 2 min do shell corta a geração).
