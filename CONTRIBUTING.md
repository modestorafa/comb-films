# Como contribuir

## Checklist obrigatório de release (padrão BRICS-Y)

Todo PR que vira release precisa passar por:

- [ ] Acessibilidade re-checada: navegação por teclado, contraste WCAG AA, rótulos ARIA, `prefers-reduced-motion` respeitado.
- [ ] CSP intacta: nenhum código, fonte ou dependência externa nova.
- [ ] Chaves continuam cifradas; nada voltou a texto plano.
- [ ] SHA-256 do arquivo publicado no CHANGELOG.
- [ ] Design Guide Book atualizado sempre que uma escolha mudar.
- [ ] Sem identificadores de sessão ou dados pessoais no código.
- [ ] Fontes apenas de licença aberta (OFL), embutidas.

## Estilo de documentação

Cada padrão de interface em `docs/design-guide/04` usa cabeçalhos fixos, no formato do GOV.UK Design System: **Quando usar**, **Quando não usar**, **Como funciona**, **Pesquisa por trás**. Cada decisão nova vira um ADR numerado em `docs/decisions/` (contexto, alternativas consideradas, decisão, consequências).
