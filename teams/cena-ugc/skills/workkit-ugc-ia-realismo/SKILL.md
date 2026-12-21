---
name: workkit-ugc-ia-realismo
description: Use when writing AI UGC prompts that must look phone-filmed (master photo, character/product sheet, talking head, product in hand, app on screen, performance reference), when fitting a script to clip length (3 words/s), when QC-ing a generated clip (transcript, sceptical-viewer check, fix table, 9-item final checklist) or when scaling variants (podcast, street interview, whiteboard, day-in-the-life).
---

# AI UGC Workkit (CRATOX) — realismo de celular

Fonte: https://cratox-workkit.pages.dev/ (@cratoxlipper, "free to use and share"), lida em 19/12/2026 (PDF do dono + HTML da página, incluindo o Prompt Builder). Material de método, não prova de performance. Aplicar com o SOUL.md: personagem adulto fictício, nada de depoimento simulado, geração paga só após cotação e "vai".

## Rules
1. Use o primeiro vídeo da Medicube como referência de naturalidade quando disponível.
2. Jamais deixe mensagem “cenas com IA” ou aviso de IA gravado na imagem do vídeo. Mantenha as sinalizações obrigatórias na publicação conforme país e plataforma.
3. Faça o UGC parecer mais humanizado e realista. Revise a atuação, a voz, os cortes e a aparência de celular.
4. Reescreva a copy em linguagem de conversa, evitando frases genéricas de anúncio. Faça uma revisão profissional de roteiro, copy e quebra de objeções antes de gerar. Aplique ad-creative e os princípios de copywriting de https://github.com/coreyhaines31/marketingskills/tree/main/skills/copywriting (consultado em 19/12/2026). Identifique a decisão real do comprador, a alternativa que ele já usa e o custo ou esforço que pode impedir a compra. Busque a linguagem de clientes nas fontes disponíveis e marque como hipótese o que não tiver evidência. Escolha uma objeção central. Responda no mesmo vídeo à pergunta do gancho com uma cena verificável. Ligue cada característica a uma consequência prática. Corte o que serviria para qualquer produto. Não apresente imagens sintéticas como prova. Feche com um benefício ligado a uma única ação. Revise a fala como comprador cético e defina o que o teste deve medir.
5. Antes da produção, acione um bot para pesquisar na Biblioteca de Anúncios da Meta o que está escalando e convertendo com o público e ver um vídeo de referência para ter como base. Separe sinais públicos de escala das vendas e conversões comprovadas.

6. Quando o pedido for trocar a apresentadora de um vídeo de referência, crie uma personagem fictícia e substitua a original usando o Muse Video 2, mantendo o mesmo produto. Use o vídeo enviado para orientar o roteiro e os planos. Não entregue apenas uma reedição com a apresentadora original.

## 1. Regras de realismo
Vídeo real de celular é chapado, um pouco suave e levemente bagunçado. IA falha quando fica limpa demais: tudo empurra para o comum.
- **Peça defeitos pelo nome:** poros, tom de pele irregular, fios soltos, bolinha/fiapo no moletom, louça na pia.
- **Proíba palavras de polimento:** beautiful, flawless, cinematic, 8K, studio lighting.
- **Prompt curto:** as imagens de referência carregam o detalhe; o prompt carrega o plano, as palavras exatas e o que deixar de fora.
- **Uma tomada, sem movimento:** celular na mão ou apoiado, sem cortes, sem zoom.
- **Roteiro cabe no clipe:** ~3 palavras faladas/s. Palavras demais → a última é cortada.
- **Julgue no celular:** o áudio entrega a IA antes da imagem; ouvir no alto-falante do celular.

## 2. Pipeline (7 passos)
1. Pesquisa: 5–10 vídeos que já vendem o tipo de produto. Ranquear por quanto superam as views habituais do criador (outlier), não por views brutas. Copiar estrutura, escrever falas próprias.
2. Roteiro: como áudio de WhatsApp para um amigo.
3. Personagem: 1 foto-mestre → ficha de referência.
4. Produto: 1 ficha feita a partir de foto REAL do produto.
5. Rascunho: menor resolução, escolher vencedor.
6. Checagem: transcrição, realismo, rótulo. Corrigir a menor coisa primeiro.
7. Finalizar: renderizar o vencedor uma vez em qualidade cheia, cortar, "grade down", legendar.
Nomes de modelo mudam; os prompts funcionam pela estrutura (modelo com referência de imagem, de vídeo e fala gerada — no nosso caso Muse Video 2).

