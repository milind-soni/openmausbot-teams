---
name: playbook-ugc-ia-7-formatos
description: Use when choosing an AI UGC ad format (reaction review, try-on, close-up detail, demo, couch unboxing, recipe, walk-and-sip), writing timed-beat video prompts or JSON casting/first-frame prompts, doing motion transfer from a real clip, post-producing AI UGC or budgeting draft vs final renders.
---

# Playbook UGC IA — 7 formatos que vendem

Fonte: artigo "The AI UGC Ad Playbook: 7 Formats That Actually Sell (+ the Swap Trick)", Sophie (@SophieNavarrett), X, 11/12/2026, 74 mil visualizações — https://x.com/SophieNavarrett/status/2131537686666400020. Lido em 19/12/2026. Material de pesquisa; visualizações não comprovam vendas. Complementa a skill `kit-ugc-ia-consistencia-ganchos` (sheet, 41 ganchos, QC de frames).

## Tese central
Os modelos já são bons; o clipe falha porque ninguém disse ao modelo QUE TIPO de anúncio fazer. "girl holding product, ugc style" não é briefing. Criadores reais trabalham em FORMATOS (cada um com câmera, ritmo e primeiros 2 s próprios). **Escolha o formato primeiro, o prompt depois.**

## 0. Stack (da fonte) → nosso equivalente
- Stills: GPT-Images 2.5, prompts em JSON (cada detalhe num campo = modelo para de adivinhar).
- Movimento + som: Higgsfield (e Marketing Studio: 1 foto de personagem + 1 produto → anúncio).
- Swap: Higgsfield Genjutsu (motion transfer).
- Regra: poucas ferramentas — cada ferramenta extra é um lugar onde o rosto deriva.
- Nosso padrão continua Muse Video 2 (ver franquia/custo antes). Os princípios (JSON, beats cronometrados, exclusões) valem para qualquer ferramenta.

## 1. Casting como marca, não como fã
- Defina a pessoa inteira: idade, estilo, onde mora, o que compraria de verdade. O público tem que acreditar que ela compraria sem ser paga. Personagens não são intercambiáveis entre nichos (ex.: loira em apartamento alto para snacks; ruiva de quarto bagunçado para brechó; "clean girl" com banheiro de aparelhos para skincare).
- **Foto de casting em estúdio primeiro**: fundo branco liso, luz suave uniforme, corpo inteiro, pose neutra, sem cenário/props. É a referência reaproveitada sempre (nosso @Image1). Depois 3 ângulos (3/4, perfil, close de rosto) → "ID card".
- Personagem sempre adulta e fictícia (SOUL.md).

