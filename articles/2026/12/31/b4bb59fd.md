---
article_fetched_at: '2026-12-31T19:17:30.569077Z'
attempts: 0
content_source: extracted
discussion_comment_count: 417
discussion_fetched_at: '2026-12-31T19:16:58.488384Z'
error: null
guid: https://news.ycombinator.com/item?id=51130170
hn_item_id: 51130170
hn_url: https://news.ycombinator.com/item?id=51130170
image_url: https://opengraph.githubassets.com/2ab4a5bf8c9edba05979ec8f2df7d75d4997d55190f0cdd80fb4b4847167cad4/DavidBellamy/claude-sift-beacon-evidence
is_ask_or_show_hn: false
llm_input_tokens: 30541
llm_latency_ms: 8439
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 930
our_published_at: '2026-12-31T18:29:45Z'
rewritten_title: Claude Desktop macOS envoie les titres de conversations privées à
  Sift Science via un traceur de fraude
source_published_at: '2026-12-31T08:50:46Z'
status: summarized
summarized_at: '2026-12-31T19:19:35.648046Z'
title: Claude Sift Beacon Evidence
url: https://github.com/DavidBellamy/claude-sift-beacon-evidence
---

## Résumé de l'article

Anthropic utilise Sift Science, un service tiers de détection de fraude, pour analyser les conversations Claude Desktop sur macOS. Les fichiers de cache extraits montrent que Sift reçoit en texte clair les titres des conversations privées des utilisateurs, associés à l'UUID du compte, l'URL de chat et environ 75 paramètres d'empreinte digitale du navigateur et matériel. Cette transmission s'effectue via un CNAME cloaking (s-cdn.anthropic.com masquant b-0.hexagon-cdn.com) utilisant JavaScript de suivi de doigt (FingerprintJS2).

- Les balises de télémétrie par défaut de Sift capturent les titres des conversations privées, y compris des requêtes personnelles de santé, en texte clair
- Le cloaking CNAME dissimule le vrai domaine de Sift derrière le domaine Anthropic s-cdn.anthropic.com
- L'empreinte numérique du navigateur/appareil (~75 paramètres) est liée directement aux identifiants du compte Claude
- Le corps des messages n'est pas transmis dans cette balise, mais l'auteur note avoir observé des données plus sensibles dans d'autres balises
- Les utilisateurs de Claude Desktop sur macOS peuvent vérifier indépendamment leur propre cache local avec les commandes fournies

## Discussion sur Hacker News (417 commentaires)

**Avis positifs** :
- Sift était listé dans la politique de confidentialité et les sous-traitants d'Anthropic, donc techniquement divulgué, même si de manière peu transparente pour l'utilisateur moyen
- L'envoi de données à des tiers pour la prévention de la fraude et la détection de distillation est légalement justifiable sous GDPR et les lois US de protection des données, avec des exceptions explicites pour ces usages
- Le fingerprinting et la collecte d'analytics client-side sont des pratiques courantes dans l'industrie tech, utilisées par Google, les banques, et les services de détection de fraude
- Anthropic fait face à une réelle menace de distillation par des concurrents, notamment chinois, ce qui justifie certaines mesures de sécurité

**Avis négatifs** :
- Le camouflage du domaine Sift sous une URL Anthropic (s-cdn.anthropic.com) suggère une intention de tromper plutôt que de transparence, même si techniquement divulgué
- Envoyer les titres de conversations en texte brut contenant des données sensibles (santé, etc.) à un tiers semble disproportionné pour la prévention de fraude et n'était pas clairement explicité
- Une entreprise d'IA prétendument leader en sécurité ne peut pas justifier de ne pas pouvoir construire elle-même une simple détection de fraude, ce qui soulève des questions sur les véritables motivations
- Cela représente la sixième incident de confidentialité majeur d'Anthropic en peu de temps, révélant une culture d'entreprise systématiquement hostile à la vie privée des utilisateurs malgré les promesses initiales
- Le contexte récent (refus arbitraires, restriction des modèles ouverts, discours troublants des dirigeants) rend Anthropic structurellement non fiable, peu importe la légalité technique de chaque action

**Top commentaires** :

- [r\_lee](https://news.ycombinator.com/item?id=51130552) : « view beacon received plaintext private conversation titles \(including a personal health query\) » I just don't see how on earth anyone could defend this? this isn't because Anthropic is under some smear campaign, only now are people looking into the shit they're doing. I really wonder what the Cla…
- [jacquesm](https://news.ycombinator.com/item?id=51130197) : From his Twitter post: I had already stopped using Claude, but I just found a third-party fraud tracker that Claude installed unknown to me - Sift Science - disguised under an anthropic domain \(s-cdn.anthropic.com\). My Mac’s local cache proves that across hundreds of background requests, Sift was s…
- [dmarcantonio](https://news.ycombinator.com/item?id=51134291) : I worked at Sift so I have some insight into what Sift does. I'm not defending or trashing any side of this debate. Just telling you what Sift likely does. BTW, when I was there they dropped the Science from their name and go by Sift but people outside use Sift Science. DoorDash used them when I wa…

---

[Article original](https://github.com/DavidBellamy/claude-sift-beacon-evidence) · [Discussion HN](https://news.ycombinator.com/item?id=51130170)
