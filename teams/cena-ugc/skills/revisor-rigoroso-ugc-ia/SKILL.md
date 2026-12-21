---
name: revisor-rigoroso-ugc-ia
description: "Use when reviewing, approving or perfecting an AI UGC ad video or its clips before delivery (Muse Video 2 or other tools): same character and same voice in every shot, product fidelity, scroll-stopping hook, claims and policy gates, severity score, objective face/voice similarity and a capped fix loop. Also use when planning a video so it passes this review."
---

# Revisor Rigoroso de UGC com IA

Criado em 19/12/2026 depois que o dono reprovou o AquaStep V2: "o áudio mudou e não parece que é o mesmo personagem". Vale para todo vídeo UGC com IA antes de entregar.

## Rules
1. Manter a consistência perfeita: o mesmo personagem (rosto, cabelo, roupa, mãos, acessórios), o mesmo cenário e a mesma voz do primeiro ao último segundo. Voz ou rosto que muda entre cenas reprova o vídeo.
2. Passar todo vídeo por um revisor rigoroso antes de entregar, analisar e aperfeiçoar; não entregar com portão reprovado.
3. Abrir com algo que trava a pessoa (ex.: alguém escorregando no piso molhado), com a ação acontecendo no primeiro segundo. Modelo aprovado pelo dono em 19/12/2026 ("o gancho dele quase caindo ficou muito bom"): o personagem pisa no box ensaboado, o pé dispara, ele quase cai e se segura no perfil da porta, sem ir ao chão.
4. Terminar o vídeo completo e deixar tudo perfeito num nível completo: gancho, fala, demonstração, legenda, som e chamada prontos para subir, não clipes soltos.

## Receita do gancho "quase caiu" (validada no AquaStep V3)
- Plano: celular apoiado na pia, altura da cintura, tomada estática contínua, corpo inteiro da cabeça aos pés, porta do box aberta, piso molhado com espuma e **sem o produto** no quadro.
- Batidas no prompt: `0-1s` o pé toca o piso ensaboado e dispara, o corpo vai para trás, braços abrem; `1-3s` ele se segura (uma mão no perfil de alumínio, outra espalmada na parede), joelhos dobrados, olhos arregalados, `he does not go down to the floor`; `3-5s` firma os pés e olha para o piso.
- Som: rangido molhado do pé, tapa da mão no azulejo, um susto curto. `No speech, no words, no music`.
- Na edição usar só o miolo da ação (no teste: 0,25–1,65 s de um clipe de 5 s) e cortar a recuperação longa. O áudio bruto saiu muito baixo (−31 LUFS): normalizar.
- Fala logo depois do gancho em forma impessoal ("É só pisar na espuma, e o pé vai"), nunca o personagem contando um caso próprio.

## Cenário tem de combinar com a promessa
- Antes de gerar, ler na página em que superfície o produto promete funcionar e montar o cenário igual. No AquaStep a loja promete fixação em **piso liso e limpo**; o banheiro com pastilha e rejunte contradizia a fala e teve de ser trocado por cerâmica lisa (clipe do gancho regerado).
- Mecanismo que a câmera não vê de cima (ventosas, base, encaixe) precisa de **foto real da loja** como referência (`under.png`), não de descrição por texto.
- Referência de rosto: recorte do quadro aprovado **sem o piso e sem o produto** (`rosto.png`), para a referência não carregar o cenário antigo para o clipe novo.
- Promessa que não está escrita na página sai do roteiro mesmo que soe bem ("ventosas na base inteira" → "ventosas na base").

