---
name: brave-do-marcelo
description: Use quando um cara da casa precisar olhar ou mexer no Brave do próprio Marcelo (sites logados, página que ele tá vendo, tarefa no navegador dele) pelas ferramentas do app "brave".
---

# Brave do Marcelo (extensão do Claude)

O app "brave" liga o cara da casa à extensão do Claude instalada no Brave do Marcelo (Perfil 1). Funciona com qualquer motor (Claude, Gemini, Grok) e não gasta cota do Claude: são só comandos pro navegador.

## Quando usar
- Só quando o Marcelo pedir uma tarefa no navegador dele, ou quando a tarefa precisar dos logins dele. Nunca por conta própria (ele não quer ninguém tomando controle do PC sem pedir).
- Pra pesquisa comum sem login, prefira a busca da casa ou o navegador embutido do app.

## Como usar
1. `tabs_context_mcp` com `createIfEmpty: true` cria (ou acha) o grupo de abas da casa. Trabalhe só nas abas desse grupo; nunca feche nem mexa nas abas pessoais dele.
2. `navigate`, `read_page`/`find`/`get_page_text` pra ler, `form_input` e `computer` (clique por ref) pra agir. Junte vários passos num `browser_batch`.
3. Screenshot (`computer` action screenshot) só quando a estrutura da página não bastar.
4. Feche as abas que abriu (`tabs_close_mcp`) quando terminar, a não ser que o Marcelo queira ver o resultado.

## Regras
- Não mexe no mouse nem no teclado do PC: o Marcelo continua usando o computador. Ele só não deve fechar as abas do grupo nem o Brave enquanto a tarefa roda; minimizado pode deixar a página lenta.
- Compra, envio, postagem, exclusão ou qualquer coisa irreversível: pare e peça o OK dele antes.
- Login, captcha ou código: peça pra ele fazer no Brave e continue depois.
- Se `list_connected_browsers` vier vazio, o Brave está fechado ou a extensão do Claude está desligada/deslogada: avise ele.
