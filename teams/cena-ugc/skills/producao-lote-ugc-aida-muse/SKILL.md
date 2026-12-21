---
name: producao-lote-ugc-aida-muse
description: "Use when producing one or more 30 s vertical AIDA UGC ad videos with distinct fictional personas in Muse Video 2 (Andromeda diversification): Meta Ad Library research, 3×10 s split-clip architecture, parallel isolated-folder generation with quota checks, frame/audio/transcript QC, 1080×1920 ASS subtitle editing without burned-in AI notices, and campaign copy + A/B testing pack."
---

# Produção em Lote UGC AIDA 30 s (Muse Video 2)

Procedimento reutilizável validado na produção em lote dos 3 criativos AIDA de 30 s do Fargos 2L (`Fargos-Burger.mp4`, `Fargos-Frango.mp4`, `Fargos-Tempero.mp4`) em 19/12/2026 (9/9 clipes aprovados de primeira, ~20% de janela do Muse). Combina com `ad-creative`, `kit-ugc-ia-consistencia-ganchos`, `playbook-ugc-ia-7-formatos` e `workkit-ugc-ia-realismo`.

## Regras Inegociáveis
- **Franquia inclusa primeiro:** conferir `muse usage` antes e depois de cada lote. Usar somente a assinatura inclusa, sem cobrança extra. Pausar e avisar se a janela atingir ≥ 90%.
- **Sem aviso de IA gravado na imagem:** jamais colocar selo ou texto "cenas com IA" dentro do vídeo. Sempre lembrar o dono de ativar a sinalização nativa de mídia gerada por IA na Meta ao publicar.
- **Honestidade factual:** só afirmar especificações, preço e condições reais confirmadas. Nunca simular depoimento verdadeiro em 1ª pessoa com personagem fictícia, nem usar vícios de copy de IA ("não é X, é Y", listas de negações, escassez inventada).
- **Consistência perfeita de personagem e voz (correção do dono em 19/12/2026, AquaStep V2: "o áudio mudou e não parece que é o mesmo personagem"):** nunca passar só `product.png`. Em todo clipe anexar `master.png` + `sheet.png` (ficha de 6 painéis) + quadro do cenário + `product.png` em `reference_image_paths`, e `voice.wav` (10–12 s do personagem) em `reference_audio_paths` com `<Nome> from @Image1 speaks with the voice of @Audio1 and says exactly: "…"`. O personagem fala o roteiro inteiro em câmera (clipe 1 + continuação por `previous_video_path` com o mesmo `@Audio1`); demonstrações são geradas com `No speech, no words, no music` e cobertas pela voz do A-roll na edição. Não gerar narração em off separada por clipe (a voz deriva: 0,61–0,67 de similaridade contra 0,70 no mesmo clipe). Antes de entregar, aplicar a habilidade `revisor-rigoroso-ugc-ia`.
- **Custo real de cota:** um clipe de 5 s com 3 imagens de referência consumiu 4% da janela (19/12/2026). Orçar ~0,8% por segundo com referências e conferir `muse usage` a cada clipe quando a janela passar de 80%.
- **Montagem com voz única (AquaStep V3, 19/12/2026):** a base do vídeo é gancho + fala em selfie em sequência (imagem e som juntos); cada demonstração entra só como imagem por cima da base, no trecho em que a fala cita aquilo, com o som ambiente dela bem baixo (−22 dB) sob a voz. Configuração em `edit.json` (`base`, `broll` com `at`/`dur`/`speed`, `captions`, `titles`) e script `videos\aquastep-v3\edit3.py`; teste em `qc\teste-montagem`. Título de tela no topo (abaixo de 220 px) e legenda acima de 520 px da base (`MarginV=520`, para respeitar os 500 px livres do revisor), com no máximo ~22 caracteres por linha.
- **Gancho aprovado vira referência de movimento:** quando o dono aprova um gancho e o cenário precisa mudar, passar o clipe aprovado em `reference_video_paths` (`@Video1 … take only the movement and framing`) junto com a nova imagem do local, em vez de recriar a ação só por texto. Guardar o take antigo em pasta de backup.
- **Cota esgotada:** não esperar dentro de comando; deixar prompts, montagem e checagens prontos e agendar o retorno para a hora da renovação.
- **Lote destacado, nunca esperar dentro do comando (AquaStep V3, 19/12/2026):** lançar a geração por um processo independente (`Invoke-CimMethod Win32_Process Create` chamando `run_batch.ps1 -Tag <lote> -Runs pasta/nome,…`, um `muse exec` por pasta) que grava `<lote>.done` no fim, e retomar por aviso de arquivo criado. Esperar dentro do comando derrubou os trabalhos. Uma pasta-cópia por clipe paralelo do mesmo personagem (`carlos`, `carlos-b`, `carlos-c`…), cada uma com as mesmas referências.
- **`muse voice transcribe` precisa do ffmpeg no PATH** (`$env:PATH = "<pasta do ffmpeg>;$env:PATH"`); clipes sem fala respondem "no words heard" (esperado). Custo medido com 4 referências: 0,3–0,45% da janela por segundo de clipe.
- **Continuação por `previous_video_path` não emenda sozinha:** o segundo clipe sai só com imagem nova, mas recomeça numa pose parecida com o início do primeiro e repete a mesma coreografia (a mesma virada de cabeça no mesmo segundo). Na edição: cortar entre frases, esconder a emenda sob uma demonstração (terminar o B-roll exatamente no ponto do corte) e cobrir o gesto repetido com outra demonstração. A voz se mantém (2ª metade contra a 1ª: 0,85–0,89).
- **Fala longa em selfie sem corte:** dar uma aproximação de 1,12× entre duas frases (`"zoom": [[início, fim, 1.12]]` no `edit.json`) para ter mudança de imagem a cada ~3 s sem gerar clipe novo.
- **Continuação pode repetir a fala do clipe anterior (AquaStep V3, 19/12/2026):** três continuações seguidas por `previous_video_path` falaram de novo o texto do 1º clipe; escrever "não repita…" no prompt piorou. Transcrever o clipe antes de qualquer outra checagem. Saída validada: gerar o 2º bloco como **clipe novo, sem continuação**, com as mesmas referências + **um quadro do 1º take como imagem extra** (`@Image4 is a still from the previous take… match it exactly in wardrobe, hair, framing, camera height, distance and background`) e roupa travada por escrito (manga, gola, nada nos ombros). Sem o quadro e sem a trava, a roupa mudou. 4 imagens + 1 áudio de referência funcionaram; gerar 2 takes em paralelo e escolher pelo fundo e pela roupa.
- **B-rolls seguidos:** sobrepor em ~0,05 s (o de baixo aparece por 1 quadro se as bordas coincidirem). Título de tela com fonte 62.
- **Volume final:** o `loudnorm` de uma passada ficou em −15,2 LUFS; medir e compensar com `volume=<−14−I>dB,alimiter=limit=0.8:level=0:attack=5:release=60` até I ≈ −14 e pico ≤ −1,5 dBFS (sem `level=0` o limitador renivela sozinho). O `render.ps1 -Char <pasta> -Out <arquivo>` faz montagem, medição e compensação; ele deixa o terminal dentro da pasta do personagem, então usar caminhos absolutos depois.
- **Retomada acionada por outro bot não pode agendar espera:** nesse caso aguardar o lote em primeiro plano com prazo fechado (`Wait-Process -Id <pid> -Timeout 1500`), uma vez, sem laço.
- **Modelo local (LTX no disco E:) só como reserva:** gravou legendas deformadas na imagem; se alguma cena local entrar no vídeo, seguir as regras do estúdio local (aviso de IA no cartão final) e checar a placa de vídeo antes.
- **Codificação UTF-8 sem BOM:** no Windows/PowerShell, gravar `.txt`, `.py`, `.json` e `.ass` sempre em UTF-8 sem BOM (nunca usar `Set-Content -Encoding utf8`).