## 3. Medidor de roteiro (lógica do Prompt Builder)
palavras ÷ 3 = segundos (arredondar p/ cima). ≤10 s → clipe de 10 s; ≤15 → 15 s; ≤20 → 20 s; acima → "longo demais, corte palavras". Alvos: 10 s ≈ 30 palavras, 15 s ≈ 45, 20 s ≈ 60. Em português, conferir lendo em voz alta (palavras mais longas que em inglês).

## 4. Prompts (copiar em inglês; trocar {…})
**P1 Teardown de vídeo vencedor (anexar vídeo)**
```
Watch this video and break it down for me:
1) The exact first line and what is on screen in the first second.
2) The structure in beats with timestamps (hook, problem, product reveal, proof, call to action).
3) How the product enters the frame.
4) What makes it feel real instead of like an ad.
Do not copy its wording. Give me the structure as a template I can fill with my own product: {product}.
```
**P2 Roteiro**
```
Write a {10/15/20} second UGC script to be spoken to a phone camera.
Product: {name and what it does}
Who it is for: {one specific person}
The moment they feel the problem: {situation}
What I can show on screen: {product in hand / app screen / nothing}
Rules: about 3 spoken words per second, so {30/45/60} words total. Sound like a voice note to a friend: short sentences, a filler word or two, no ad-speak, no superlatives. Use only facts I gave you. No results, numbers or reviews I did not supply.
Return 3 versions with different first lines, as plain text ready to paste.
```
**P3 Variações de gancho**
```
Here is my approved script: {script}
Write 10 alternative opening lines, each under 12 words, that fit the rest of the script unchanged. Mix these angles: a confession, a question, a small complaint, a surprise, a "nobody told me". No claims I have not supplied. Plain text, numbered.
```
(Confissão com personagem fictícia: só se não narrar experiência inventada — ver legenda 🎭 em kit-ugc-ia-consistencia-ganchos.)

**P4 Foto-mestre (modelo de imagem)**
```
A frame from a real phone video, front camera, vertical. An ordinary {man/woman}, about {age}, {hair}, {one distinguishing detail such as a small scar or freckles}, tired but friendly eyes, uneven skin tone, visible pores, plain {sweatshirt/t-shirt} with a little lint on it. {He/She} sits in a normal lived-in {room} in the morning, phone propped at chest height, framed mid-chest up, slightly off-centre. Window light from one side, a few everyday objects in the background, everything in focus, no background blur. Relaxed neutral expression, mouth closed, looking into the lens. Phone-camera look: mild compression, auto exposure, flat everyday colours. No beauty filter, no studio light, no text, no logos.
```
Gerar algumas, ficar com UMA e nunca regerar a pessoa para um clipe novo (duas mestres = duas pessoas levemente diferentes).

**P5 Look emprestado de um frame real (modelo de chat, anexar print)**
```
Look at the attached frame from a phone video and write one plain paragraph that would let an image model recreate its LOOK: camera distance and angle, light direction and colour, room, clothing, skin texture, hair, small imperfections, phone-camera artefacts.
Then replace the person with this original fictional adult: {age, build, hair, skin tone, one distinguishing detail}. Do not describe or reproduce the real person in the frame.
Rules: no words like beautiful, flawless, cinematic, 8K. Keep pores, flyaway hairs and a slightly messy room. No readable text, no logos. Return only the paragraph.
```
**P6 Ficha de personagem (anexar foto-mestre)**
```
Character reference sheet of the exact person in the attached photo. Six clearly separated panels on a plain light grey background: full-body front, full-body side, full-body back, face front, face profile, face three-quarter. Same face, hairline, build and outfit in every panel. Soft even light, relaxed neutral expression, natural skin texture, no retouching. No text, no labels.
```
**P7 Ficha de produto (anexar foto real)**
```
Product reference sheet of the exact product in the attached photo. Four clearly separated views on a plain white background, in one row: front, three-quarter angle, side, top-down. Same shape, colours, label, text and proportions in every view. Soft even light. No extra text, no captions, no arrows, no hands.
```
Sempre partir de foto real: rótulo desenhado a partir de descrição deriva.

