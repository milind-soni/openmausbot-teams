---
name: ver-uso-dos-modelos
description: Use quando o Marcelo perguntar quanto resta da cota do Antigravity (Gemini) ou do SuperGrok, ou quando um cara da casa estiver demorando e for preciso saber se é falta de cota ou tarefa longa.
---

# Ver uso do Antigravity e do SuperGrok

O MausBot só mostra o uso do Claude. O do Antigravity e o do SuperGrok saem por um script no PC do Marcelo, que faz as mesmas perguntas que o OpenBot fazia aos dois programas.

## Como ver
- Primeiro caminho: a ferramenta `ver_uso_dos_modelos` (app "uso-modelos"), que todo cara da casa tem. Sem argumentos, devolve o resumo pronto.
- Se a ferramenta não estiver disponível, rode o script direto.
- Resumo legível: `node "E:\AI\Tools\UsoModelos\uso.js"`
- Em JSON: `node "E:\AI\Tools\UsoModelos\uso.js" --json`
- O Marcelo pode dar dois cliques em `E:\AI\Tools\UsoModelos\uso.cmd`.
- Leva de 5 a 15 s e não gasta cota de nenhum dos dois.

## Como ler
- Antigravity: o grupo "Gemini Models" tem uma janela de 5 horas e outra semanal. Quando qualquer uma chega a 100%, o Gemini trava até zerar. "Claude and GPT models" é outra cota, separada.
- SuperGrok: um percentual de crédito por semana.
- Os horários já saem no fuso de São Paulo.

## Cara demorando ("mais de 2 minutos sem responder")
Rode o script. Se a janela de 5 h ou a semanal do motor dele estiver em 100% ou perto, é cota. Se não, é tarefa longa (vídeo, Swarm), e é só esperar.

## Se falhar
- Antigravity: `agy usage --json` precisa do agy 1.5.22 ou mais novo, logado.
- Grok: precisa do grok CLI em `%USERPROFILE%\.grok\bin` e logado. Se der timeout, rode de novo uma vez.
