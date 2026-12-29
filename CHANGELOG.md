# 📋 Log de atualizações

## 2026-12-29 · Documentação interna

- O `AGENTS.md` orienta a distinguir resultados verificados, hipóteses e pendências nas respostas ao usuário.

## 2026-12-29 · Identidade visual

- Atualiza o favicon e os ícones de atalho para facilitar a identificação em abas e favoritos.

## 2026-12-29 · Compartilhamento

- Atualiza a imagem de 1200 × 630 pixels e as descrições para Open Graph e X.

## 2026-12-29 · Interface

- Cores sólidas, revisão de legibilidade e orientação inicial para a tarefa principal.

Todas as mudanças relevantes do **Prêmio Cripto** são registradas aqui.
O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/) e o versionamento é [SemVer](https://semver.org/lang/pt-BR/).

## [Não publicado]

- Distingue valores brutos e líquidos, taxas e horário da atualização.

### Corrigido
- Sincronizar a página publicada com o HTML da raiz no build da Vercel. O site passa a receber as duas correções da calculadora.
- Suspender o cálculo e indicar os campos monetários inválidos.
- Limpar a comparação quando custo e alienação ficam vazios ou zerados.

## [1.6.1] — 2026-11-02

### Corrigido
- `robots.txt` e `sitemap.xml` estavam na raiz do repositório, fora de `public/` (o `outputDirectory` da Vercel): no ar respondiam 404. Agora são publicados.

### Segurança
- Cabeçalhos HTTP no `vercel.json` (a Vercel ignora o `_headers`, que foi removido): CSP com as mesmas exchanges liberadas em `connect-src` e `frame-ancestors 'none'`, HSTS, nosniff, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, Permissions-Policy e COOP/CORP. Até aqui o site no ar respondia só com o HSTS padrão da plataforma.
- `connect-src` continua liberando `cdn.jsdelivr.net`: é de lá que vem a tabela de câmbio reserva (`@fawazahmed0/currency-api`).

## [1.6.0] — 2026-07-10

### Adicionado
- **Prêmio Brasil (BTC e USDT)** em destaque nos tiles: maior prêmio em exchanges BRL vs mediana global USD, com a fórmula explícita *(BRL÷FX − global)÷global*
- Contador **≥ 5% contínuo (Brasil)**: quanto tempo o prêmio de uma exchange BR ficou sem cair abaixo de 5% (memória da aba; meta visual de 1 h)
- Preset de alerta **5% (Brasil)** + filtro “só exchanges do Brasil (BRL)”
- USDT: se nenhuma global cotar USDT/USD, referência global = **1,00 USD** (stablecoin)
- FAQ “Como calcular o prêmio do Bitcoin (e do USDT) no Brasil?” — alinhado à definição pública de prêmio BR (ferramenta de monitoramento, **não** mercado de previsão)

## [1.5.2] — 2026-07-10

### Segurança
- `.gitignore` reforçado: `.env*`, chaves, `.claude/` / `.cursor/` / `.grok/`, `.wrangler/`, temporários de teste
- Pasta `.claude/` removida do versionamento (config de IDE/agente não deve ir ao GitHub)
- Novo [SECURITY.md](SECURITY.md) e checklist acionável: [docs/CHECKLIST-SEGURANCA-GITHUB.md](docs/CHECKLIST-SEGURANCA-GITHUB.md)

## [1.5.1] — 2026-07-10

### Alterado
- Calculadora de IR: **R$** como moeda oficial da apuração (inputs com prefixo R$, formatação `R$ 1.234,56`)
- Ao lado de cada resultado monetário, **$** (dólar) apenas para comparação, convertido pelo câmbio USD/BRL ao vivo do painel
- Texto de comparação e dica de câmbio atualizados para deixar claro: IR em reais; $ é só referência

## [1.5.0] — 2026-07-09

### Adicionado
- **Calculadora tributária de ganho de capital** (pessoa física, pt-BR), lado a lado:
  - **Exchange nacional**: isenção se o total de alienações de cripto no mês for ≤ R$ 35.000; acima disso, IR progressivo de 15% a 22,5% (GCAP / DARF 4600)
  - **Exchange no exterior**: sem isenção de R$ 35 mil; alíquota fixa de **15%** sobre o ganho líquido (Lei 14.754/2023), com campo para compensar prejuízos do ano
- Botão **“Preencher com janela de arb”** usa preços ao vivo do ativo selecionado (compra no menor prêmio → venda no maior)
- FAQ sobre IR nacional × exterior e links oficiais (RFB alíquotas, operações não sujeitas, GCAP, IN 1.888, Planalto)
- Aviso explícito: ferramenta educativa — não é consultoria fiscal; MP 1.303/2025 (vigência encerrada) **não** entra no cálculo

## [1.4.1] — 2026-07-09

### Segurança e privacidade
- Auditoria completa de metadados/perfilamento com correções:
  - Headers de segurança servidos pelo edge (`_headers`): CSP com `frame-ancestors 'none'`, `X-Frame-Options`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, COOP/CORP e HSTS
  - `Permissions-Policy` com opt-out explícito das APIs de perfilamento por anúncios do navegador (Topics, FLoC, ad-auction) e de sensores/câmera/microfone/geolocalização
  - Telemetria NEL/Report-To injetada pela CDN **cancelada** (`max_age: 0`)
  - `rel="noreferrer"` e `Referrer-Policy` também na versão com servidor, que agora responde com os mesmos headers de endurecimento
- Novo [PRIVACY.md](PRIVACY.md): modelo de ameaças honesto — o que o projeto coleta (nada), o que terceiros inevitavelmente veem (IP/Origin) e como o visitante zera até isso (VPN/Tor/DoH/arquivo local)

## [1.4.0] — 2026-07-09

### Adicionado
- **12 novas exchanges**:
  - 🇧🇷 Brasil Bitcoin e Bity (BitPreço)
  - 🇯🇵 bitbank e bitFlyer*
  - 🇹🇷 BtcTurk*
  - 🇰🇷 Coinone*
  - 🇮🇳 CoinDCX
  - 🇿🇦 Luno*
  - 🇨🇱 Buda*
  - 🇦🇺 BTC Markets
  - 🌐 Gemini e Bitstamp* (globais de referência)

  *\* só na versão com servidor — a API não permite chamadas diretas do navegador (CORS)*
- Novas moedas com câmbio automático: JPY, TRY, INR, ZAR, CLP e AUD
- Log de atualizações: `CHANGELOG.md` + modal "📋 atualizações" no rodapé do site

## [1.3.0] — 2026-07-09

### Adicionado
- Site publicado em [premio.elisaofiscal.net](https://premio.elisaofiscal.net) (Cloudflare Workers, deploy automático no push)
- SEO completo: title/description otimizados, canonical, Open Graph + Twitter Card com imagem, JSON-LD (schema.org), seção FAQ indexável, `robots.txt` e `sitemap.xml`
- Detector de bloqueio de CORS: distingue "API fora do ar" de "exchange bloqueou esta origem", com aviso na tabela

### Corrigido
- Deploy no Cloudflare Workers (`.assetsignore` impedindo upload do `node_modules` de build)

## [1.2.0] — 2026-07-09

### Adicionado
- Tile **"Janela de arbitragem"** com o spread total e a direção compre X → venda Y
- Prêmios em pills verde/vermelho com setas ▲▼
- Sparklines de tendência (3 h) por exchange na tabela
- Barra de progresso do ciclo de coleta, toasts de alerta e skeleton loading
- Acessibilidade: `:focus-visible`, `prefers-reduced-motion`, melhorias mobile

## [1.1.0] — 2026-07-09

### Adicionado
- **Versão anônima 100% navegador** (arquivo único): zero armazenamento, CSP restringindo conexões às APIs listadas, requisições sem referrer/credenciais/cache
- Doação via [LiveTip](https://livetip.gg/libertcontador)

## [1.0.0] — 2026-07-09

### Adicionado
- Lançamento: monitor de prêmio (spread %) entre exchanges globais e locais em tempo real
- Backend Node.js sem dependências (proxy/cache + SSE + histórico 24h/7d persistente)
- Tabela ordenada por prêmio, gráfico multi-série, alertas configuráveis, prêmio líquido com taxas editáveis, indicador de exchange instável/offline
