---
article_fetched_at: '2026-12-29T11:52:39.846850Z'
attempts: 0
content_source: extracted
discussion_comment_count: 547
discussion_fetched_at: '2026-12-29T11:52:38.501367Z'
error: null
guid: https://news.ycombinator.com/item?id=51097445
hn_item_id: 51097445
hn_url: https://news.ycombinator.com/item?id=51097445
image_url: https://downloads.intercomcdn.com/i/o/lupk8zyo/792494/717b10d3ebd874823db64841659b/76f3062d78ebbb04863fb1de3ef9cca0.png
is_ask_or_show_hn: false
llm_input_tokens: 37544
llm_latency_ms: 8410
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 896
our_published_at: '2026-12-29T11:14:27Z'
rewritten_title: Anthropic désactive un test de prévention de fraude dans Claude et
  supprime les données collectées
source_published_at: '2026-12-29T01:18:53Z'
status: summarized
summarized_at: '2026-12-29T11:53:11.904310Z'
title: Removing a fraud prevention test from Claude
url: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
---

## Résumé de l'article

Anthropic a désactivé un test de prévention de fraude exécuté en décembre 2024 sur moins de 10% des comptes personnels Claude Desktop, et supprime toutes les données collectées. Le test avait pour objectif d'identifier les comptes frauduleux et les abus, mais le code utilisé était plus large que nécessaire et a créé une confusion sur les données réellement collectées.

- Le test s'est déroulé du 15 au 27 décembre 2024 sur une minorité de comptes Free, Pro, Max et Ultra, sans affecter les plans Team, Enterprise, ni les comptes API
- Les données collectées portaient sur les identifiants d'appareil, le matériel, les paramètres système et de sécurité, les paramètres réseau et région — mais jamais sur les conversations, documents ou contenu tapé par l'utilisateur
- Anthropic reconnaît que le code était trop permissif et aurait pu accorder l'accès à des données non collectées, et s'engage à plus de transparence lors de futurs tests
- Les utilisateurs doivent mettre à jour Claude Desktop à la version 20.3155.2 ou plus récente pour supprimer le code inactif ; les données sont automatiquement supprimées sans action requise
- Les applications iOS et Android contenaient un code similaire, également désactivé, avec suppression des données lors des prochaines mises à jour

## Discussion sur Hacker News (547 commentaires)

**Avis positifs** :
- La collecte de données décrite (identifiants matériels, système d'exploitation, paramètres réseau) est comparable aux pratiques courantes des outils anti-fraude et anti-triche dans les jeux vidéo ou d'autres secteurs
- Anthropic a au moins retiré la fonctionnalité et supprimé les données après découverte, montrant une certaine capacité à réagir aux critiques externes
- Le test a été limité à moins de 10 % des comptes et n'a pas affecté les comptes Team/Enterprise, suggérant une portée relativement restreinte pour une expérience

**Avis négatifs** :
- Le code malveillant était chiffré et caché, activé à distance sans consentement explicite des utilisateurs, ce qui constitue une forme de trojan/malware peu importe la justification
- Anthropic n'offre aucune excuse véritable, ne reconnaît pas le tort commis, et affirme explicitement qu'elle reconduira des tests similaires à l'avenir
- La réponse est un non-réponse aux questions critiques (notamment « Mon compte a-t-il été inclus ? »), avec suppression rapide des données avant que les utilisateurs ne puissent vérifier ou recourir légalement
- Anthropic viole la confiance de manière répétée : collecte de données de copyright massifs, fermetures de compte sans remboursement, et ce nouvel incident représente le énième mensonge d'une entreprise qui prêche l'éthique en IA
- La publication elle-même semble générée par Claude, dégageant un ton factice et manipulateur typique de l'IA, ce qui aggrave l'impression de mépris pour les utilisateurs et renforce l'hypothèse d'une culture d'entreprise toxique

**Top commentaires** :

- [Chance-Device](https://news.ycombinator.com/item?id=51101178) : Just a reminder here to boycott Anthropic. Cancel your personal subscriptions, do not use Claude models through a third party provider, and ask your employer to cancel any contracts directly with Anthropic. There is by now a litany of reasons not to support the company. Claude is untrustworthy and…
- [shlewis](https://news.ycombinator.com/item?id=51098049) : « Was my account included?\> \> The test ran on fewer than 10% of Free, Pro, Max and Ultra accounts using Claude Desktop between December 15 and 27. We are deleting the data collected as part of this test. » What kind of an answer is this? How come they themselves ask the question and then not answer?
- [stsch](https://news.ycombinator.com/item?id=51100732) : Not saying that this isn't evil, but: People are dumping everything they got into the AI labs, including source code, IP and very private information, through a harness that's more capable than any RAT out there. Maybe some people should take some steps back and look at what they have actually been…

---

[Article original](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) · [Discussion HN](https://news.ycombinator.com/item?id=51097445)