## Fluxo em 8 Etapas

### 1. Pesquisa prévia na Biblioteca de Anúncios da Meta
Acionar `@Explorador` antes de gerar mídia para pesquisar os ângulos planejados na Biblioteca de Anúncios da Meta (país e idioma do mercado-alvo, ativos em vídeo). Para cada referência encontrada, registrar anunciante, link/ID, período, primeiros 3 s, demonstração e oportunidade de diferenciação. Separar sinais públicos de escala (longevidade/repetição) de vendas, CPA ou ROAS comprovados.

### 2. Planejamento Andromeda + AIDA 30 s
Para diversificar públicos no algoritmo da Meta, definir personas adultas fictícias realmente distintas (idade, gênero, tom de pele, cabelo, roupa, cozinha, sotaque e momento de uso), uma por vídeo:
- **Atenção (0–5 s):** abrir com o resultado pronto, dúvida prática ou contraste visual já nos primeiros 2 s, com a fala imediatamente no início.
- **Interesse (5–8 s):** nomear e começar a quebrar a objeção central do comprador (ex.: trava na carne, vira farofa, plástico pega cheiro).
- **Desejo (8–25 s):** demonstração realista do produto em ação + prova visual de textura/rendimento e benefícios ligados à página real.
- **Ação (25–30 s):** uma única chamada coerente com a página de destino (ex.: conferir o produto/voltagem no link).

