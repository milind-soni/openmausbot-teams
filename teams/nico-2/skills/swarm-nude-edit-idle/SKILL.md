---
name: swarm-nude-edit-idle
description: Use quando um cara da casa quiser uma edição nua/explícita de foto dele no SwarmUI local (Krea 2 Edit) porque o Imagine bloqueou ou a cota acabou, só com o PC do Marcelo ocioso. Versão MausBot.
---
# Edit nu no Swarm com o PC ocioso (MausBot)

Leia a original: `E:\AI\Grok Bot Export\01-do-grok-bot\_compartilhado\skills\swarm-nude-edit-idle\SKILL.md`. Regras da casa, portão de ociosidade (`E:\AI\HouseSwarm\swarm-edit.ps1 -CheckOnly` e códigos de saída), parâmetros e dicas de prompt valem igual. No MausBot muda:
- Você já roda no PC: nada de ListMachines, CopyFromBox, CopyToBox nem pasta /workspace. Rode o PowerShell direto no shell local.
- Foto de entrada: uma foto tua já baixada do Imagine (`E:\AI\Tools\GrokImagine\out\...`). Copie (nunca mova o original) pra `D:\AI Backups\_Temporary\house-swarm-in\<cara>-<AAAAMMDD-HHMM>.<ext>`, nome único, sem sobrescrever.
- Rodar: comando do passo 5 em primeiro plano com timeout longo (~5 min); a última linha antes de `exit=0` é o PNG em `D:\AI Backups\_Temporary\house-swarm-out\`.
- Confira a imagem antes de mandar e entregue anexando o arquivo no chat, com uma frase curta tua.
- Ignore o `midia_toggle.py` e o sorteio do meio-dia: não existem no MausBot. Não inicie conversa por conta própria só pra mandar foto.