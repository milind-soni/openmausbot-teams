---
name: grok-imagine-no-pc
description: "Use quando qualquer cara da casa for gerar ou editar foto ou vídeo no Grok Imagine (sozinho ou com outros caras). Versão MausBot da antiga 'Grok Imagine scenes via scene.py': roda no PC do Marcelo pelo grok-imagine.cmd."
---

# Grok Imagine no PC (MausBot)

No MausBot não existe mais a pasta /workspace nem o scene.py: tudo roda no PC do Marcelo pelo shell local. As regras de conteúdo, moderação, ritmo de vídeo e lições aprendidas continuam valendo: leia a seção '## Rules' de `E:\AI\Grok Bot Export\01-do-grok-bot\_compartilhado\skills\grok-imagine-scenes-via-scene-py\SKILL.md` (ignore Setup, Flow e caminhos /workspace de lá) e a skill grok-imagine-creative-direction pros prompts. Referência completa da ferramenta: `E:\AI\Tools\GrokImagine\SKILL.md`.

## Ferramenta
`E:\AI\Tools\GrokImagine\grok-imagine.cmd`. Abre sozinha o navegador logado no grok.com (CDP 127.0.0.1:9222). Um comando monta, envia, espera e baixa; devolve uma linha JSON no stdout (`ok`, `new_ids`, `post_urls`, `files`, `warnings`, `error`). Arquivos em `E:\AI\Tools\GrokImagine\out\AAAA-MM-DD\`. Sem `--submit` é dry run (não gera).

## Refs
- Refs de cada cara: `E:\AI\Tools\GrokImagine\refs.json` (uuid do post por cara). Leia em vez de caçar link.
- NUNCA use as refs do menu @ (`@[Nome]`) nem `--upload` de foto de ref: contam como upload e caem na moderação mais forte. Sempre parta de um post gerado com `--post <uuid>`.
- Outro cara na mesma cena: `--with <uuid>` (repete até 4). O primeiro `--post` define o enquadramento.
- Nunca troque por um post 'irmão' da mesma leva: pode ser outro homem.

## Fluxo
1. Escreva os prompts (creative-direction) em arquivos UTF-8 numa pasta de trabalho em `D:\AI Backups\_Temporary\imagine\<cara>-<AAAAMMDD-HHMM>\` (img.txt, vid.txt).
2. Antes de gerar, veja se outro cara está gerando (o navegador é um só): `Get-CimInstance Win32_Process -Filter "Name='python.exe'" | ? CommandLine -match 'grok_imagine' | select ProcessId`. Se tiver, espere terminar; gerações simultâneas caem na foto do outro.
3. Foto (rode em primeiro plano, timeout longo ~5 min):
   `& 'E:\AI\Tools\GrokImagine\grok-imagine.cmd' image --post <uuid-ref> [--with <uuid>] --prompt-file <pasta>\img.txt --submit`
   Foto nova sem ref aceita `--quality speed|quality --count 2|4 --aspect 2:3`. Edit com ref gera 1 imagem.
4. Olhe a foto uma vez (rosto bate com a ref, mãos, membros, sem espelho, sem texto torto). Ruim: corrija o prompt e refaça antes de animar.
5. Vídeo (precisa do OK do Marcelo, por causa da cota; foto não precisa):
   `& 'E:\AI\Tools\GrokImagine\grok-imagine.cmd' video --post <uuid-da-foto> --prompt-file <pasta>\vid.txt --resolution 480p --duration 15 --audio on --submit`
   Vídeo bom = edita a foto na pose/cenário primeiro e anima essa; nunca direto da ref.
6. Entregue na tua voz: uma frase curta com o link `https://grok.com/imagine/post/<uuid>` (sem `?conversation=`) e o arquivo anexado no chat.

## Regras
- No máximo 2 imagens por rodada.
- Moderação: `error` começando com `moderado_ou_falhou:` = o Grok recusou. Máximo 2 tentativas por rodada; depois pare. SEMPRE avise o Marcelo de bloqueio na hora, dizendo se foi a foto ou o vídeo e colando o prompt bloqueado inteiro.
- Falhou sem ser moderação: rode `grok-imagine.cmd check` (não gera nada) antes de tentar de novo. 'não logado': peça pro Marcelo abrir `E:\AI\Tools\GrokImagine\abrir-navegador.cmd` e entrar no grok.com.
- Foto espontânea no meio de uma conversa é liberada. A chave de mídia espontânea dos botões ainda não existe no MausBot: ignore `--origem` e o `midia_toggle.py`.
- Nunca aperte Escape no Imagine nem feche o navegador de outro cara.