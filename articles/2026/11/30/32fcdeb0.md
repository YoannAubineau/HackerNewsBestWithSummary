---
article_fetched_at: '2026-11-30T17:53:26.504227Z'
attempts: 0
content_source: extracted
discussion_comment_count: 121
discussion_fetched_at: '2026-11-30T17:53:19.234776Z'
error: null
guid: https://news.ycombinator.com/item?id=50699217
hn_item_id: 50699217
hn_url: https://news.ycombinator.com/item?id=50699217
image_url: https://weights-as-code.pages.dev/og.png
is_ask_or_show_hn: false
llm_input_tokens: 10036
llm_latency_ms: 9529
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 947
our_published_at: '2026-11-30T17:08:40Z'
rewritten_title: Un modèle de langage dont les poids initiaux sont générés par code
  écrit par une IA
source_published_at: '2026-11-30T13:00:19Z'
status: summarized
summarized_at: '2026-11-30T17:53:51.816719Z'
title: I built an LLM where Gemini 4 wrote the initial weights as code (97% of bytes)
url: https://weights-as-code.pages.dev/
---

## Résumé de l'article

Des chercheurs ont créé un modèle de langage où Gemini 4 génère directement 97 % des poids du réseau sous forme de tables de statistiques compilées, sans utiliser la descente de gradient. Le modèle combine ces tables figées avec un réseau entraînable de 103 millions de paramètres, et permet des mises à jour de connaissances continu via une couche d'édition externe sans nécessiter d'entraînement.

- La technique, appelée programmation de l'espace des poids (WSP), transforme 31,8 milliards de jetons de corpus en 7,96 Gio de tables creuses sans aucune étape de gradient
- Sur 10 milliards de jetons d'entraînement sur un GPU, le modèle atteint une perplexité de 46,4 (11 % inférieure à un modèle sans tables) et améliore la précision de 1,2 point sur dix tâches
- La couche d'édition mémorise correctement 99,9 % des modifications sur 10 000 faits WikiBigEdit en 12 ms par fait, sans gradient, tandis que l'ajustement fin traditionnel n'en retient que 36,3 %
- Les tables peuvent être filtrées en gardant seulement les entrées les plus fréquentes, améliorant les performances sans réentraînement
- L'approche permet l'inspection et la suppression des faits stockés par un humain ou une IA, contrairement aux méthodes basées sur la descente de gradient qui oublient les anciens faits

## Discussion sur Hacker News (121 commentaires)

**Avis positifs** :
- Approche innovante remplaçant l'extraction manuelle de features par une LLM, comparable à la distillation de données traditionnelle mais automatisée
- Résultats intéressants : gains de perplexité significatifs et capacité de l'LLM à générer du code fonctionnel pour initialiser les poids sans entraînement graduel
- Continuité conceptuelle élégante avec l'architecture von Neumann et les programmes auto-modifiants, illustrant comment 'les instructions sont des données'
- Potentiel pour des mises à jour rapides de connaissances factuelles sans réentraînement complet du modèle

**Avis négatifs** :
- Titre trompeur : ce n'est pas réellement du 'weight space programming' mais une initialisation intelligente suivie de gradient descent standard, rebaptisée pour sembler plus novateur qu'il ne l'est
- Gains limités et probablement décroissants à plus grande échelle modèle ; comparaison déloyale en ignorer les paramètres non-entraînables et en oubliant l'overhead mémoire (8GB) à l'inférence
- Limitations sévères du système : les mises à jour de connaissances ne fonctionnent que pour correspondances textuelles exactes, sans support pour questions inverses ou multi-étapes, loin de véritables mises à jour de modèle
- Manque de comparaison rigoureuse avec l'état de l'art (SERAC, GRACE) ; méthodologie de test faible apparemment biaisée pour produire les résultats les plus favorables
- Ressemblance avec les anciens systèmes experts plutôt que breakthrough réel ; probablement juste du 'hard-wiring' contextuel élaboré

**Top commentaires** :

- [riverdweller](https://news.ycombinator.com/item?id=50699857) : I tried using Fable 5.1 a few weeks ago to craft a neural network \(that simulated a much more expensive financial risk calculation engine that executes large numbers of Monte Carlo simulations\). It came up with a network that agreed with the simulation around 98% of the time. But the resulting netw…
- [manbitesdog](https://news.ycombinator.com/item?id=50700269) : This is called a Gödel Machine: a program that rewritews itself whenever it can prove the rewrite will do better. I remember reading about this on 2017 with the name Hypernetworks, a network that outputs the weights of another. With the current generation, it seems like a good timing for this appro…
- [benob](https://news.ycombinator.com/item?id=50700419) : I don't see how this relates to WSP. The agent wrote a program to extract statistics and trained a model on top of it. Besides, the comparison at same number of trainable parameters forgets the many non-trainable parameters. Equal memory/disk space would be more appropriate.

---

[Article original](https://weights-as-code.pages.dev/) · [Discussion HN](https://news.ycombinator.com/item?id=50699217)
