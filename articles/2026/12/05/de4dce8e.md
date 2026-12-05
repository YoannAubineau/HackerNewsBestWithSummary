---
article_fetched_at: '2026-12-05T13:03:46.077268Z'
attempts: 0
content_source: extracted
discussion_comment_count: 202
discussion_fetched_at: '2026-12-05T13:03:44.486582Z'
error: null
guid: https://news.ycombinator.com/item?id=50767100
hn_item_id: 50767100
hn_url: https://news.ycombinator.com/item?id=50767100
is_ask_or_show_hn: false
llm_input_tokens: 14876
llm_latency_ms: 8686
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1031
our_published_at: '2026-12-05T12:18:20Z'
rewritten_title: NSA recommande une transition urgente vers la cryptographie post-quantique
  après découvertes de vulnérabilités
source_published_at: '2026-12-04T21:25:29Z'
status: summarized
summarized_at: '2026-12-05T13:04:32.537643Z'
title: I just heard from a reliable source that ECC P-256 was broken
url: https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html
---

## Résumé de l'article

La NSA a publié un communiqué recommandant une transition immédiate vers des algorithmes de cryptographie post-quantique (PQC), citant des découvertes récentes qui compromettraient la sécurité de certains systèmes cryptographiques actuels, notamment les courbes elliptiques P-256 et les algorithmes EdDSA. Dans le contexte de la cryptographie, « cassé » signifie affaibli par rapport aux attentes, pas nécessairement exposé aux systèmes opérationnels.

- La NSA exclut explicitement P-256 et Ed25519 de ses recommandations de conformité, impliquant une rupture de ces algorithmes elliptiques de 256 bits.
- L'agence recommande des échanges de clés hybrides comme X25519MLKEM768 (selon RFC IETF 10024), dérogeant à ses orientations antérieures pour accélérer la migration PQC.
- La CISA tente de modérer la panique en déclarant qu'il n'y a pas de menace immédiate et généralisée, mais reconnaît la nécessité d'une modernisation urgente de l'infrastructure cryptographique.
- Des géants technologiques (Amazon, Apple, Google, Microsoft, OpenAI, Oracle, Anthropic, Cloudflare) soutiennent publiquement l'adoption des normes NIST PQC et accélèrent leur migration.
- Des sources suggèrent que P-256 aurait été effectivement compromis, bien que les détails techniques restent inconnus et que d'autres algorithmes demeurent sûrs pour le moment.

## Discussion sur Hacker News (202 commentaires)

**Avis positifs** :
- Bruce Schneier représente une source fiable et sobre dans le domaine cryptographique, ses affirmations méritent d'être prises au sérieux même sans confirmation officielle
- La réaction rapide et coordonnée de l'NSA, des agences gouvernementales et des grandes entreprises technologiques suggère un problème concret justifiant une migration d'urgence vers CNSA 2.0
- Le terme 'brisé' en cryptographie a un sens technique précis : une réduction significative de la sécurité (p.ex. 2^128 à 2^85) qui reste inaccessible au grand public mais exploitable par des État-nations
- Une migration hybride combinant algorithmes post-quantiques et elliptiques offre une protection robuste même si l'une des composantes s'avérait faible
- L'absence de détails officiels pourrait être justifiée pour permettre aux infrastructures critiques de se préparer avant que les détails techniques complets soient révélés ou redécouverts

**Avis négatifs** :
- Le manque d'informations officielles précises alimente la spéculation, les rumeurs et crée une panique injustifiée plutôt que d'orienter une action constructive
- P-256 était déjà exclu de CNSA 1.0 depuis 2015 : la divulgation vague d'une faiblesse réputée peut sembler suspecte et manque de justification logique pour le secret maintenu
- Matthew Prince (Cloudflare CEO) a amplifié la panique sur X de manière irresponsable en tant que PDG d'une entreprise publique, puis s'est rétracté, minant la crédibilité des communications
- Il existe un risque que les agences gouvernementales poussent vers des algorithmes post-quantiques eux-mêmes vulnérables ou contrôlés, reproduisant les schémas historiques de compromissions (Dual_EC_DRBG)
- Aucun détail technique, aucune démonstration publique et l'absence de contexte temporel sur l'exploitabilité rendent les conseils pratiques vagues et l'urgence difficile à évaluer

**Top commentaires** :

- [nrvn](https://news.ycombinator.com/item?id=50768988) : The most embarrassing side of this whole story that started this week is "the mist" of ambiguity that has created a rich soil for rumors to grow. NSA's message and call for action is crystal clear and if boiled down to single sentence it looks like that: "Frontier AI/SI companies have responsibly d…
- [thrownawaysz](https://news.ycombinator.com/item?id=50767733) : This comment from reddit seems to be the best guess? \>My bet is a n1/3 algorithm for computing the discret logarithm in elliptic curves over the integers modulo p. This brings down the security of p-256 \(as well as curve25519/x25519/ed25519\), this would drop the security level of such curves from 2…
- [root\_axis](https://news.ycombinator.com/item?id=50768249) : Bruce is a fairly sober character, so I don't take his claims lightly, but we need to stop this pattern of leaking vague rumors from unofficial sources.

---

[Article original](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) · [Discussion HN](https://news.ycombinator.com/item?id=50767100)