Esqueleto JSON de still (fonte; adaptar campos):
```json
{
  "output": {"width":1080,"height":1920,"aspect_ratio":"9:16","format":"authentic unretouched smartphone photograph"},
  "subject": {"gender":"[ ]","age":[ ],
    "appearance": {
      "face": {"shape":"[ ]","cheekbones":"[ ]","jawline":"[ ]","nose":"[ ]","proportions":"balanced facial proportions with subtle natural asymmetry"},
      "hair": {"color":"[ ]","style":"[ ]","details":"[ ]","texture":"natural individual strands, subtle flyaways, slightly messy"},
      "eyes": {"color":"[ ]","shape":"[ ]","expression":"[ ]"},
      "lips": {"shape":"[ ]","color":"[ ]","texture":"visible natural lip lines"},
      "skin": {"tone":"[ ]","texture":"visible fine pores, peach fuzz, natural microtexture and minor imperfections","details":"slight redness, uneven pigmentation","retouching":"no beauty filters, no digital retouching"}}},
  "outfit": {"top":"[ ]","bottom":"[ ]","accessories":"[ ]","nails":"[ ]"},
  "pose": {"position":"[ ]","posture":"[ ]","arms":"[ ]","head":"[ ]","gaze":"[ ]"},
  "environment": {"location":"[ ]","details":"[ ]","exterior":"[ordinary, no luxury commercial atmosphere]"},
  "lighting": {"type":"authentic natural [ ] light","direction":"[ ]","shadows":"naturally uneven","restrictions":"no studio lighting, no rim light, no cinematic glow"},
  "camera": {"device":"ordinary smartphone camera","lens":"26mm equivalent wide-angle","angle":"[ ]","framing":"[ ]","noise":"subtle authentic sensor noise","exposure":"slightly imperfect automatic exposure"},
  "photographic_style": {"genre":"casual candid social media photography","realism":"indistinguishable from an ordinary real-life photograph","beauty_filter":false,"skin_smoothing":false,"artificial_hdr":false},
  "negative_prompt": ["plastic skin","waxy skin","AI beauty filter","airbrushed skin","perfect facial symmetry","generic AI influencer face","doll-like appearance","oversized lips","exaggerated bust","extra fingers","malformed hands","studio photography","cinematic color grading","excessive background blur","3D render","CGI","watermark","text"]
}
```
Para a foto de casting: environment = "plain white studio background", lighting = "soft even light", framing = "full body, neutral pose". O exemplo da fonte (motorista em carro com teto solar, luz de tarde) mostra que a maior parte do prompt descreve imperfeições. O negativo "generic AI influencer face" + "perfect facial symmetry" pesa mais que qualquer descrição positiva.

## 2. Coloque-a numa vida, não num set
UGC é filmado por quem aparece: câmera frontal, distância de braço, luz ruim de propósito. **Regra: um local, uma fonte de luz, um motivo para estar ali.** Se você não sabe dizer por que ela está ali, o espectador também não.
```
candid front-camera selfie of the woman from the reference images, same face, same hair, same marks.
location: [specific everyday place].
light: [one real light source].
she is [one small action].
look: iphone front camera, slight wide-angle distortion, real skin texture, flyaway hairs, no filter, no makeup glow.
aspect ratio 9:16. no text, no logos.
```
Faça 5–10 stills por personagem: metade vira primeiro frame de vídeo, metade vira slide de carrossel.

## 3. Os 7 formatos
Esqueleto fixo de prompt: **quem → onde → beats cronometrados → áudio → exclusões**, nessa ordem. `@image1` = personagem; acrescentar `@image2` = foto real do produto (embalagem, rótulo, escala, cor) — a fonte usa [produto] em texto; nós ancoramos com imagem real.

| # | Formato | Para | O que faz funcionar | Duração |
|---|---|---|---|---|
| 1 | Reaction review | snacks, bebidas, o que se prova | 1º frame = rosto grande, próximo, surpreso; depois produto; depois prova (close do interior) | 12 s |
| 2 | Try-on | moda, sapatos, acessórios | corte seco segurando → vestindo; quarto bagunçado de propósito (quarto perfeito = set) | 10 s |
| 3 | Close-up detail | joias, maquiagem, textura de skincare | começa em macro, recua para mostrar nela; luz dourada faz metade | 8 s |
| 4 | Demo | aparelhos de beleza, gadgets, ferramentas | mostra, usa, fala enquanto usa; cenário chato = verdade | 15 s |
| 5 | Couch unboxing | suplementos, doces, pequenos embalados | "acabei de receber e estou contando pra amiga": balança, frente, verso | 12 s |
| 6 | Recipe | utensílios de cozinha, proteína, comida | espectador fica para ver o resultado: ingredientes → aparelho → processo → prova | 15 s |
| 7 | Walk-and-sip | bebidas/snacks de levar | entra no quadro, abre, bebe; zero fala; ideal para pago com texto por cima | 8 s |

