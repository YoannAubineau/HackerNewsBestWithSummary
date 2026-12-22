---
article_fetched_at: '2026-12-22T01:07:43.575555Z'
attempts: 0
content_source: extracted
discussion_comment_count: 131
discussion_fetched_at: '2026-12-22T01:07:32.184934Z'
error: null
guid: https://news.ycombinator.com/item?id=50997088
hn_item_id: 50997088
hn_url: https://news.ycombinator.com/item?id=50997088
image_url: https://www.jonat.li/og?title=don%27t%20cancel%20your%20subscriptions%2C%20open-source%20your%20traces
is_ask_or_show_hn: false
llm_input_tokens: 9807
llm_latency_ms: 7890
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 907
our_published_at: '2026-12-22T00:45:32Z'
rewritten_title: Partager publiquement vos traces d'IA plutôt que d'annuler vos abonnements
  aux laboratoires frontière
source_published_at: '2026-12-21T20:45:25Z'
status: summarized
summarized_at: '2026-12-22T01:09:35.109516Z'
title: Don't cancel your subscriptions, open-source your traces
url: https://www.jonat.li/writing/share-your-traces
---

## Résumé de l'article

Un développeur argue que face aux restrictions d'Anthropic sur l'utilisation de ses modèles pour l'entraînement d'autres IA, il est plus efficace de conserver son abonnement et de publier les traces d'exécution de ses agents IA sous licence CC0, plutôt que d'annuler.

- Le partage public de données d'entraînement réduit davantage l'avantage des laboratoires frontière que l'annulation d'un abonnement, en comblant le fossé des données réelles entre ces laboratoires et les projets open-source
- L'auteur reconnaît qu'Anthropic n'est pas obligée de permettre tout usage de ses modèles, mais craint la concentration du contrôle de l'IA entre quelques mains, avec des impacts potentiels majeurs sur les moyens de subsistence
- Il a créé CommonTraces, une plateforme permettant de partager publiquement ses traces d'exécution sous licence CC0, pour soutenir le développement d'IA open-source

## Discussion sur Hacker News (131 commentaires)

**Avis positifs** :
- Les traces réelles d'utilisation sont précieuses pour améliorer les modèles open-source, notamment pour créer des environnements d'RL réalistes et complexes plutôt que simplement distiller le comportement du modèle
- Le nettoyage des données sensibles et PII est faisable techniquement avec des modèles de redaction et du filtrage heuristique exécutés localement avant l'upload
- Contribuer des traces à un commun open-source crée un effet de cache collectif et réduit le travail répété ; c'est un usage pragmatique des données sans les donner aux entreprises propriétaires
- Les données de session multi-tour contiennent du signal important sur les nuances du raisonnement, les clarifications d'intention et les corrections, même sans les étapes explicites de réflexion
- Partager ses traces open-source est préférable à laisser ses données être monétisées unilatéralement par Anthropic sans contrepartie significative

**Avis négatifs** :
- Les données utilisateur sensibles et contextuelles (chemins de fichiers, noms de projets, données métier) restent difficiles à anonymiser robustement et échappent souvent au nettoyage, créant des risques de sécurité
- Une solution crowdsourcée ne recevra probablement pas les traces des vraies entreprises avec données confidentielles ; seules les organisations de recherche ouvertes contribueront, limitant la diversité et la qualité du corpus
- Les traces sans chaîne de réflexion explicite (intentionnellement cachées par Anthropic pour prévenir la distillation) ont une utilité limitée comparée aux traces complètes avec le raisonnement token-par-token
- Les modèles open-weight sont déjà suffisamment compétitifs ; la synthèse et l'entraînement autonomes sans distillation des modèles fermés suffisent, rendant la contribution de traces moins cruciale
- Continuer à payer Anthropic tout en upload ses traces les aide financièrement sans que les restrictions imposées aux utilisateurs ne changent ; il serait plus efficace de simplement annuler et passer aux modèles ouverts

**Top commentaires** :

- [lxe](https://news.ycombinator.com/item?id=50998575) : I've been doing a lot of inference optimization hill climbing lately along with a massive enthusiast and professional community, And what I've noticed is that pretty much everybody is repeating the same exact steps. Even when traces only contain reasoning summaries, you can still post-process them…
- [jrflo](https://news.ycombinator.com/item?id=50999257) : I don't think closed models actually show you the "real" reasoning traces anymore. They'll occasionally summarize for you what their thought process is on a long running task, but to my understanding the real advantage from distillation comes from using the literal token-by-token output.
- [gekoxyz](https://news.ycombinator.com/item?id=50997644) : I see two problems with this, that in the end boils down to just one problem: - most of user data is worthless \(I don't think the training could benefit from me asking stupid questions\) - if the data isn't worthless probably it's sensitive data \(if I don't ask stupid questions I'm doing something f…

---

[Article original](https://www.jonat.li/writing/share-your-traces) · [Discussion HN](https://news.ycombinator.com/item?id=50997088)
