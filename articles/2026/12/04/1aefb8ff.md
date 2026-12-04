---
article_fetched_at: '2026-12-04T06:56:24.559475Z'
attempts: 0
content_source: tweet
discussion_comment_count: 419
discussion_fetched_at: '2026-12-04T06:56:04.606429Z'
error: null
guid: https://news.ycombinator.com/item?id=50736864
hn_item_id: 50736864
hn_url: https://news.ycombinator.com/item?id=50736864
is_ask_or_show_hn: false
llm_input_tokens: 40732
llm_latency_ms: 9577
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1011
our_published_at: '2026-12-04T06:38:28Z'
rewritten_title: Les usines logicielles deviennent invisibles à mesure que les modèles
  d'IA s'améliorent
source_published_at: '2026-12-02T21:52:43Z'
status: summarized
summarized_at: '2026-12-04T06:57:25.137004Z'
title: After a year of tinkering, my factory is finally running smoothly
url: https://twitter.com/Steve_Yegge/status/2127977854944288923
---

## Résumé de l'article

Steve Yegge, créateur des software factories (usines logicielles automatisées utilisant des agents IA), décrit son expérience après un an d'optimisation : ses systèmes fonctionnent désormais efficacement en réduisant les modèles Claude Ultra de 22 à 11, tout en devenant plus productifs. Il observe que l'infrastructure technique (workflows, déploiements, contrôle de code) disparaît progressivement à mesure que les modèles d'IA deviennent plus capables, laissant place à des interactions simples entre humains et agents.

- L'infrastructure logicielle traditionnelle (merge queues, tickets, wikis, SDLC) sera de plus en plus gérée automatiquement par les agents IA, devenant invisible aux utilisateurs
- À mesure que les contraintes techniques disparaissent, l'attention humaine devient l'unique goulot d'étranglement : les milliers de tâches en attente restantes sont toutes bloquées par des décisions humaines
- Les entourages d'agents (personnels ou professionnels) remplaceront progressivement les interactions humaines directes, avec des demandes d'approbation, de révision et de validation toujours plus nombreuses
- L'attention humaine est la seule ressource qui ne peut pas être mise à l'échelle facilement ; il faudra utiliser des agents pour se protéger de la surcharge et réguler le rythme de déploiement
- Les modèles d'IA évoluent d'une logique d'« usine » temporaire vers un paradigme d'« équipe privée » conversationnelle, où les humains passent plus de temps à diriger qu'à exécuter

## Discussion sur Hacker News (419 commentaires)

**Avis positifs** :
- L'attention humaine est effectivement le véritable goulot d'étranglement une fois que les tâches mécaniques sont automatisées, ce qui valide l'observation centrale de Yegge
- Les modèles IA actuels sont suffisamment puissants pour gérer des blocs de travail importants sans orchestration complexe, rendant les architectures élaborées moins nécessaires qu'avant
- Certains pionniers rapportent des gains de productivité mesurables (réécriture d'applications, réduction de la dette technique) même avec des dépenses token importantes
- Le concept de beads et les patterns d'orchestration multi-agents offrent des idées intéressantes pour structurer le travail collaboratif humain-IA

**Avis négatifs** :
- Le résultat concret après des millions de tokens et un an de travail est un vieux jeu de 2001 avec 5-10 joueurs actifs et des critiques accablantes sur les ruptures d'équilibre et l'interface
- Les affirmations non étayées sur le succès côtoient des indices clairs d'AI psychosis: anthropomorphisation excessive des agents, dépenses manifestement irrationnelles pour le retour produit, absence d'objectif business
- Contrairement aux affirmations, les modèles modernes capables d'orchestration rendent les architectures d'usine complexes obsolètes; Claude Code seul suffit pour la plupart des cas
- Le problème réel reste la créativité, le design et les décisions business que l'IA ne peut pas résoudre seule—ajouter de la complexité orchestrale n'aide pas et consume attention plutôt que de la libérer
- Les critiques pointent une allocation manifestement mauvaise de ressources: millions dépensés pour un résultat qu'une équipe humaine mieux organisée produirait mieux, et pas d'indication que cela serve d'autres fins qu'un exercice d'ego/marketing

**Top commentaires** :

- [juanre](https://news.ycombinator.com/item?id=50739774) : The most difficult part of building software with agents is to get them to write what you actually want. This is because, unless the problem you are trying to solve is very simple, you don't really know what you want. Software factories are the latest incarnation of waterfall development. They are…
- [kohukohunui](https://news.ycombinator.com/item?id=50739510) : « A lot of needs-me beads are things that need my hands on the keyboard: run this command, create that account, rotate this credential, create this health check, register it over there, on and ON. It never ends. You're the IT/DevOps team for your agents. » This is a really poor use of human input,…
- [jumploops](https://news.ycombinator.com/item?id=50737761) : My takeaway, from when Gas Town was first posted, was that Steve was underutilizing the model's capabilities and over-indexing on splitting tasks into tickets \(beads\). This worked well for many years \(e.g. agile\) when software was expensive in terms of both time and salary. The models, even ~11 mon…

---

[Article original](https://twitter.com/Steve_Yegge/status/2127977854944288923) · [Discussion HN](https://news.ycombinator.com/item?id=50736864)
