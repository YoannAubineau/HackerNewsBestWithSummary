---
article_fetched_at: '2026-12-02T06:23:33.913933Z'
attempts: 0
content_source: extracted
discussion_comment_count: 178
discussion_fetched_at: '2026-12-02T06:23:15.239434Z'
error: null
guid: https://news.ycombinator.com/item?id=50712416
hn_item_id: 50712416
hn_url: https://news.ycombinator.com/item?id=50712416
is_ask_or_show_hn: false
llm_input_tokens: 14368
llm_latency_ms: 8335
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 954
our_published_at: '2026-12-02T06:22:23Z'
rewritten_title: Hetzner lance une API d'inférence IA conforme RGPD sans stockage
  de données
source_published_at: '2026-12-01T08:51:47Z'
status: summarized
summarized_at: '2026-12-02T06:27:04.867620Z'
title: Hetzner Inference API
url: https://www.hetzner.com/ai/inference-api/
---

## Résumé de l'article

Hetzner Inference API est un service d'inférence d'intelligence artificielle hébergé dans les centres de données de Hetzner, garantissant la conformité RGPD et la certification ISO 27001. L'entreprise ne conserve ni les historiques de conversation ni les données générées, et n'utilise aucun contenu pour l'entraînement des modèles.

- Les modèles disponibles incluent GLM 5.3 Flash (traitement d'images, réponses rapides), GLM 5.3 (tâches complexes), Kolibri 1 (allemand et anglais) et BGE M3 (embeddings)
- L'API est compatible avec les formats OpenAI et Anthropic, permettant de migrer des projets sans réécrire le code
- Les tarifs sont basés sur l'utilisation avec des taux réduits pour les tokens d'entrée récurrents, un plafond de dépenses par défaut de 10 euros ajustable par token
- Chaque token d'inférence supporte jusqu'à 100 requêtes par minute par modèle, avec possibilité d'augmenter les limites de débit
- Politique de non-rétention stricte : aucun stockage de prompts ou réponses, avec suppression automatique des données de cache en mémoire vive

## Discussion sur Hacker News (178 commentaires)

**Avis positifs** :
- Solution bienvenue pour les entreprises européennes cherchant une alternative fiable et conforme RGPD, avec infrastructure locale et énergie renouvelable, loin des lois américaines comme le CLOUD Act
- Prix compétitifs pour GLM 5.3 Flash comparés à OpenRouter et autres fournisseurs européens, avec interface simple et contrôle de coûts intégré (plafond de tokens)
- Hetzner jouit d'une solide réputation établie auprès de ses clients pour l'infrastructure bare metal et VMs, offrant une stabilité de long terme rassurante
- Réponse aux limitations d'OpenRouter (rate limiting chronique, incompatibilité de certains fournisseurs), avec un service plus fiable et transparent
- Entrée bienvenue dans un marché des inférences européennes fragmenté, générant une saine concurrence et donnant aux utilisateurs des choix crédibles

**Avis négatifs** :
- Historique problématique de l'offre S3 de Hetzner (pannes récurrentes, incompatibilités d'API, support défaillant) suscite des doutes sur la fiabilité des nouveaux services
- Tarifs significativement plus élevés que les alternatives les moins chères (3-5x pour GLM 5.3 Flash), ce qui freine l'adoption sauf pour clients ayant impératifs réglementaires
- Manquent les modèles demandés (DeepSeek v4.1 Flash 1017, Kimi K3.1, Qwen) qui étaient disponibles en bêta ; offre actuelle trop limitée aux modèles lourds
- Préoccupations sur la durabilité : Hetzner possède une filiale américaine donc théoriquement soumise au CLOUD Act ; les revendications de souveraineté des données restent fragiles juridiquement
- Infrastructure fragile signalée : pannes réseau internes récurrentes (jusqu'à 15 min), maintenances courtes et non-annoncées, rendant critique l'utilisation problématique pour certains usages

**Top commentaires** :

- [michaelanckaert](https://news.ycombinator.com/item?id=50712439) : This is really great for European companies who want a reliable, EU only interference partner. Hetzner has built great credibility with their customers over the years. I've been using OpenRouter for quite some time but the fact that plenty of providers used by OR are of less than clean reputation m…
- [phillc73](https://news.ycombinator.com/item?id=50712720) : While this is interesting, for example Kolibri 1 being offered, it's not actually all that cheap and the obvious Deepseek-4.1 Flash 1017 doesn't appear to be an option. Compare the Hetzner prices with another European inference provider like Entrim, who is cheaper and does offer 1017. Plus, they're…
- [ddtaylor](https://news.ycombinator.com/item?id=50713244) : This is neat because I am using Hetzner now due to US availability and pricing being so poor. It seems like a nice option to have the ability to use the same billing and stuff. I'm enjoying this simplified interface. I like that they kept it simple with how they describe the embedding support and c…

---

[Article original](https://www.hetzner.com/ai/inference-api/) · [Discussion HN](https://news.ycombinator.com/item?id=50712416)
