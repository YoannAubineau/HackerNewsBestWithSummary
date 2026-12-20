---
article_fetched_at: '2026-12-20T02:57:21.410771Z'
attempts: 0
content_source: extracted
discussion_comment_count: 223
discussion_fetched_at: '2026-12-20T02:57:19.262722Z'
error: null
guid: https://news.ycombinator.com/item?id=50971112
hn_item_id: 50971112
hn_url: https://news.ycombinator.com/item?id=50971112
is_ask_or_show_hn: false
llm_input_tokens: 18571
llm_latency_ms: 9098
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1071
our_published_at: '2026-12-20T02:27:51Z'
rewritten_title: Les tarifs de l'API Claude d'Anthropic ne sont pas compétitifs comparés
  à ses concurrents
source_published_at: '2026-12-19T22:47:07Z'
status: summarized
summarized_at: '2026-12-20T02:57:48.331998Z'
title: Don't pay Claude API rates
url: https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html
---

## Résumé de l'article

Un analyse comparative des tarifs des API d'IA montre que les modèles Claude d'Anthropic sont significativement plus coûteux que leurs alternatives pour un rendement similaire ou inférieur. L'auteur, basant son étude sur l'Intelligence Index d'Artificial Analysis, constate que seul Claude Fable 5.2 se situe sur la frontière de Pareto, tandis que tous les autres modèles Claude sont surpassés en termes de rapport coût-performance par des modèles concurrents, notamment ceux d'OpenAI.

- Anthropic facture le même prix par token qu'OpenAI ($40/M en entrée, $8/M en sortie), mais les modèles Claude consomment beaucoup plus de tokens pour accomplir les mêmes tâches, creusant l'écart des coûts réels
- En visualisant les coûts à l'échelle linéaire plutôt que logarithmique, les différences de prix deviennent claires : pour les budgets entre $0,25 et $25 par tâche, OpenAI offre le meilleur rapport intelligence/coût
- Claude Fable 5.2 coûte 4,3 fois plus cher que GPT-6.3 Astra pour un gain de seulement +0,74 points d'intelligence selon l'index
- L'auteur recommande aux utilisateurs payant les tarifs de l'API Anthropic d'envisager de passer à des alternatives concurrentes offrant de meilleures performances pour moins cher
- Le texte critique aussi les visualisations logarithmiques dans les benchmarks publics, appelant à des graphiques linéaires et des données brutes pour permettre une meilleure prise de décision

## Discussion sur Hacker News (223 commentaires)

**Avis positifs** :
- Les modèles concurrents (DeepSeek, Gemini Neon, GLM) offrent un rapport qualité-prix nettement supérieur, avec des performances comparables à Opus pour une fraction du coût.
- Les modèles open-source locaux (Qwen 35B, DeepSeek Flash) deviennent suffisamment compétents pour la plupart des tâches, rendant l'API Anthropic économiquement injustifiable.
- Les tarifs des abonnements Claude sont fortement subventionnés par rapport aux prix API; les utilisateurs des plans mensuels paient jusqu'à 30x moins que ceux utilisant l'API.
- Le coût cumulé du matériel pour l'inférence locale ou l'utilisation d'un intermédiaire API comme OpenRouter se rentabilise rapidement pour les entreprises utilisant massivement les modèles.
- Anthropic renforce le verrouillage (Claude Code fermé, refus de certaines tâches) plutôt que d'améliorer le rapport qualité-prix, forçant les clients à chercher des alternatives.

**Avis négatifs** :
- Les benchmarks publics (Artificial Analysis) sont sujets à la manipulation et ne reflètent pas les performances réelles en tâches concrètes; les évaluations personnalisées manquent de rigueur et d'scalabilité.
- Pour les tâches spécialisées (UI/design, recherche), Claude conserve un avantage perceptible que les concurrents n'ont pas comblé malgré les prix inférieurs.
- L'infrastructure locale ou via des tiers introduit une complexité opérationnelle, des coûts cachés et des dépréciations d'actifs; pour de nombreux usages, les tarifs API restent plus rentables que posséder du matériel.
- Les données de benchmarks du post sont limitées et ne prouvent pas une supériorité généralisée des modèles concurrents; l'argument repose sur des comparaisons étroites.
- Le coût total de propriété des solutions locales (gestion, maintenance, énergie, obsolescence) n'est pas compensé pour les petites organisations ou utilisateurs individuels.

**Top commentaires** :

- [seizethecheese](https://news.ycombinator.com/item?id=50971540) : Good analysis but it’s based on Artificial Analysis’s cost per task metric. What is a “task”? It’s a benchmark question. So the cost metric here doesn’t reflect reality for at least four reasons: 1. Models have “benchmark awareness” and will try harder if the question looks like a benchmark. 2. Mod…
- [LeoPanthera](https://news.ycombinator.com/item?id=50972384) : I wrote a trivial script that lists only LLMs which have the highest Artificial Analysis score among all models that cost the same or less. It uses OpenRouter pricing, so it doesn't necessarily apply to direct pricing, and it does vary from day to day, but right now the results are: Using intellige…
- [kylec](https://news.ycombinator.com/item?id=50971450) : The price difference between the monthly plans and the usage pricing is insane. I burn through my account’s Fable usage so fast and I’ve looked at the usage pricing, but it’s a non-starter. I’ve just signed up for multiple monthly plans instead, I pay WAY less than I would paying for the usage, my…

---

[Article original](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) · [Discussion HN](https://news.ycombinator.com/item?id=50971112)
