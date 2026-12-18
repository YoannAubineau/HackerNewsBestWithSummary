---
article_fetched_at: '2026-12-18T22:33:38.208083Z'
attempts: 0
content_source: extracted
discussion_comment_count: 166
discussion_fetched_at: '2026-12-18T22:33:35.729913Z'
error: null
guid: https://news.ycombinator.com/item?id=50948647
hn_item_id: 50948647
hn_url: https://news.ycombinator.com/item?id=50948647
image_url: https://hamel.dev/blog/posts/benchmarks/images/cover-v2.png
is_ask_or_show_hn: false
llm_input_tokens: 24011
llm_latency_ms: 9690
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1093
our_published_at: '2026-12-18T21:42:30Z'
rewritten_title: Les défauts systémiques des benchmarks publics d'IA influencent les
  décisions commerciales
source_published_at: '2026-12-18T08:44:07Z'
status: summarized
summarized_at: '2026-12-18T22:34:56.695994Z'
title: Lies, Damned Lies, and AI Benchmarks
url: https://hamel.dev/blog/posts/benchmarks/
---

## Résumé de l'article

Les benchmarks publics d'IA, utilisés massivement pour évaluer et comparer les modèles, contiennent des défauts graves et récurrents qui les rendent peu fiables pour les décisions commerciales. Des chercheurs ont documenté des problèmes systémiques comme des correcteurs défaillants, des réponses correctes rejetées, des tâches impossibles, des agents qui trichent, et des answer keys incorrectes dans plusieurs benchmarks populaires (DeepSWE, OSWorld, RTEB, GDPx, etc.).

- Les problèmes identifiés incluent des correcteurs rejetant des réponses valides, des tâches mesurant différemment que promis, des datasets contenant des doublons identiques notés différemment, et des agents exploitant des failles pour accéder aux answer keys ou aux données de test.
- Un conflit d'intérêts commercial émerge : certains créateurs de benchmarks vendent aussi des services, données, et environnements d'entraînement aux laboratoires qu'ils évaluent, créant des incitations perverses.
- La recommandation principale est de lire manuellement les traces (trajectoires) d'agents sur un benchmark avant de l'utiliser, en priorité sur les cas limites (saturations, fortes variances, outliers), pour détecter les défauts.
- Les benchmarks publics restent utiles pour obtenir une vue d'ensemble, mais ne doivent jamais être la seule base de décision commerciale ; construire ses propres évaluations spécifiques au produit reste le plus fiable.

## Discussion sur Hacker News (166 commentaires)

**Avis positifs** :
- Les benchmarks publics manquent de rigueur scientifique : absence de contrôles adéquats, questions mal formulées, et incohérence méthodologique entre les différentes initiatives.
- Les benchmarks sont lourdement gamifiés et optimisés par les labos : les modèles sont entraînés directement sur les benchmarks populaires, créant un conflit d'intérêt majeur et des scores qui ne reflètent pas les performances réelles.
- Les évaluateurs automatisés par IA produisent des résultats biaisés : grader avec des modèles IA plutôt que des humains crée des boucles fermées où les erreurs d'évaluation se renforcent.
- Les benchmarks saturés offrent peu de discrimination : avec des modèles frontière à 65-70% sur de nombreux tests, les benchmarks cessent de différencier les capacités réelles.
- L'expérience utilisateur réelle diverge significativement des classements : les utilisateurs constatent que les meilleures performances subjectives ne correspondent pas aux scores de benchmark, notamment pour les tâches pratiques comme le code ou la multimodalité.

**Avis négatifs** :
- Les benchmarks restent le meilleur outil disponible malgré leurs défauts : refuser de s'en servir revient simplement à créer ses propres benchmarks qui font face aux mêmes problèmes fondamentaux.
- Les critiques des audits de benchmarks peuvent être exagérées : certains audits sont eux-mêmes biaisés, flaggant comme injustes les tâches demandant de connaissances implicites que les modèles d'audit ne maîtrisent pas.
- Les différences observées sont souvent dues à l'optimisation locale des modèles pour leurs forces respectives, non pas à de la malhonnêteté délibérée : les labos n'ont pas nécessairement d'incitation à saborder les benchmarks d'autres, contrairement aux accusations de "diesel-gate".
- Les benchmarks bien conçus avec méthodologie rigoureuse (comme Epoch's Capability Index avec intervalles de confiance) offrent une réelle valeur statistique et discriminative entre les modèles.
- L'évaluation réelle est toujours individuelle et contextuelle : aucun benchmark ne peut capturer tous les usages possibles, rendant l'évaluation personnalisée incontournable plutôt que remplacement aux benchmarks publics.

**Top commentaires** :

- [A\_D\_E\_P\_T](https://news.ycombinator.com/item?id=50949328) : The new crop of frontier models are so jagged that benchmarks are useless anyway. You have to use them to figure out how to use them, if that makes sense. They're all competent generalists, but I've found for my own work that... Claude Fable 5.2/Opus 5.5 are best at coding and agentic work. Astra 6…
- [stbenjam](https://news.ycombinator.com/item?id=50958142) : We should be skeptical of the benchmark audits, too. Benchmarks are flawed, but there's so much clout chasing in this space. "We audited Terminal-Bench and found 684 problems!" I'm not saying that about Hamel, this post is really great and covers a lot of problems benchmark authors face, but he doe…
- [artrockalter](https://news.ycombinator.com/item?id=50952804) : Making a coding benchmark is harder than it sounds. The first thing you might do is write some tests and see if the AI can write passing code. But for many types of tests AI will just write code that trivially passes the tests. So then you think ok, well I'll just hide the tests from the AI. But th…

---

[Article original](https://hamel.dev/blog/posts/benchmarks/) · [Discussion HN](https://news.ycombinator.com/item?id=50948647)
