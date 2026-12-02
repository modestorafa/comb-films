# ADR-001: Nome do projeto — "Comb Films"

**Data:** 2026-12-02
**Status:** aceito

## Contexto

O agregador (protótipo "FRAME") precisava de nome final. Candidatos anteriores rejeitados por colisão: **FilmShots** (app de metadados de fotografia analógica "Film Shots" existe desde 2020; filmshots.com registrado), **MovieShots** (MovieShots.io vende clipes de filme como colecionáveis digitais), **Colmeia** (ColmeIA, startup brasileira de IA de atendimento avaliada em ~R$440 milhões; 445 repositórios com "colmeia" no nome).

## Alternativas consideradas

- CombShot: colide foneticamente com termo adulto (risco de filtro SafeSearch e rejeição institucional); resultados de busca já ocupados por handles de jogos.
- Kaleidoshot / Kaleidofilms / Honeyfilms: sem colisão verificada, mas o trocadilho duplo do Comb Films é mais rico.
- Comb Film (singular): rejeitado. O trocadilho só existe no plural ("comb through films", "combine films"); a fala natural pluraliza o nome de qualquer jeito ("no Comb Films achei..."), o que, com o nome singular, mandaria o usuário a um endereço que não existe; e "comb film" no singular lê como "película sobre o pente". Não há estatística publicada sobre taxa de erro de digitação plural vs. singular em marcas e handles; a heurística de rótulos de navegação (plural quando a categoria guarda vários itens, singular quando um) favorece o plural, já que o agregador guarda muitos filmes. O risco residual de digitação é neutralizado registrando as duas grafias quando o domínio pago for comprado (combfilm.com, .app e .io também livres em 2/12/2026).

## Decisão

**Comb Films** (plural), trocadilho triplo: "comb through films" (peneirar filmagens é o ato central), "combine films" (unir planos para criar filmes é o objetivo) e honeycomb (o favo; na colmeia o esforço compartilhado produz o mel em cada célula).

Verificação de colisão limpa em 2/12/2026: zero resultados na web como empresa/app/software (buscas em inglês e português), zero repositórios no GitHub, domínios combfilms.com/.app/.io/.org e comb-films.com livres.

## Consequências

- E-mails de parceria assinados como "The Comb Films team".
- Hospedagem gratuita por ora (GitHub Pages / Codeberg Pages); domínio próprio comprado somente com as primeiras doações, com registro defensivo das duas grafias (combfilms e combfilm).
- Endereços gratuitos: **combfilms.js.org** (verificado livre na lista oficial do js.org em 2/12/2026; reivindicação via pull request quando o site estiver no ar) e **combfilms.eu.org** (solicitação aberta ao EU.org em 2/12/2026; aprovação em semanas ou meses).
- Conceito visual da colmeia (favo, hexágonos, caleidoscópio) permanece.
