# Changelog

Formato baseado em Keep a Changelog. Toda release publica o SHA-256 de `frame.html` junto do item correspondente.

## [Unreleased]

### Planejado (v1 do Comb Films)

- Rebrand completo do protótipo FRAME: logo hexagonal, quadros de exibição em favo (clip-path hexagonal), paginação-caleidoscópio no lugar da rolagem infinita (com fallback estático para `prefers-reduced-motion`).
- Formulário de doação voluntária com destino verificável (campo "adicione mais mel" para preservação de abelhas).
- Hospedagem gratuita: GitHub Pages (`modestorafa.github.io/comb-films`) ou Codeberg Pages; domínio próprio comprado somente com as primeiras doações.
- Endereço gratuito: combfilms.js.org (verificado livre na lista oficial do js.org em 2/12/2026; pedido via pull request quando o site estiver no ar). Solicitação de combfilms.eu.org aberta junto ao EU.org (aprovação leva semanas ou meses).

## [0.1.0] — protótipo FRAME

- Protótipo v2: grade masonry, prévia em vídeo ao passar o mouse, filtros por tema, cor/paleta, estilo de filmagem, clima, ângulo e iluminação; download direto na resolução escolhida ou redirecionamento ao host original.
- 35 clipes de semente (Dareful + Pexels); Pixabay fica fora do primeiro release (acesso automatizado bloqueado; parceria via e-mail após o lançamento).
- Chaves de API cifradas em repouso (AES-GCM-256, PBKDF2-SHA-256, 310.000 iterações) com migração única de chaves legadas.
- CSP adicionada ao arquivo.
- SHA-256 do protótipo: b8ad51bde52af259e769ad02bc2dbfe400540d5d748c0c9f3e06bb67188460ec