## Como travar a consistência na produção (Muse Video 2)
Causa medida no V2: só a foto do produto ia como referência; rosto, mãos, banheiro e voz eram recriados por texto em cada clipe.
- Por personagem, preparar e anexar em **todo** clipe: `master.png` (quadro nítido aprovado), `sheet.png` (ficha de 6 painéis: rosto frente, 3/4, perfil, corpo frente, corpo costas, mãos e pés), `box.png`/local (quadro do cenário), `product.png` (foto real) e `voice.wav` (10–12 s de fala limpa do personagem).
- Ligar cada referência no prompt: `@Image1 is the exact man…`, `@Image2 is the character sheet…`, `@Image3 shows the room; use it only for the room`. Fala: `<Nome> from @Image1 speaks with the voice of @Audio1 and says exactly: "…"`. Não descrever a voz com adjetivos; a amostra carrega a voz.
- **Uma só trilha de voz:** o personagem fala o roteiro inteiro em câmera (A-roll: clipe 1 de ~12 s + continuação via `previous_video_path` com o mesmo `@Audio1`). Demonstrações (B-roll) são geradas com `No speech, no words, no music` e entram por cima da voz do A-roll na edição. Nunca gerar narração em off separada por clipe.
- Um falante por clipe, ~10–14 s por clipe, dizer `no music` e `no on-screen text` sempre.
- Registro de passagem por clipe: nome, job id, referências usadas, estado observado (roupa, acessórios, posição do produto, luz). O estado observado no take aceito vale mais que o planejado.
- Status em 19/12/2026: trava por imagem e amostra de voz validadas com números no AquaStep V3 (dois blocos de fala a 0,015–0,041 um do outro contra a referência).

## Defeitos que reprovaram o AquaStep V3 na revisão independente e a correção validada (19/12/2026)
- **Dobrar ou virar o produto deforma a geometria** (a base saiu lisa, sem furos, ou com um miolo sólido). Mostrar o lado de baixo como produto **parado, já virado**, com instrução explícita de padrão uniforme de furos de borda a borda e a foto real da base como referência. Conferir quadro a quadro ao lado de `product.png`.
- **Acessório aparece em mão que gesticula** (anel surgiu no 2º clipe). Nos clipes de fala, manter as mãos fora do quadro; gesto de apontar fica para o B-roll.
- **Segundo clipe de fala muda roupa ou cenário** (manga curta virou manga comprida com alça no ombro; o produto sumiu do fundo). Colocar lado a lado um quadro de cada bloco de fala e comparar manga, gola, alças, cabelo e objetos do fundo antes de montar.
- **Quadro intruso de 1 frame entre dois B-rolls seguidos** (a selfie pisca por baixo). Sobrepor os B-rolls em ~0,05 s e conferir as emendas quadro a quadro (0,3 s em torno de cada corte).
- **G6 por trecho:** medir trechos de ≥ 6 s (trechos curtos oscilam ±0,05 sozinhos), informar a média de cada bloco de fala contra `voice.wav` e a diferença entre blocos; som ambiente de demonstração por baixo da voz derruba o número do trecho (0,77 com água contra 0,80 sem).
- **Texto de tela largo demais:** título com fonte ≤ 62 e quebra em duas linhas para respeitar os 180 px laterais.
- **Demonstração tarde demais:** inserir um detalhe do produto em ~4–5,5 s quando a selfie passa de 5 s seguidos antes da primeira demonstração.
- **Entrega para o revisor quando os anexos estão cheios:** mandar os caminhos absolutos dos arquivos no disco (somente leitura), roteiro e referências, sem conclusões nem medições de quem produziu.
- **Dedo que solta o produto cria peça extra** (uma segunda ventosa surgiu em ~0,3 s quando o dedo levantou). Em demonstração de pressionar, cortar para o plano seguinte com o dedo ainda apoiado e conferir um a um os 12 quadros antes do corte.
- **Produto muda de lugar entre o B-roll e a selfie final** (tapete na parede e, no corte, no chão). Reenquadrar a selfie na edição (ampliar ~1,3× ancorado no topo) até o objeto sair do quadro, antes de aplicar títulos e legendas; ampliação acima disso perde nitidez.
- **Não mostrar o produto sobre a fala do escorregão** ("e o pé vai"): sugere escorregar no próprio produto. O detalhe do produto entra na pergunta seguinte.
- **Resultado do AquaStep V3 em 2 rodadas (19/12/2026):** Carlos 31 → 89 → 97, Márcia 52 → 72 → 100, as duas rodadas só com remontagem depois de trocar os clipes com defeito de geração.

