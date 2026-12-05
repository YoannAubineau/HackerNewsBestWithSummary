---
article_fetched_at: '2026-12-05T21:40:02.314735Z'
attempts: 0
content_source: extracted
discussion_comment_count: 154
discussion_fetched_at: '2026-12-05T21:39:42.897250Z'
error: null
guid: https://news.ycombinator.com/item?id=50758542
hn_item_id: 50758542
hn_url: https://news.ycombinator.com/item?id=50758542
is_ask_or_show_hn: false
llm_input_tokens: 23818
llm_latency_ms: 9269
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 967
our_published_at: '2026-12-05T21:32:39Z'
rewritten_title: Un système d'exploitation sans threads utilisant le modèle acteur
source_published_at: '2026-12-04T09:34:13Z'
status: summarized
summarized_at: '2026-12-05T21:42:11.143772Z'
title: 'An OS with no threads: The Actor Model'
url: https://www.timdbg.com/posts/dbgos-actor-model/
---

## Résumé de l'article

DbgOS est un système d'exploitation expérimental écrit en Rust qui remplace les threads par un modèle acteur pour éviter les bugs de concurrence. Chaque acteur opère indépendamment avec sa propre boîte aux lettres, échange des messages avec les autres acteurs sans partager d'état mutable, et élimine ainsi le besoin de verrous et de synchronisation.

- Le modèle acteur limite chaque handler à un seul message à la fois sans préemption, éliminant la réentrance et les accès concurrents à la mémoire modifiable
- Contrairement aux threads (qui consomment 30-70 kB par instance même inactifs), les instances acteur n'ont ni pile ni contexte de registre à sauvegarder
- Le système applique des règles strictes : segments non modifiables, pas d'appels bloquants, exécution limitée en temps, et utilisation obligatoire du système de type Schema pour la sérialisation
- La séparation complète des données permet l'échange de code à chaud au niveau des modules sans redémarrage, avec migration automatique des structures de données via les métadonnées
- Cette approche sacrifie un peu de commodité (code CPU-intensif doit être structuré manuellement en coroutines coopératives) mais offre des avantages en scalabilité mémoire et en flexibilité d'évolution du système

## Discussion sur Hacker News (154 commentaires)

**Avis positifs** :
- Le modèle d'acteurs offre une concurrence sans verrouillage et une isolation forte des données, éliminant les bugs de concurrence classiques liés aux threads partagés
- L'absence de préemption est acceptable pour des systèmes à usage spécifique où le code est vérifié et contrôlé, notamment dans les environnements embarqués ou propriétaires
- Le transfert de propriété des messages (inspiré de Rust) et l'absence de copies élimine beaucoup de surcharge de communication entre acteurs
- L'architecture rappelle les systèmes transactionnels historiques (COBOL/CICS) et certains systèmes modernes (Erlang/BEAM), mais avec une meilleure isolation et ordonnancement préemptif dans le design d'OS
- Le hot-swap et la modification à chaud de modules sans perte d'état apportent des avantages significatifs pour la maintenabilité et la fiabilité

**Avis négatifs** :
- La coopération volontaire sans préemption OS est un modèle historiquement échoué (macOS classique, Windows 3.1) qui se désagrège à l'échelle ; la probabilité qu'un acteur malveillant ou buggé bloque tout approche 1 rapidement
- Les calculs intensifs en CPU et les algorithmes récursifs sont difficiles à implémenter car ils dépassent facilement les limites de temps, forçant à réécrire le code en style asynchrone/futures
- Le modèle crée des problèmes de backpressure : sans blocage des envois de messages, le système crash sur saturation mémoire plutôt que de gérer la contention de ressources de façon élégante
- Le débogage devient plus difficile car le système force le problème en un problème distribué permanent ; contrairement aux threads où on peut examiner une pile d'appels unique
- L'architecture n'est viable que pour un OS spécialisé contrôlé, pas un système généraliste ; les applications tierces (Firefox, Linux VM) doivent implémenter leurs propres threads, créant une dissonance conceptuelle

**Top commentaires** :

- [zoom6628](https://news.ycombinator.com/item?id=50759794) : OLd\(er\) person here. If you want look at earliest Actor models then look at COBOL programs from 70s that used queues \(it's part of COBOL standard\). Programs would read from specific queues for input data, transform that data and then write some to data stores and some to downstream queues. This cre…
- [torginus](https://news.ycombinator.com/item?id=50761493) : I am a bit skeptical of the non-blocking claims, as actor systems usually make several tradeoffs, that handle the classical 'blocking' issue differently \(by which I mean I read a 100MB file synchronously on the UI thread, and the program appears to freeze\). Classical actor systems at their simplest…
- [notpublic](https://news.ycombinator.com/item?id=50761360) : May I recommend the following 2 talks on this subject: https://www.youtube.com/watch?v=37wFVVVZlVU Panel Discussion with Sir Tony Hoare, Joe Armstrong, and Carl Hewitt https://www.youtube.com/watch?v=7erJ1DV\_Tlo Hewitt, Meijer and Szyperski: The Actor Model \(everything you wanted to know...\) The fi…

---

[Article original](https://www.timdbg.com/posts/dbgos-actor-model/) · [Discussion HN](https://news.ycombinator.com/item?id=50758542)