Prompts (fonte):
1. `realistic 12-second vertical 9:16 iphone video of the woman from @image1, sitting at a table in a high-rise apartment, sunset window behind her. 0:00-0:03: extreme close-up, she leans into the front camera with wide eyes and says "okay wait". 0:03-0:07: medium shot, she tears open the [product] bag and pours some into a small ceramic bowl. 0:07-0:12: close-up of the bowl, her hand picks one piece and breaks it in half to show the inside. audio: quiet apartment room tone, packaging crinkle, crunch, her natural voice. no music, no captions, no logos besides the product, no skin smoothing.`
2. `realistic 10-second vertical 9:16 video of the woman from @image1 in a lived-in bedroom, unmade bed, clothes on the floor, phone propped on a shelf. 0:00-0:03: she holds up [item] toward the camera with both hands, excited. 0:03-0:04: hard cut. 0:04-0:10: full-body shot, she's now wearing the full outfit, does a small turn and puts her hands on her hips. audio: bedroom room tone, fabric rustle, footsteps on wood floor. no music, no captions, no text.`
3. `realistic 8-second vertical 9:16 video, warm golden-hour window light. 0:00-0:04: close-up of [necklace / lip product] on the woman from @image1, the camera slowly drifts, light catching the details. 0:04-0:08: the camera pulls back to her face, she glances down at it and smiles slightly. audio: soft room tone, faint birds outside. no music, no captions, no text.`
4. `realistic 15-second vertical 9:16 video of the woman from @image1 in a small bathroom, hair clipped up, phone propped on the sink. 0:00-0:04: she holds up [device] to the camera and explains what it is. 0:04-0:10: she rolls it along her cheekbone, then her forehead, talking casually. 0:10-0:15: she lowers it and looks at the camera with a small "see?" expression. audio: bathroom echo, device hum, her natural voice. no music, no captions, no beauty filter.`
5. `realistic 12-second vertical 9:16 selfie video of the woman from @image1 sitting on a pink couch in a bright loft. 0:00-0:04: she talks to the front camera, holding the camera with one hand. 0:04-0:08: she pulls [product pouch] into frame and shakes it. 0:08-0:12: she holds it up next to her face, label facing the camera. audio: loft room tone, pouch rattle, her voice. no music, no captions.`
6. `realistic 15-second vertical 9:16 video of the woman from @image1 in a bright home kitchen, fruit and greens on the counter. 0:00-0:04: she adds spinach and orange to the [blender]. 0:04-0:08: she puts the jar on the base and presses the button. 0:08-0:12: the green smoothie blends, she watches it. 0:12-0:15: she pours it into a glass and takes a sip. audio: kitchen room tone, blender motor, glass clink. no music, no captions.`
7. `realistic 8-second vertical 9:16 video of the woman from @image1 in a sunny apartment. 0:00-0:04: she walks toward the camera holding [drink pouch], looking at it. 0:04-0:08: she sips through the straw and looks at the camera. audio: apartment room tone, plastic crinkle, sip.  no music, no captions.`

Nossos ajustes: fala sempre exata entre aspas com idioma/sotaque quando houver diálogo; "no captions" no modelo é certo (legenda vai na edição); no try-on e na demo nada de antes/depois enganoso nem efeito clínico; na reaction review a reação é atuação de personagem fictícia, não depoimento de cliente.

## 4. Swap de movimento (motion transfer)
O que denuncia IA é o movimento: mãos lisas demais, inclinações de cabeça perfeitas. Solução: não pedir ao modelo para inventar o movimento — emprestar de um clipe real. Genjutsu: vídeo-fonte de 4–30 s + ID card (até 30 imagens) → reconstrói a pessoa do clipe como a personagem, mantendo movimento, tempo e pausas.
- Fonte ideal: gravação própria no celular (falar 10 s sobre o produto como para uma amiga, mexer no cabelo, desviar o olhar, rir).
- Mesmo enquadramento da referência (selfie próxima → filmar selfie próxima).
- Luz parecida (gravação de dia no carro + personagem de dia no carro).
- Não cobrir o rosto (mão na boca 1 s ok; 3 s quebra).
- Falar: lábio de pessoa real é o mais difícil de falsificar.
- Começar por preset; prompt curto só se o preset errar.
- Comparar lado a lado antes de exportar; rosto mudou ao virar → adicionar perfil às referências e rodar de novo.
- Regra: humanos fazem o movimento, a IA faz o rosto.