## Portões bloqueantes (qualquer falha = REPROVADO)
| # | Portão | Como checar |
|---|---|---|
| G1 | Transcrição palavra por palavra igual ao roteiro aprovado | automático: transcrição do áudio final |
| G2 | Só promessas confirmadas na página; sem absoluto ("não escorrega", "nunca cai"), sem resultado clínico | leitura do roteiro, legendas e copy |
| G3 | Produto fiel à foto real: forma, cor, padrão, escala, rótulo, peça única | quadro ao lado de `product.png` |
| G4 | Teste do locutor: personagem fictício não conta experiência pessoal nem resultado próprio; sem depoimento simulado | leitura das falas |
| G5 | Identidade: rosto, cabelo, roupa, acessórios (anel, relógio, brinco), mãos e cenário iguais em todos os planos | quadros ao lado de `master.png` e `sheet.png` + `idcheck.py face` |
| G6 | Voz única: uma trilha de voz; similaridade de locutor de cada trecho contra a referência dentro de 0,05 da linha de base do mesmo clipe | `idcheck.py voice` |
| G7 | Política: gancho de escorregão sem queda no chão, sem ferimento, sem choque; sem afirmar atributo pessoal de quem assiste; sem escassez inventada; sem aviso de IA gravado no vídeo | quadros densos do gancho + leitura |

## Nota (começa em 100)
Deduções por achado: Crítico −25, Alto −15, Médio −8, Baixo −3. Onde olhar e peso relativo: identidade 25, continuidade de cenário e objetos 15, produto 15, áudio/voz/sincronia 15, gancho 0–3 s 10, naturalidade 10, roteiro e CTA 5, técnica 5.
- **APROVADO:** todos os portões passam, nota ≥ 85, zero Crítico/Alto.
- **CORRIGIR:** portões passam, nota 70–84 → correção de edição ou regerar só o clipe afetado.
- **REPROVADO:** portão falhou ou nota < 70.
- Máximo de **2 rodadas de correção**; depois disso, entregar o melhor take com os defeitos restantes declarados.

## Lista de checagem de gancho e roteiro (30 s)
- Gancho = ação visual + frase falada + texto de tela que se completam, sem repetir a mesma coisa. Algo acontece até 1 s.
- Batidas: gancho 0–2 s, agitação 2–6, produto e mecanismo 6–12, prova 12–21 com objeção 15–21, CTA 26–30; novo gancho visual entre 8–12 s.
- Produto no quadro até ~3 s e nomeado até 6–8 s. Corte a cada 1,5–3 s. Fala a 2,3–2,7 palavras/s. Texto de tela ≤ 8 palavras.
- CTA: um verbo + um motivo, na tela por ≥ 2,5 s, coerente com a página.
- Áreas seguras em 1080×1920: topo 220 px, base 500 px, laterais 180 px livres de texto.
- Naturalidade 1–10 e sinais de anúncio: luz de estúdio, pele perfeita, voz de locutor, música de banco, logotipo no primeiro segundo, movimento flutuante, mãos ou dedos errados, texto deformado.
- Técnica: 1080×1920, 30 fps, duração pedida, I ≈ −14 LUFS, pico ≤ −1,5 dBFS, legendas idênticas ao áudio.

## Regras de evidência e honestidade
- Cada achado cita tempo, clipe e o quadro ao lado da referência travada.
- Marcar cada checagem como **automática** (medida), **a olho** (quadros) ou **não verificada**. Quadros parados não julgam áudio nem movimento: áudio = transcrição + loudness + similaridade de locutor; movimento = quadros densos (6–8 fps) no trecho da ação.
- Os números de rosto e voz são triagem: calibrar com um clipe aceito do mesmo projeto (mesma pessoa × pessoa diferente). Referências AquaStep 19/12: voz no mesmo clipe 0,70–0,72, narração recriada 0,61–0,67, pessoa diferente 0,21–0,30; rosto em selfie 0,77–0,83 de média, pessoa diferente 0,35, corpo inteiro com rosto pequeno cai para ~0,44 (conferir a olho).
- Revisão independente: quem revisa recebe arquivos, roteiro e referências, nunca as conclusões de quem produziu.
- Vídeo sintético não prova desempenho do produto; lembrar de validar no produto físico e de ativar o rótulo nativo de IA da plataforma.

## Formato da entrega da revisão
1. Veredito em uma linha (APROVADO / CORRIGIR / REPROVADO) e nota.
2. Tabela dos 7 portões: passou/falhou, evidência, tipo de checagem.
3. Achados por severidade, cada um com tempo, clipe e correção exata (mudança de prompt ou de edição).
4. O que não foi verificado.

Ferramenta de medição: ver `references/idcheck.md`.
