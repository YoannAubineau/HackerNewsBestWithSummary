---
article_fetched_at: '2026-12-18T06:03:48.045840Z'
attempts: 0
content_source: extracted
discussion_comment_count: 187
discussion_fetched_at: '2026-12-18T06:03:45.008867Z'
error: null
guid: https://news.ycombinator.com/item?id=50938539
hn_item_id: 50938539
hn_url: https://news.ycombinator.com/item?id=50938539
image_url: https://canarics.com/og-preview.jpg
is_ask_or_show_hn: false
llm_input_tokens: 13249
llm_latency_ms: 8387
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 860
our_published_at: '2026-12-18T05:57:38Z'
rewritten_title: Un développeur raconte la suspension soudaine de son projet GCP pour
  violation supposée des conditions Gemini
source_published_at: '2026-12-17T16:45:43Z'
status: summarized
summarized_at: '2026-12-18T06:04:33.123348Z'
title: Google suspended our whole GCP project on a suspected Gemini terms violation
url: https://canarics.com/blog/google-suspended-our-gcp-project
---

## Résumé de l'article

Deux développeurs en Lettonie qui construisent des agents vocaux pour petites entreprises ont vu leur projet Google Cloud Platform entièrement suspendu pour violation supposée des conditions d'utilisation de Gemini, sans précision sur l'infraction. L'incident a créé une panne de 72 minutes pour leurs services critiques (répondeurs téléphoniques, portails web, authentification) avant qu'ils ne basculent sur Azure en urgence.

- Google a suspendu l'ensemble du projet (base de données, authentification, stockage, secrets) sans avertissement, basé sur une suspicion d'utilisation concurrente de Gemini, sans détailler la violation
- Les auteurs ont restauré les services en 72 minutes en migrant vers Azure et en utilisant des sources de données externes (emails, logs d'IA, fichiers Excel originaux, historique bancaire) pour reconstituer les données perdues
- Certaines données restent inaccessibles (historique d'appels, contacts, intégration calendrier), y compris un projet festif "Santa IA" lancé en novembre
- Le projet a été réactivé après publication sur Hacker News et intervention manuelle de Google, sans explication de la cause
- Les leçons retenues concernent la nécessité d'une vraie redondance multi-clouds avec trafic réel, d'exports réguliers de bases de données et de systèmes d'authentification non dépendants d'un seul fournisseur

## Discussion sur Hacker News (187 commentaires)

**Avis positifs** :
- Google a suspendu un projet unique plutôt que l'ensemble du compte, ce qui est plus limité qu'un ban complet, et l'accès a finalement été restauré après l'attention médiatisée
- Les fournisseurs cloud alternatifs (AWS, Azure) semblent offrir des processus d'appel plus humains et des niveaux de support meilleur que Google
- Cette incident illustre l'importance vitale d'une architecture multi-fournisseurs et de ne pas construire toute son activité sur une seule plateforme cloud

**Avis négatifs** :
- Google applique des suspensions automatisées sans expliquer les violations présumées et sans intervention humaine préalable, rendant impossible la défense ou la correction
- Une simple violation suspectée d'une politique Gemini a gelé l'ensemble de l'infrastructure de l'entreprise (base de données, authentification, stockage), affectant tous les services critiques non liés à l'IA
- La seule voie pratique pour obtenir un support est de créer du buzz sur les réseaux sociaux (Twitter/HN), ce qui est inaccessible à la plupart des petites entreprises et constitue une forme de loterie du service client
- Google a précédemment promis que les bans IA seraient limités à ces seuls services, mais cette promesse n'est pas respectée en pratique, ce qui détruit toute confiance envers l'entreprise
- Des cas similaires se répètent régulièrement avec Google mais rarement avec d'autres fournisseurs cloud, ce qui suggère un problème systémique de gouvernance et de culture chez Google

**Top commentaires** :

- [bilater](https://news.ycombinator.com/item?id=50940088) : This scares me so much. I wanted to use the new Gemini Decisions 2 model for a moderation endpoint but ended up going through OpenRouter rather than using my own Gemini project because I genuinely don't know if Google would flag my account if an external user sent a particularly egregious request t…
- [RobRivera](https://news.ycombinator.com/item?id=50939543) : My basic risk management strategy is have my AI model vendor solely serve as my model vendor and have no privilege of serving any other business need of mine.
- [attels33](https://news.ycombinator.com/item?id=50940973) : Update: Google, contacted me and restored the project. Thank you! Thank you everybody that commented and liked, and thank you Hacker News. Will update the blog post also.

---

[Article original](https://canarics.com/blog/google-suspended-our-gcp-project) · [Discussion HN](https://news.ycombinator.com/item?id=50938539)
