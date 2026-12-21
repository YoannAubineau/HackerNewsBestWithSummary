---
article_fetched_at: '2026-12-21T08:09:11.492453Z'
attempts: 0
content_source: extracted
discussion_comment_count: 166
discussion_fetched_at: '2026-12-21T08:09:07.750851Z'
error: null
guid: https://news.ycombinator.com/item?id=50968279
hn_item_id: 50968279
hn_url: https://news.ycombinator.com/item?id=50968279
image_url: https://ca-times.brightspotcdn.com/dims4/default/a7bd201/2147483647/strip/true/crop/1632x857+0+184/resize/1200x630!/quality/75/?url=https%3A%2F%2Fcalifornia-times-brightspot.s3.amazonaws.com%2Fd6%2Fc3%2Ff50376c14f42aaf43a8d2ae5e53a%2Fimg-2241.JPG
is_ask_or_show_hn: false
llm_input_tokens: 17400
llm_latency_ms: 8554
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1001
our_published_at: '2026-12-21T08:03:16Z'
rewritten_title: Un policier de Newport Beach accusé de suivre sa femme via des caméras
  Flock pendant deux ans
source_published_at: '2026-12-19T18:23:30Z'
status: summarized
summarized_at: '2026-12-21T08:10:40.658085Z'
title: SoCal cop tracked wife with Flock cameras for 2 years, prosecutors say
url: https://www.latimes.com/california/story/2026-12-18/newport-beach-police-officer-tracked-ex-wife-daughter-flock-cameras-prosecutors-allege
---

## Résumé de l'article

Erik Geoffroy, officier de police à Newport Beach, a été inculpé de six chefs d'accusation de fraude informatique et d'accès abusif pour avoir utilisé le système de lecteurs automatiques de plaques d'immatriculation Flock de son département afin de suivre son épouse et leur fille adolescente pendant deux ans, entre juin 2024 et juin 2026, selon les procureurs.

- Geoffroy a effectué plus de 1 000 recherches sans but légitime d'application de la loi en utilisant le compte Flock du département durant sa procédure de divorce.
- Il a contourné les exigences de justification des recherches en entrant des numéros de dossiers de police non pertinents pour justifier ses requêtes.
- Il a également utilisé le système de télécommunications de la police californienne pour vérifier les numéros de plaques d'immatriculation de sa femme et sa fille.
- En cas de condamnation sur tous les chefs, Geoffroy risque jusqu'à six ans et quatre mois de prison d'État.
- Cette affaire intervient alors que plusieurs villes de Californie remettent en question l'utilisation des caméras Flock pour des raisons de confidentialité.

## Discussion sur Hacker News (166 commentaires)

**Avis positifs** :
- Le système de Flock a enregistré un audit complet des recherches frauduleuses (numéros de dossiers invalides), permettant aux procureurs de charger l'officier de 6 felonies et établissant une piste d'enquête claire.
- Des mécanismes de contrôle analogues à HIPAA existent ailleurs (hôpitaux, systèmes CJIS) depuis des décennies et permettent de détecter l'abus ; l'absence similaire chez Flock suggère une défaillance de conception intentionnelle ou par négligence.
- L'officier a été rapidement inculpé après découverte, et le cas met en évidence un problème réel qui justifie la réaction légale et l'attention médiatique sur les abus de surveillance.
- Un mandat requis pour chaque recherche, combiné à un audit robuste et à une vérification par une tierce partie, aurait probablement stoppé cet abus bien avant les 2 années d'infraction.

**Avis négatifs** :
- Flock ne peut pas vérifier indépendamment si un numéro de dossier fourni par un officier est légitime ou frauduleux sans accès complet aux enquêtes policières, ce qui poserait ses propres problèmes de sécurité et de confidentialité.
- La responsabilité primaire repose sur l'audit interne du département de police et la supervision, non sur le fournisseur tiers ; les cameramans n'exercent aucun contrôle sur l'utilisation que font les clients de leurs images publiques.
- L'exigence d'un mandat pour chaque accès est irréaliste car les mandats existants couvrent souvent plusieurs semaines/recherches ; forcer un warrant à chaque fois paralyserait les opérations légitimes de maintien de l'ordre.
- La détection d'abus basée sur des patterns (ex: requêtes répétées du même numéro d'immatriculation) générerait probablement trop de faux positifs et noierait les signaux authentiques, rendant le système moins utile pour l'audit réel.
- Accuser Flock d'une responsabilité quasi-gouvernementale sans statut légal formel ou contrats explicites en ce sens est une expansion dangereuse de la responsabilité des tiers vendeurs et établirait un précédent problématique.

**Top commentaires** :

- [chopete3](https://news.ycombinator.com/item?id=50969052) : « \> who use the Flock system must give a reason linked to an investigation for each search, according to prosecutors, but Geoffroy allegedly bypassed this by entering unrelated police report numbers to justify his searches. » This is a failure on the Flock part to not flag this as abuse. In the era…
- [smelendez](https://news.ycombinator.com/item?id=50968538) : Requiring a warrant to run these searches would solve a lot of these problems.
- [mc32](https://news.ycombinator.com/item?id=50968482) : These have to be like HIPAA. Used without cause/authorization \(subpoena, warrant\) you get disciplined or fired for misuse. Have an immutable audit trail.

---

[Article original](https://www.latimes.com/california/story/2026-12-18/newport-beach-police-officer-tracked-ex-wife-daughter-flock-cameras-prosecutors-allege) · [Discussion HN](https://news.ycombinator.com/item?id=50968279)
