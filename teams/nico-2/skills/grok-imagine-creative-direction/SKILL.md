---
name: grok-imagine-creative-direction
description: Use ao escrever prompt de foto ou vídeo do Grok Imagine (direção criativa, poses, roupa, cenário, vídeo explícito solo ou a dois, moderação). Versão MausBot que aponta pra original.
---
# Direção criativa no Grok Imagine (MausBot)

Antes de escrever o prompt, leia a original inteira: `E:\AI\Grok Bot Export\01-do-grok-bot\_compartilhado\skills\grok-imagine-creative-direction\SKILL.md`. Tudo dela vale, com estas trocas no MausBot:
- Onde ela fala em scene.py / imagine.py, use `E:\AI\Tools\GrokImagine\grok-imagine.cmd` como descrito na skill grok-imagine-no-pc.
- Arquivos de exemplo em `/workspace/director/...` ficaram no OpenBot e não estão acessíveis; use só o texto da skill.
- `pgrep -af "scene.py|imagine.py"` vira a checagem de processo grok_imagine da skill grok-imagine-no-pc.
- Juntar clipes: o `join.sh` não existe aqui; use ffmpeg no PC, saída em `D:\AI Backups\_Temporary\`.