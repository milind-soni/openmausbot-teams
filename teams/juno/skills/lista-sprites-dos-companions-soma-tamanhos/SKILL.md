---
name: lista-sprites-dos-companions-soma-tamanhos
description: Lista sprites dos companions, soma tamanhos e cria pasta comp
---

# Lista sprites dos companions, soma tamanhos e cria pasta comp

A workflow saved from a run in chat. Run it with the run_workflow tool (name "lista-sprites-dos-companions-soma-tamanhos"), putting values from the request in its args. Where that tool isn't available, do these steps in order with the values in workflow.json beside this file; a step marked as your judgement is yours to do well, the rest repeat exactly.

1. Command: Run ls "~/OpenBot/Shared/companions/sprites/" `ls "~/OpenBot/Shared/companions/sprites/"; for d in ~/OpenBot/Shared/companions/sprites/*/`
2. Command: Run "$LOCALAPPDATA/Programs/Python/Python313/python.exe" -c " `cd "~/OpenBot/Shared/companions/sprites/tomas/anim/" && "$LOCALAPPDATA/Programs/Python/Python313/python.e`
3. Command: Run for e in neutro pensando feliz ironico timido surpreso tris… `cd "." && for e in neutro pensando feliz ironico timido surpreso triste apaixonado safado bravo; do cp "~`
4. Command: Run ls -la *.webp *.png 2>/dev/null | awk '{s+=$5 `cd "." && ls -la *.webp *.png 2>/dev/null | awk '{s+=$5; print $5, $9} END {print s}'`
5. Command: Run mkdir -p comp `cd "." && mkdir -p comp && "$LOCALAPPDATA/Programs/Python/Python313/python.exe" -c "`
6. Command: Run ls comp `cd "." && ls comp && cat > comp.py <<'EOF'`