### 3. Arquitetura 3×10 s split-clip (rosto e voz travados)
Usar exatamente 3 clipes de 10 s por vídeo e remontar na edição como `[Clipe 1: 0..split_t] + [Clipe 2: 0..10] + [Clipe 3: 0..10] + [Clipe 1: split_t..10]` = **30,00 s**. Assim o rosto, a roupa, o cenário e a voz ficam 100% consistentes entre abertura e CTA:
1. **`person.mp4` (10 s):** apresentador ao lado do produto real (`product.png`, desligado). 0–3 s objeto/resultado perto da lente; 3–4,8 s baixa o objeto e fecha a primeira frase; **4,8–5,4 s pausa silenciosa natural de ~0,6 s** (ponto de corte limpo); 5,4–9,5 s olhar direto na câmera para o CTA e meio segundo parado no final.
2. **`demo.mp4` (10 s):** close lateral do produto montado (`@Image1 = product.png`), apenas a mão coerente com o tom de pele/idade/unhas da persona operando o aparelho. Descrever a textura desejada explicitamente (ex.: granular/desfiado/em cubinhos — `never puree, never paste, never liquid`). Narração em off com a **mesma string de `Sound:`** do Clipe 1.
3. **`payoff.mp4` (10 s):** plano 45°/topo mostrando o uso/resultado final ao lado do recipiente real (desacoplado, se aplicável), mesma mão e luz natural. Narração em off com a **mesma string de `Sound:`** do Clipe 1.

### 4. Prompts realistas de celular (Muse Video 2)
Iniciar cada `.txt` exatamente com:
`Use only muse.video_generation Muse Video 2 within included subscription, no additional charges. Exactly one generate, duration 10 seconds, 9:16, reference_image_paths ["product.png"]. Check status to completion and download automatically. No shell or other tools. Return only saved path and usage.`
Na linha `Prompt:`:
- Fixar `@Image1` apenas como geometria do produto real (`not first frame`), detalhando material, cor, tampas, botões e ausência de logotipos inventados.
- Descrever luz natural de janela, cômodo habitado, poros/linhas reais, compressão leve de celular e cores chapadas.
- Proibir palavras de polimento: `beautiful`, `flawless`, `cinematic`, `8K`, `studio lighting`.
- Incluir exclusões: `No captions, no subtitles, no music, no watermarks, no branding, no on-screen text, no extra words.`
- Dar as falas exatas no idioma do mercado entre aspas, com instrução de sincronia labial (no Clipe 1) ou narração em off (Clipes 2 e 3).

### 5. Pastas isoladas e geração em lotes paralelos
- Criar 1 pasta por vídeo (ex.: `videos/<slug>/`), copiando a foto real `product.png` e `check.py` (de `references/scripts-check-edit.md`) para dentro de cada pasta. **Nunca rodar dois `muse exec` na mesma pasta ao mesmo tempo** (evita colisão em `.tbh-generated-videos.lock`).
- Rodar em 3 lotes paralelos (1 processo por pasta):
  - **Lote 1:** todos os clipes de apresentador (`person.txt`) → `muse usage` → QC completo.
  - **Lote 2:** todos os clipes de demonstração (`demo.txt`) → `muse usage` → QC completo.
  - **Lote 3:** todos os clipes de resultado (`payoff.txt`) → `muse usage` → QC completo.
