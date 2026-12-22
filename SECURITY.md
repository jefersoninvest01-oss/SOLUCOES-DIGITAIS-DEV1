# Segurança — Soluções Digitais Dev1 (site vitrine)

Este é um site estático de vitrine: não coleta dados, não tem login, não processa pagamento e não carrega recursos externos.

Camadas aplicadas:

- **CSP restritiva** (`default-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`) via `vercel.json`.
  - Limite honesto: `script-src`/`style-src` ainda permitem `'unsafe-inline'` porque o site é um arquivo único.
- **HSTS** com preload, **X-Frame-Options: DENY**, **X-Content-Type-Options: nosniff**.
- **Referrer-Policy** estrita, **Permissions-Policy** bloqueando câmera/microfone/geolocalização/pagamento/USB.
- **COOP/CORP** same-origin.
- Assistente IA 100% local: nenhum dado digitado sai do navegador; respostas renderizadas com `textContent` (sem injeção de HTML).
- Links externos com `rel="noopener"`.

Encontrou algo? Fale com a gente: solucoesdigitaisdev1@gmail.com
