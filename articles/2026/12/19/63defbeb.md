---
article_fetched_at: '2026-12-19T23:44:20.536733Z'
attempts: 0
content_source: extracted
discussion_comment_count: 129
discussion_fetched_at: '2026-12-19T23:44:17.024529Z'
error: null
guid: https://news.ycombinator.com/item?id=50957204
hn_item_id: 50957204
hn_url: https://news.ycombinator.com/item?id=50957204
image_url: https://knoxcall.com/blog/images/share/redis-github-breach-package-signing-key.png
is_ask_or_show_hn: false
llm_input_tokens: 10424
llm_latency_ms: 10684
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1203
our_published_at: '2026-12-19T23:41:26Z'
rewritten_title: 'Redis confirme une brèche GitHub : des comptes compromis ont exposé
  une clé de signature'
source_published_at: '2026-12-18T20:56:56Z'
status: summarized
summarized_at: '2026-12-19T23:44:39.277169Z'
title: 'Redis confirms GitHub breach: Hijacked accounts hit signing key'
url: https://knoxcall.com/blog/article/redis-github-breach-package-signing-key
---

## Résumé de l'article

Redis, plateforme de gestion de base de données en mémoire, a confirmé le 16 décembre 2024 qu'une brèche de sécurité sur GitHub a permis à un attaquant d'injecter des workflows malveillants dans ses pipelines de compilation. Deux comptes d'ingénieurs Redis ont été compromis et utilisés pour déployer des workflows qui ont extrait des secrets critiques, y compris la clé privée signant les paquets APT Redis pour Debian et Ubuntu.

- L'attaquant a d'abord compromis un service tiers gérant les résultats de tests, puis utilisé les identifiants volés pour accéder aux comptes GitHub de deux ingénieurs Redis et pousser 27 commits malveillants sur au moins 9 dépôts publics entre le 14 et le 15 décembre.
- Les workflows malveillants ont utilisé l'expression toJSON(secrets) pour extraire tous les secrets disponibles (identifiants AWS, clés GitHub, tokens API, et crucalement la clé de signature APT), confirmant que la clé de signature n'a pas été compromise selon les vérifications de Redis mais a été rotée par précaution le 16 décembre.
- Redis n'a trouvé aucun paquet ou image modifiés, mais cette conclusion repose sur l'examen des logs plutôt que sur une garantie cryptographique ; la rotation des clés était donc la démarche correcte.
- Les comptes compromis représentent un risque différent d'une clé API fuitée en dépôt : l'attaquant hérite des permissions légitimes des utilisateurs, peut cibler des dépôts spécifiques et effacer les preuves, ce qu'aucun scanner de secrets ne détecte.
- C'est la troisième compromission de pipelines CI en décembre 2024 (après HashiCorp le 5 décembre et bex-co/bex le 15 décembre), révélant un pattern systémique : des clés de signature et secrets CI accessibles via des comptes ordinaires sans vérification supplémentaire au moment de l'exécution du workflow.

## Discussion sur Hacker News (129 commentaires)

**Avis positifs** :
- Les secrets de CI/CD sont une cible majeure d'attaque : il faut reconsidérer l'architecture actuelle où les pipelines ont accès illimité aux secrets et à la production
- Workload Identity Federation et les tokens éphémères scindés par utilisateur/contexte sont une meilleure approche que les secrets long-lived : réduire la portée et la durée de vie des credentials limite les dégâts en cas de compromission
- Séparer CI et CD est essentiel : CI peut rester sur GitHub pour les tests, CD doit être isolé sur un serveur dédié avec des protections renforcées et peut tolérer une latence accrue
- La séparation des responsabilités (developer ≠ deployer) et les approbations humaines multi-factorielles apportent une défense en profondeur et une auditabilité cruciale pour les systèmes critiques
- Les solutions multisig et les architectures sans secrets long-lived (clés gardées dans HSM/vaults exposant uniquement l'opération de signature) éliminent l'exfiltration de credentials même en cas de compromission du pipeline

**Avis négatifs** :
- Imposer des approbations humaines manuelles pour chaque déploiement ralentit drastiquement la vélocité et n'est pas viable pour des cycles de déploiement fréquents en production moderne
- Les solutions en fédération d'identité ne résolvent pas le vrai problème : un compte GitHub compromis peut toujours exécuter immédiatement des actions malveillantes via les tokens temporaires, indépendamment de leur durée de vie
- Séparer strictement CI et CD sur des plateformes différentes complexifie l'infrastructure et génère une surcharge opérationnelle importante qui nie les bénéfices de CI/CD automatisé
- Revenir à des déploiements manuels ou physiques (CDs, tapes) est une hyperbole impraticable : cela sacrifie complètement l'agilité sans vraiment résoudre les problèmes de sécurité des secrets
- La véritable cause reste la compromission des comptes utilisateurs eux-mêmes (phishing, vol de PAT) : aucune architecture technique ne peut entièrement mitiger cela si l'authentification de base n'est pas sécurisée

**Top commentaires** :

- [wilkystyle](https://news.ycombinator.com/item?id=50957396) : It's always the secrets in CI/CD. Curious what the new pattern will be for our industry, going forward. It seems like a second factor for secrets will need to become a standard practice, at least for anything with sensitive read/write \(and especially for things like publishing packages, or deployin…
- [gnabgib](https://news.ycombinator.com/item?id=50957436) : Discussion \(428 points, 2 days ago, 104 comments\) https://news.ycombinator.com/item?id=50923985
- [raphinou](https://news.ycombinator.com/item?id=50962428) : I'm working on an open source multisig solution that would help in these cases. Here's a short overview of the solution: https://asfaload.com/blog/asfaload-intro/ Current state requires to trust the backend, but I'm working on a solution to reach theupdateframework.io level of security. From an ear…

---

[Article original](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) · [Discussion HN](https://news.ycombinator.com/item?id=50957204)
