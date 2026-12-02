# 04 — Escolhas de interface (UI)

Parte do [Design Guide Book](../README.md) do Comb Films.

- **Quadros hexagonais:** cards com recorte hexagonal (clip-path), prévia em vídeo ao passar o mouse, sem som, e clique que expande para o player completo.
- **Paginação-caleidoscópio:** a grade gira para revelar a leva seguinte; não existe barra de rolagem infinita. `prefers-reduced-motion` substitui a rotação por transição estática.
- **Filtros apenas por conteúdo:** tema (carros, robôs, humanos, animais, natureza, tecnologia, máquinas), cor e paleta, estilo de filmagem (noir, hiper-realismo), clima (chuva, sol, tempestade, catástrofe), ângulo (plano distante, macro, através do vidro) e iluminação (interno, noite, dia, indireta, artificial, neon).
- **Painel de chaves** cifradas (AES-GCM-256, Web Crypto) com botão de cadeado; corações salvos apenas localmente.

Cada novo padrão de interface documentado abaixo segue os cabeçalhos fixos do GOV.UK: Quando usar / Quando não usar / Como funciona / Pesquisa por trás.
