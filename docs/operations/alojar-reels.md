---
title: Alojar os reels e usar os links raw
type: operation
created: 2026-12-28
updated: 2026-12-28
sources:
  - code: README.md
  - ext: https://raw.githubusercontent.com/Scaarydoors/claudenow-reels/main/claude_now_saved_logins.mp4
verified_at: 259fa0c
---

# Alojar os reels e usar os links raw

Este repositório (público) serve só para alojar os vídeos finais da página Claude now.
Cada reel é um MP4 na raiz, com o nome `claude_now_<slug-curto>.mp4`
(ex.: `claude_now_saved_logins.mp4`). Não há código aqui: os vídeos são feitos fora do
repositório e só o ficheiro final é copiado para cá.

## Fluxo

1. Copiar o MP4 final (1080x1920, 30 fps, H.264 + AAC) para a raiz do repositório.
2. `git add` só desse ficheiro, commit e push para `main`.
3. Confirmar que `https://raw.githubusercontent.com/Scaarydoors/claudenow-reels/main/<ficheiro>`
   devolve 200.
4. Usar esse link raw no upload do Buffer (por URL) e no reel do Facebook via Windsor.

> ⚠️ Confirmar o 200 do link raw antes de o passar ao Buffer ou ao Windsor. Logo a
> seguir ao push o ficheiro pode ainda não estar servido, e o serviço falha a descarga.

> ⚠️ O reel do Facebook via Windsor publica no momento da chamada e não agenda. Só se
> chama à hora marcada, uma única vez; se o resultado for incerto, ver os posts recentes
> da página antes de tentar outra vez.

> ⚠️ A descrição do YouTube no Buffer não aceita os caracteres `<` nem `>`: um caminho
> como "Settings > Capabilities" é recusado. Escrever com vírgulas ("Settings,
> Capabilities") só na descrição do YouTube.

> ⚠️ O repositório é público: nunca guardar aqui chaves, IDs de contas ou ficheiros de
> trabalho (frames, áudio, scripts com credenciais). Só os MP4 finais.

> ⚠️ Não reutilizar um nome de ficheiro já publicado para um vídeo diferente: os posts
> agendados apontam para o link raw, e trocar o conteúdo muda o que sai. Para uma versão
> nova, usar um sufixo (ex.: `_rehook.mp4`).