**Nossos limites:** clipe-fonte só com direitos e consentimento de quem aparece (ideal: gravação do próprio dono/equipe) — nunca vídeo de criador de terceiros. Isso é o nosso @Video1. A fonte vende o truque como "quase impossível de detectar"; nós SEMPRE sinalizamos IA/publicidade conforme país e plataforma — o objetivo é naturalidade, não enganar.

## 5. Pós-produção (onde vira anúncio)
- Legendas sempre na edição; nunca pedir texto ao modelo (erra a marca).
- Texto de gancho no frame 1 (o específico vence o genérico: "não esperava isso de um snack de $9" > "review de produto novo") — preço/dado só se for real da página.
- Cortar os primeiros 0,5 s (IA costuma começar com frame congelado) → clipe começa no meio da ação.
- Adicionar uma imperfeição: leve zoom-in, jump cut, reenquadramento. Perfeito parece anúncio; imperfeito parece post.
- Regra: o modelo faz a filmagem, você faz o anúncio.

## 6. Economia (preços de lista Higgsfield, modelo HappyWan, citados em 11/12/2026 — reconferir antes de usar)
- Rascunho 10 s 480p: $0,50 ($0,05/s). Final 10 s 1080p: $2,00 ($0,20/s).
- 10 rascunhos + 2 vencedores em 1080p = $9,00 para 2 anúncios prontos (+ stills).
- Genjutsu 15 s: 96 créditos (Lite 720p) ou 105 (Motion Transfer padrão).
Hábitos que protegem o orçamento:
1. Nunca pular o passe barato: erro em 1080p custa 4×; testar ritmo, mãos e gancho em baixa.
2. Fixar a duração (8 ou 10 s) — duração automática cobra segundos não pedidos.
3. Entradas de vídeo (referência/edição) também cobram por segundo (~2×); preferir foto de referência + primeiro frame quando o custo importa.
Vantagem real = teste: rodar ~20 ganchos, manter os 2 que funcionam, renderizar só esses em alta. Gastar em teste, não em polir perdedor. Para nós: cotar e pedir "vai" antes de qualquer geração paga; nada de presumir gratuidade.

## Fluxo em 5 passos (prompt-agente da fonte, adaptado)
1. Produto, nicho, comprador → uma personagem em que esse comprador confiaria (idade, estilo, local, personalidade).
2. Prompt JSON de casting em estúdio (branco, corpo inteiro, 9:16, pele real) + 3 ângulos (3/4, perfil, close) → escolher o conjunto mais consistente como ID card.
3. Escolher os 2 melhores formatos dos 7 para o produto, com motivo.
4. Para cada formato: prompt de vídeo cronometrado (quem, onde, beats, áudio, exclusões) + prompt de still do primeiro frame.
5. 10 ganchos de texto de tela por formato (usar famílias da `kit-ugc-ia-consistencia-ganchos`, com as marcações ✅/⚠️/⛔/🎭).
Limite da fonte: no máximo 3 rascunhos de baixa resolução sem mostrar custo estimado — nós: nenhum sem cotação e "vai".

## Checklist final (fonte)
Celular apoiado. Quarto bagunçado. Luz de uma janela. Primeiro segundo é um rosto. Mãos humanas. Se for fazer uma coisa hoje: ID card em fundo branco + uma reaction review.

## Não adotado da fonte
"Quase impossível de detectar" como objetivo (sinalizamos IA); swap com clipe de terceiros sem direitos; promessas de preço/resultado sem prova no texto de gancho; preços como fato atual sem reconferir.