Regra dos prompts de vídeo: diga para que serve cada anexo, descreva o plano, dê as palavras exatas entre aspas e diga o que deixar de fora. Só isso.

**P8 Talking head, uma tomada (anexar foto-mestre)**
```
@Image 1 is the exact person, their clothes, the room and the light. Open on the same framing as @Image 1 and keep all of it identical for the whole clip.

Realistic smartphone front-camera selfie video, vertical 9:16. One continuous handheld shot at arm's length: they hold the phone in one hand, slight natural hand shake and drift. No cuts, no zoom, no camera moves. Ordinary phone-camera look: mild compression, auto exposure, flat everyday colours, sharp background, no cinematic grading.

They talk to the lens like sending a voice note to a friend: casual, a little fast, small pauses, subtle expressions, a few small gestures with the free hand. Eye contact with the camera, glancing away once while thinking.

They say exactly this, nothing added:
"{script}"
```
**P9 Produto na mão (anexar foto + ficha de produto)**
```
@Image 1 is the exact person, their clothes, the room and the light. @Image 2 shows the exact product from four angles.

Realistic phone video, vertical 9:16, phone propped on a surface. One continuous static shot, no cuts, no zoom. Open on the same framing as @Image 1.

They pick the product up with the right hand, hold it at chest height with the label facing the camera, and talk to the lens like telling a friend. Casual, small pauses, a small shrug at the end. The product stays one single object, same size, same label, never changes.

They say exactly this, nothing added:
"{script}"
```
**P10 App na tela (foto + gravação de tela REAL + clipe de performance opcional)**
```
@Image 1 is the exact person and room. @Video 1 is a real screen recording of the app: use it for what is on the phone screen, in the same order. @Video 2 is only a performance reference for how the person talks and moves.

Realistic phone video, vertical 9:16, static camera, one continuous shot. They hold a phone in the left hand with the screen turned to the camera, tap through the feature shown in @Video 1 with the right thumb, then look back up at the lens.

They say exactly this, nothing added:
"{script}"

The interface on the phone matches @Video 1 exactly: do not redesign it, do not invent screens or buttons. No on-screen text, no subtitles, no music.
```
Se a tela sair errada: gerar com a tela do celular escura e sobrepor a gravação real na edição.

**P11 Add-on de performance (maior ganho de realismo; anexar clipe de 5–15 s, mudo se tiver voz de outra pessoa; só com direito de uso)**
```
@Video 1 is only a performance reference: copy the way that person talks to the camera, the rhythm, the small pauses, the head and face movement, the handheld selfie feel. Do not copy their face, voice, room or words.
```
**Prompt Builder (montagem automática da página)** — ordem dos blocos:
1. `@Image 1 is the exact person: {quem}. Keep the person, clothes, room and light identical for the whole clip.` (+ `@Image 2 shows the exact product from several angles.` se houver produto)
2. `Realistic smartphone video, vertical 9:16.` + selfie (`Front-camera selfie, one continuous handheld shot at arm's length, they hold the phone in one hand, slight natural hand shake.`) ou apoiado (`The phone is propped on a surface, one continuous static shot.`) + `No cuts, no zoom, no camera moves. Ordinary phone-camera look: mild compression, auto exposure, flat everyday colours, sharp background.`
3. `They talk to the lens like sending a voice note to a friend: casual, small pauses, subtle expressions.` (+ `Partway through they pick the product up with one hand and hold it with the label facing the camera. It stays one single unchanged object.`)
4. `They say exactly this, every word, nothing added:` + `"{script}"`
5. `Hold still for half a second at the end. Audio: natural voice recorded by the phone mic, quiet room tone. No music, no on-screen text, no subtitles, no logos.`
(O exemplo de fala da página é depoimento em 1ª pessoa — não usar com personagem fictícia.)

