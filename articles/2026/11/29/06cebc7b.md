---
article_fetched_at: '2026-11-29T23:32:42.432144Z'
attempts: 0
content_source: extracted
discussion_comment_count: 59
discussion_fetched_at: '2026-11-29T23:32:37.350657Z'
error: null
guid: https://news.ycombinator.com/item?id=50685643
hn_item_id: 50685643
hn_url: https://news.ycombinator.com/item?id=50685643
image_url: https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png
is_ask_or_show_hn: false
llm_input_tokens: 6362
llm_latency_ms: 8303
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 940
our_published_at: '2026-11-29T23:23:11Z'
rewritten_title: Schémas de calcul matriciel en basse précision émulant FP64 avec
  INT8, FP8 et FP4
source_published_at: '2026-11-29T06:58:25Z'
status: summarized
summarized_at: '2026-11-29T23:32:59.198144Z'
title: FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have
url: https://arxiv.org/abs/2609.37693
---

## Résumé de l'article

Un article de recherche présente une famille de schémas basés sur le schéma Ozaki II, qui émulent les calculs matriciels en double précision (FP64) en utilisant des formats de basse précision (INT8, FP8, FP4) via l'arithmétique modulaire. Les auteurs formalisent le choix de schéma comme un problème combinatoire visant à minimiser le nombre d'opérations GEMM en basse précision.

- La méthode unifie les variantes existantes (Ozaki II pour INT8, FP8) et génère les premiers schémas FP6, réduisant le nombre d'opérations requises
- Les schémas dérivés incluent des bornes théoriques inférieures sur le nombre de GEMM nécessaires pour chaque format et dimension
- Implémentés sur GPU Blackwell, les schémas INT8, FP8 et FP4 surpassent les calculs natifs FP64, jusqu'à 83× plus rapides sur le GPU B300
- L'approche est applicable à tous les formats actuels de GPU avec des précisions et accumulateurs variables

## Discussion sur Hacker News (59 commentaires)

**Avis positifs** :
- L'article résout un problème réel : les GPU modernes (Blackwell) sont optimisés pour l'IA basse précision mais catastrophiques en FP64, domaine crucial pour le calcul scientifique et l'électronique (équations différentielles raides, matrices mal conditionnées, stabilité numérique).
- L'approche par modularité arithmétique (Théorème des restes chinois) est élégante et permet de réutiliser les unités tensor rapides existantes pour obtenir des résultats exact en haute précision.
- Les cas d'usage scientifiques sont légitimes et bien documentés : simulations quantiques de systèmes à trois corps, physique de précision extrême, SPICE et systèmes d'électronique complexes ne peuvent pas accepter les approximations basse précision.
- L'accélération matérielle mixte (GPU + CPU multicœur) devient financièrement attractive comparée aux supercalculateurs, même si elle nécessite optimisation logicielle par application.

**Avis négatifs** :
- Le ratio d'accélération de 83× peut être trompeur : il divise une performance quasi-nulle native par une performance logicielle, rendant le nombre peu significatif pour évaluer l'utilité pratique réelle.
- L'article omet des détails critiques : gestion des exposants FP64 complets, exceptions en virgule flottante, underflow/overflow—sans lesquels les résultats risquent d'être incorrects ou les gains annulés par la gestion d'exceptions.
- La généralisabilité est douteuse : atteindre les 83× speedup nécessiterait réécrire les couches logicielles de haut niveau problem-par-problem pour maintenir les valeurs dans des limites acceptables, ce qui augmente drastiquement les coûts de développement.
- Pour les calculs FP64 réels, des solutions plus simples (CPU Zen 5, GPU Intel Battlemage avec meilleur rapport prix/performance FP64) pourraient être financièrement plus efficaces que l'optimisation complexe sur Blackwell.
- Le papier est réputé difficile à lire, soulevant des questions sur la rigueur scientifique de sa présentation.

**Top commentaires** :

- [adrian\_b](https://news.ycombinator.com/item?id=50687099) : On modern NVIDIA GPUs, both consumer and datacenter, any software implementation of FP64 computations will be much faster than the hardware FP64, because the hardware has 1:64 FP64:FP32 throughput. Simple implementations of the FP64 operations with FP32 will result in a speed of up to 4 times great…
- [nukanse](https://news.ycombinator.com/item?id=50686213) : It should be possible to replace a small tree of neurons with a smaller set of functions that back propagate more efficiently and are cheaper to calculate meanwhile using less ram/cpu per computation. It's not probable that our first shoot in the dark with neurons got the optimal math structure. Wh…
- [lucamark](https://news.ycombinator.com/item?id=50686698) : TL;DR: The problem is that modern AI GPUs -e.g., NVIDIA's Blackwell series - are fast at low-precision math \(FP4, FP6, FP8, INT8\) used for AI, but terrible at high-precision math \(FP64\) needed for scientific computing. So, they formulated a combinatorial optimization method to unify tricks that bre…

---

[Article original](https://arxiv.org/abs/2609.37693) · [Discussion HN](https://news.ycombinator.com/item?id=50685643)
