# Comb Films

Agregador de filmagens com licença livre e aberta, feitas por humanos, para alimentar cineastas e criadores de conteúdo a criar com qualidade e exuberância de nível humano. Projeto do ecossistema BRICS-Y: alimenta o Estúdio de Reels (pasta 02-material) e é também um lançamento open source independente, financiado por doações, sem publicidade e sem paywall na agregação.

**Status: pré-release.** Arquivo único, local-first, funciona offline, sem telemetria.

## Documentação

- [Design Guide Book](docs/design-guide/01-name-and-inspiration.md) — nome, inspiração, raciocínio de design, escolhas de UI e UX, acessibilidade e manutenção por release
- [Decision records](docs/decisions/) — cada decisão do projeto, numerada, com alternativas consideradas
- [Privacidade](docs/privacy/) — política LGPD/GDPR em 4 línguas BRICS (em preparação)
- [i18n](docs/i18n/) — strings da interface em PT / EN / 中文 / Русский

## Princípios

1. Acessibilidade é princípio fundador, não recurso: mantida e re-checada a cada release (guia 06), e declarada visivelmente no app.
2. Chaves de API cifradas em repouso (AES-GCM-256 via Web Crypto); nunca em texto plano.
3. CSP restritiva; nenhum código, fonte ou script externo; fontes OFL embutidas.
4. SHA-256 do arquivo publicado a cada release (CHANGELOG + release notes).

## Licença

GPL-3.0 (confirmação final pendente).