## 5. Checagem e correções
Rascunhar na menor resolução até palavras, atuação e produto estarem certos; renderizar o vencedor uma vez. Transcrever TODO clipe (modelos somam, cortam ou trocam palavras).
**P12 Espectador cético (anexar clipe)**
```
Watch this ad as a sceptical viewer.
Script it was supposed to say: {paste script}
Report with timestamps:
1) Any word that was added, dropped or changed.
2) Realism breaks: hands, teeth, eyes, skin, the product's shape or label, background changes.
3) Anything that reads as an ad instead of a person talking.
Then give me one change to the prompt, the smallest one that fixes the worst problem.
```
| Problema | Correção |
|---|---|
| Palavras extras no início/fim | Encurtar roteiro, manter "nothing added", regerar (muitas vezes é aleatório) |
| Última palavra cortada | Roteiro longo demais: cortar palavras ou +1 s |
| Mão solta o celular | Dizer que segura o celular com uma mão o clipe inteiro |
| Produto muda forma/rótulo | Ficha de produto, uma ação só, "stays a single unchanged object"; rótulo legível → filmar close real e cortar para ele |
| Rosto deriva da foto | Anexar ficha de personagem além da foto |
| Parece comercial | Tirar palavras de estilo; pedir cores chapadas, fundo nítido, câmera de celular |
| Geração rejeitada antes de começar | Mandar foto como referência em vez de primeiro quadro travado; checar tamanho dos arquivos |
| Movimento "flutuante" | Checar fps: celular é 30/60; se 24, interpolar antes de postar |

**Pós-produção:** cortar os primeiros e últimos frames; grade down (um pouco menos saturação e contraste); legendas idênticas à fala, dentro da área segura; exportar 1080×1920 e julgar esse arquivo no celular.

## 6. Checklist final (9 itens, todos antes de postar)
1. Transcrição bate palavra por palavra com o roteiro
2. A mão segura o celular o clipe todo
3. Rótulo e forma do produto nunca derivam
4. Pele com textura e cômodo com cara de habitado
5. Soa como microfone de celular no alto-falante de celular
6. Primeiro e último frames cortados
7. Cor levemente "para baixo", não para cima
8. Legendas idênticas às palavras faladas
9. Sinalizado como IA onde exigido

## 7. Escalar variantes
Um anúncio é um teste; o ativo é a pasta: roteiro, personagem, ficha de produto e prompt que funciona. Mudar UMA coisa por variante (primeira frase, ação de abertura ou formato), rascunhar todas barato e registrar resultado ao lado da versão.
| Formato | O que dar ao modelo |
|---|---|
| Podcast clip | Cenário de podcast, fotos de 2 personagens, falas rotuladas por locutor |
| Entrevista de rua | Câmera e microfone de entrevista, fotos de entrevistador e convidado, quem aborda quem |
| Quadro branco | Câmera fixa, o que já está no quadro, o que é escrito em qual palavra |
| Day-in-the-life | 1 personagem, 5 beats curtos com um lugar cada, como se um amigo segurasse o celular |

## 8. Honestidade (fonte = SOUL.md)
Personagens originais; nunca recriar rosto/voz real sem permissão. Só afirmar o que se comprova: sem resultados, números, avaliações ou depoimentos inventados. Sinalizar IA onde plataforma/cliente exigir. Conferir regras atuais de mídia sintética antes de tráfego pago.

## Encaixe com as outras habilidades
- Ganchos e roteiros 30 s em 3 takes: kit-ugc-ia-consistencia-ganchos (este kit é 1 tomada contínua de 10–20 s; usar por clipe).
- Formatos, JSON de casting, motion transfer, orçamento rascunho×final: playbook-ugc-ia-7-formatos.
- Divergência com o kit Binhara: ele pede câmera movendo entre takes e música; CRATOX pede tomada única sem música no clipe (música/legenda na edição). Padrão: CRATOX para o clipe gerado, montagem multi-take na edição.
- Ficha de personagem: CRATOX 6 painéis (3 corpo + 3 rosto, sem texto); para série usar até 8 ângulos (SOUL.md).
