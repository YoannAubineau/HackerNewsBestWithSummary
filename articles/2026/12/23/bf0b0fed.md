---
article_fetched_at: '2026-12-23T16:09:41.475267Z'
attempts: 0
content_source: ask_show_hn
discussion_comment_count: 443
discussion_fetched_at: '2026-12-23T16:09:27.625154Z'
error: null
guid: https://news.ycombinator.com/item?id=51019938
hn_item_id: 51019938
hn_url: https://news.ycombinator.com/item?id=51019938
is_ask_or_show_hn: true
llm_input_tokens: 33255
llm_latency_ms: 10406
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1102
our_published_at: '2026-12-23T15:46:25Z'
rewritten_title: Un utilisateur et investisseur rapporte que Claude limite ses capacités
  de développement
source_published_at: '2026-12-23T08:07:08Z'
status: summarized
summarized_at: '2026-12-23T16:10:43.868101Z'
title: 'Tell HN: Claude Is Stopping My Everything'
url: https://news.ycombinator.com/item?id=51019938
---

## Résumé de l'article

Un développeur et ancien investisseur d'Anthropic exprime sa frustration face aux restrictions imposées par Claude, le modèle d'IA d'Anthropic. Il déclare ne plus pouvoir tester son protocole et sa carte de circuit personnalisés sur Claude, ce qui le pousse à explorer des modèles open-source en alternative.

- L'utilisateur reproche à Claude d'avoir imposé des limitations qui l'empêchent de faire du fuzzing (tests de robustesse) sur ses propres développements techniques
- Il exprime une frustration générale vis-à-vis du fait de devoir « combattre » les outils pour accomplir des tâches basiques
- Ces restrictions l'amènent à quitter Claude et à s'intéresser aux modèles d'IA open-source, qu'il n'explorait pas auparavant
- Le message constitue un appel à partager les frustrations d'autres utilisateurs face aux limitations du service

## Discussion sur Hacker News (443 commentaires)

**Avis positifs** :
- Les restrictions imposées par Claude et autres modèles fermés poussent les utilisateurs vers des alternatives viables : modèles ouverts (DeepSeek, Qwen, Mistral), fournisseurs d'inférence tiers (OpenRouter, DeepInfra) et auto-hébergement, réduisant ainsi la dépendance à un seul fournisseur.
- Les modèles ouverts se rapprochent rapidement des performances des modèles fermés tout en offrant liberté et prévisibilité ; plusieurs utilisateurs rapportent que DeepSeek 4.1 Flash et Qwen 4 suffisent pour 90% des tâches quotidiennes avec un coût 100 fois inférieur.
- L'enshittification actuelle est un signal utile qui incite à la diversification et à la maîtrise des outils ; les utilisateurs adoptent des architectures multi-modèles et des orchestrateurs (OpenRouter, LiteLLM) pour regagner de la flexibilité.
- Les garde-fous opaque et incohérents d'Anthropic révèlent un problème systémique de gouvernance : décisions unilatérales, manque de transparence sur les déclassements de modèles, et absence de responsabilité envers les clients payants.
- L'accès restreint aux modèles frontière crée une capture régulatoire bénéficiant à Anthropic ; le véritable danger réside dans la consolidation du pouvoir chez quelques entreprises plutôt que dans les risques de sécurité invoqués.

**Avis négatifs** :
- Les alternatives actuelles (auto-hébergement, modèles ouverts) demandent des investissements matériels considérables (3000-8000€+) et des compétences techniques ; elles restent inaccessibles à la majorité et moins performantes sur des tâches complexes (CAO, CFD, recherche avancée).
- Les restrictions de Claude visent des enjeux réels (cybersécurité, biologie synthétique) mais le pendule a basculé trop loin, bloquant des travaux légitimes ; c'est un problème insoluble sans cadre réglementaire clair et responsabilité partagée.
- La concentration du marché IA rend la diversification insuffisante : DeepSeek impose aussi des restrictions croissantes, Google/OpenAI suivront la même trajectoire, et les régulations (notamment EU) risquent d'uniformiser les garde-fous vers plus de censure.
- Les utilisateurs dépendants de Fable/Opus 5.6 pour des tâches critiques n'ont pas d'alternative équivalente disponible ; promettre une liberté via l'auto-hébergement dans 1-2 ans aux utilisateurs bloqués aujourd'hui ne résout pas le problème immédiat.
- Les garde-fous incohérents et les déclassements invisibles sapent la confiance sans améliorer la sécurité réelle ; les acteurs malveillants n'utilisent pas Claude, seuls les utilisateurs légitimes paient le prix d'une censure qui satisfait personne.

**Top commentaires** :

- [abc123abc123](https://news.ycombinator.com/item?id=51021679) : This is good! It teaches the lesson of what happens when you become dependent on someone elses SaaS or service. This service or SaaS can be taken away from you instantly, and there you sit, not being able to do what you once could. So learn from this, and self-host. The internet can crash for all I…
- [novia](https://news.ycombinator.com/item?id=51020237) : Not Claude, but, I made a scheduler bot with ChatGPT. I work with the autoreviewer on so it theoretically won't nuke my machine. The flow for the bot goes like: screenshot with event details sent to telegram → telegram bot routes it to a codex chat → event goes on my calendar and invites the guest…
- [Taek](https://news.ycombinator.com/item?id=51020989) : I've been using LLMs for a lot of more niche tasks. A simple example, translating my girlfriend, who has a thick coastal-Colombian Spanish accent. A more complicated example, developing a custom harness with an async tool use architecture and a custom memory model. And, restrictions and fine-tuning…

---

[Article original](https://news.ycombinator.com/item?id=51019938) · [Discussion HN](https://news.ycombinator.com/item?id=51019938)