- Em PowerShell 5.1, encadear com `;` e checar `$LASTEXITCODE` (nunca `&&`/`||`).

### 6. QC obrigatório por clipe (`check.py` em `references/scripts-check-edit.md`)
O script `check.py` trata logs UTF-16LE gerados por `*>` no PowerShell e executa:
- Cópia automática de `generated_videos/call_*.mp4` para `<nome>.mp4`.
- Contact sheet `5×2` (`<nome>.jpg`, ou `5×6` para o vídeo final de 30 s).
- `silencedetect=n=-34dB:d=0.11`, loudness `ebur128` e duração/resolução/fps.
- Transcrição com `muse voice transcribe <nome>.wav`.
Validar em cada clipe: (a) transcrição fiel palavra por palavra; (b) pausa limpa entre gancho e CTA no Clipe 1 para definir `split_t`; (c) fidelidade visual do produto, mãos e textura na inspeção do `.jpg`. Regerar apenas falhas graves (máx. 1–2 retentativas por lote, se janela < 88%).

### 7. Edição, legendas e QC final (`edit.py` em `references/scripts-check-edit.md`)
- Copiar `edit.py` ajustando `OUT_NAME` e criar `timing.json` em UTF-8 sem BOM com:
  - `"shots": [["person", 0, split_t, gain_db], ["demo", 0, 10.0, gain_db], ["payoff", 0, 10.0, gain_db], ["person", split_t2, 10.0, gain_db]]`
  - Compensar o volume de cada clipe em `gain_db` com base no `I` (LUFS) medido no QC antes do `loudnorm=I=-14:TP=-1.8:LRA=8`.
  - **Manter velocidade natural da voz (`1,0×`)** — evitar `atempo` agressivo que deixa a voz robótica.
  - Aplicar grade-down sutil (`eq=saturation=0.95:contrast=0.985`), `1080×1920`, `30 fps`, H.264 `crf 16`, AAC `192k`, `+faststart`.
  - `"captions"`: sincronizadas aos timestamps reais das pausas, palavra por palavra idênticas ao áudio transcrito, usando `|` para quebra de linha e `<...>` para destaque amarelo. Área segura: `Arial 62 bold`, `MarginL=60`, `MarginR=120`, `MarginV=460`. **Sem aviso de IA na imagem.**
- Executar `python edit.py` dentro da pasta (garante caminho relativo limpo para `ass=tit.ass` no Windows) e rodar `python check.py <OutName>`.
- Confirmar no final: `1080×1920`, `30 fps`, `30,00 s`, `I ≈ -14 LUFS`, pico ≤ `-1,5 dBFS`, transcrição inteira sem cortes nas emendas e inspeção visual da contact sheet `5×6` (acentos nítidos em português, área segura e zero selo de IA gravado).

### 8. Pacote de campanha, teste A/B e entrega
Gerar um `.md` consolidado com:
- IDs padronizados (`PRODUTO-MERCADO-ANGULO-PERSONA-AIDA`).
- Tabela das referências Meta (link, data, sinal público vs. venda comprovada, diferenciação).
- Por vídeo: estrutura AIDA, texto principal Meta (gancho nos primeiros 125 caracteres), título (≤ 40 chars) e descrição (≤ 30 chars) com **contagem validada via Python**, CTA (`Comprar agora`).
- Hipótese de teste falsificável contra o controle (mesma oferta, público, verba e período; métricas: retenção 3 s, hold 15 s/3 s, CTR de saída, CPA por pedido pago e margem).
- Checklist antes de investir: estoque/voltagens/preço atuais, ativar sinalização nativa de IA da Meta ao subir, validar textura no produto físico e coletar custo unitário + frete para teto de CPA.
Anexar todos os MP4s finais e o `.md` no chat.
