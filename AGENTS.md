# AGENTS.md — Prêmio Cripto

> Contexto para qualquer assistente de IA (Claude Code, Codex, Cursor, Gemini CLI…).
> Autor: João Carlos Bueno Abitante (Contador CRC-SP 320961/O-4).

## Identidade
- **Projeto:** Prêmio Cripto — monitor open-source de prêmio (spread %) de criptomoedas (BTC/USDT) entre exchanges globais e locais, em tempo real.
- **Repo:** github.com/joaoabitante/premioelisaofiscal
- **Domínio:** premio.elisaofiscal.net · **Hospedagem:** Vercel (Cloudflare só DNS, sem Workers/Pages)
- **Stack:** site estático; doação exclusivamente via LiveTip (nenhum outro meio).

## Como trabalhar
- Leia o `README.md` e o `CHANGELOG.md` deste projeto (se existirem) antes de qualquer mudança.
- O **GitHub é a única fonte da verdade**; a Vercel é espelho (deploy automático no push).
- Nunca faça deploy manual (`vercel --prod`) nem publique com árvore suja; nunca edite no painel da Vercel.
- Trabalhe em branch (`fix/descricao-curta`); commits atômicos (`fix:`, `chore:`, `seo:`).
- Mantenha o `CHANGELOG.md` atualizado a cada entrega (padrão de todos os projetos do autor).
- Nunca commite segredo; env vars vivem só na Vercel e o nome (sem valor) vai em `.env.example`.

## Princípios não-negociáveis
- **Privacidade/LGPD:** zero coleta de dado pessoal; ferramentas client-side não fazem requisição de rede em runtime; zero tracker/analytics de terceiros; `referrer: no-referrer`.
- **Dependências:** preferir solução estática e autocontida (single-file quando possível), sem CDN e sem framework desnecessário.
- **Linguagem:** pt-BR direto e concreto, sem buzzword; nunca prometer função que não existe.
- **SEO e segurança:** meta tags + OpenGraph + canonical + JSON-LD nas páginas públicas; headers no `vercel.json` (CSP restritiva, HSTS, nosniff, `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY`).
- **Acessibilidade:** `lang="pt-BR"`, contraste AA, foco visível, `alt`/`aria`.

## Regras completas
As regras operacionais completas de todos os projetos estão em `../AGENTS.md`
(raiz da pasta mãe Projetos) e o catálogo em `../projetos.json`. Se este repo
foi clonado fora da pasta mãe, este arquivo já cobre o essencial.

## Interface e aceitação de tecnologia

- Comece pelo TAM de Davis (1989). Deixe claro o que a pessoa consegue fazer, qual é o primeiro passo e como reconhecer o resultado.
- Use cores sólidas, tipografia legível ligada à identidade do projeto e rótulos curtos em português. Evite degradês decorativos, fontes genéricas repetidas entre marcas e jargão. Preserve escalas de dados e ilustrações funcionais.
- Aplique TAM2, TAM3 e UTAUT conforme o contexto. Mostre a utilidade para o trabalho real, reduza o esforço de aprendizado e ofereça ajuda no ponto de dúvida. Explique o tratamento de dados quando relevante.
- Teste a tarefa principal no celular e no computador, com teclado, foco visível, contraste e mensagens de erro que indiquem como corrigir.

## Como responder ao usuário

- Responda em português brasileiro, com linguagem direta, natural e tecnicamente precisa. Ajuste o nível de detalhe à pergunta.
- Comece pelo resultado ou pela decisão que o usuário precisa tomar. Corte elogios automáticos, frases promocionais, jargão desnecessário, emojis decorativos e repetições.
- Diferencie o que você verificou, o que o usuário informou e o que ainda é hipótese. Se houver dúvida relevante, diga qual evidência falta.
- Ao declarar uma tarefa concluída, indique a evidência mais útil, como o arquivo alterado, o teste executado ou o resultado observado. Distinga proposta, implementação, publicação e validação.
- Delimite o alcance de testes e auditorias. Informe o que ficou pendente e o impacto dessa limitação. Não generalize uma verificação parcial para o sistema inteiro.
- Antes de enviar, retire o que não muda a compreensão ou a decisão do usuário. Preserve ressalvas importantes, mesmo em respostas curtas.
