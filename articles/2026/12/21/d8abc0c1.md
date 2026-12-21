---
article_fetched_at: '2026-12-21T01:51:02.903665Z'
attempts: 0
content_source: extracted
discussion_comment_count: 54
discussion_fetched_at: '2026-12-21T01:51:01.089658Z'
error: null
guid: https://news.ycombinator.com/item?id=50979897
hn_item_id: 50979897
hn_url: https://news.ycombinator.com/item?id=50979897
image_url: https://opengraph.githubassets.com/48cdf46cf734b55dba650f5f151bf9a8373c8aee12e2c6281c21487af4381f78/deepseek-ai/3FS
is_ask_or_show_hn: false
llm_input_tokens: 8561
llm_latency_ms: 8622
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1001
our_published_at: '2026-12-21T01:35:16Z'
rewritten_title: '3FS : système de fichiers distribué haute performance pour l''IA'
source_published_at: '2026-12-20T18:22:56Z'
status: summarized
summarized_at: '2026-12-21T01:51:34.480426Z'
title: '3FS: High Performance Distributed Filesystem'
url: https://github.com/deepseek-ai/3fs
---

## Résumé de l'article

3FS (Fire-Flyer File System) est un système de fichiers distribué conçu pour les charges de travail d'entraînement et d'inférence d'IA, utilisant des SSD modernes et des réseaux RDMA pour fournir une couche de stockage partagée. La branche vnext ajoute le support du codage d'effacement et un client dédié pour KVCache.

- Architecture désagrégée combinant le débit de milliers de SSD et la bande passante réseau de centaines de nœuds, avec accès au stockage indépendant de la localité
- Cohérence forte via Chain Replication with Apportioned Queries (CRAQ) et interfaces de fichiers standard avec métadonnées stockées dans une base de données transactionnelle (FoundationDB)
- Support de multiples charges de travail : préparation de données, dataloaders, points de sauvegarde parallèles haute débit, et KVCache pour inférence LLM comme alternative au cache basé sur DRAM
- Performance mesurée en production : 240 nœuds fournissant 0,96 TiB/s de bande passante en lecture moyenne (pic 4,67 TiB/s) et 0,25 TiB/s en écriture moyenne (pic 3,23 TiB/s)
- Instance KVCache dédiée de 300 nœuds stockant ~100 PiB avec 6,3 TiB/s de bande passante en lecture moyenne (pic 10,8 TiB/s) et taux de hit de 95-97% sur les modèles DeepSeek

## Discussion sur Hacker News (54 commentaires)

**Avis positifs** :
- Système de fichiers distribué robuste conçu pour les charges de travail d'IA en production, avec des performances exceptionnelles (10.8 TiB/s en lecture) et une latence acceptable (14.7 ms médian)
- Architecture innovante combinant RDMA pour l'accès rapide aux SSD distants, contrôle d'incast sophistiqué et utilisation de FoundationDB pour les métadonnées, surpassant les systèmes hérités comme GFS
- API POSIX-like qui simplifie l'intégration avec les bibliothèques existantes et les outils Python, contrairement aux approches blob storage pures
- Déploiement prouvé en production chez DeepSeek avec haute disponibilité et fiabilité, stockant 100 PiB de cache KV avec un taux de hit exceptionnel grâce à une TTL de trois jours
- DeepSeek publie largement en open source des projets de qualité, contrastant favorablement avec les entreprises occidentales

**Avis négatifs** :
- Le système est hautement optimisé pour des cas d'usage spécifiques (peu de fichiers volumineux), rendant ses performances de métadonnées insuffisantes pour des utilisation filesystem générales comparé à Lustre
- Efficacité réseau relativement faible (~3% du débit théorique du stockage, ~0.7% de la bande passante réseau théorique) suggère que les APIs POSIX-like à cette échelle sont une erreur architecturale par rapport aux approches blob storage
- Infrastructure extrêmement coûteuse (240 nœuds à ~300k$ chacun) et haute maintenance requérant une équipe d'experts, rendant la solution inaccessible pour la plupart des organisations
- Stockage massive de cache KV (1000 bytes/token) même pour des modèles efficients crée une dépendance à une infrastructure spectaculaire plutôt qu'une véritable innovation système

**Top commentaires** :

- [qianli\_cs](https://news.ycombinator.com/item?id=50980293) : It was published 2 years ago. See the previous discussion: https://news.ycombinator.com/item?id=43200572 Not sure why they cleared up the commit history.
- [londons\_explore](https://news.ycombinator.com/item?id=50980556) : The real question is how fast is this Vs the theoretical total underlying storage throughput? Eyeballing it, it looks pretty low.
- [nyc\_pizzadev](https://news.ycombinator.com/item?id=50980472) : Cool, I've been very interested in the high performance distributed filesystem space lately. So interested that I've even written my own. Anyway, distributed filesystems are both complex and potentially expensive \(see: IBM GPFS\). Operating one of these things at scale sometimes requires an entire t…

---

[Article original](https://github.com/deepseek-ai/3fs) · [Discussion HN](https://news.ycombinator.com/item?id=50979897)
