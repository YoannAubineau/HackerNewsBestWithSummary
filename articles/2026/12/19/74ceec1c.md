---
article_fetched_at: '2026-12-19T20:58:37.885041Z'
attempts: 0
content_source: ask_show_hn
discussion_comment_count: 193
discussion_fetched_at: '2026-12-19T20:58:33.183648Z'
error: null
guid: https://news.ycombinator.com/item?id=50968353
hn_item_id: 50968353
hn_url: https://news.ycombinator.com/item?id=50968353
is_ask_or_show_hn: true
llm_input_tokens: 16790
llm_latency_ms: 7907
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 953
our_published_at: '2026-12-19T20:55:24Z'
rewritten_title: Claude Opus 5.5 bloque l'assistance sur code de recherche biomédicale
  avec alerte de safeguards
source_published_at: '2026-12-19T18:29:30Z'
status: summarized
summarized_at: '2026-12-19T20:59:35.580422Z'
title: 'Tell HN: Opus 5.5 refuses to work on any "biology-adjacent" code'
url: https://news.ycombinator.com/item?id=50968353
---

## Résumé de l'article

Un chercheur postdoc rapporte que Claude Opus 5.5, le modèle d'IA d'Anthropic, refuse désormais de l'aider sur du code lié à des analyses de données biologiques après deux mois de fonctionnement normal via l'offre « Claude For Science ». Le modèle affiche un message d'alerte mentionnant des safeguards activés avec le tag « [bio] », sans justification apparente.

- Le chercheur travaille sur l'apprentissage profond appliqué aux cellules sanguines humaines, travail jugé non problématique d'un point de vue biosécurité puisqu'il analyse des données de donneurs sains
- Opus 5.5 refuse désormais toute assistance sur ce type de code, tandis que Claude 3.5 Sonnet continue de fonctionner normalement
- Le blocage s'étend au-delà du code : Opus 5.5 refuse aussi d'aider à rédiger une demande de financement pour un outil de bioinformatique générique
- Plusieurs chercheurs d'le même institut avaient souscrit au même forfait « Claude For Science » au tarif avantageux de 100 dollars
- Le chercheur souligne l'absence de loyauté envers les fournisseurs d'IA et l'imprévisibilité de leurs politiques d'accès

## Discussion sur Hacker News (193 commentaires)

**Avis positifs** :
- Les garde-fous d'Anthropic sur les sujets biologiques sont bien documentés et prévisibles, ce qui permet aux utilisateurs de se tourner vers des alternatives comme Gemini, DeepSeek ou OpenAI sans perte monétaire significative
- Les refus massifs de Claude justifient l'accélération du développement des modèles open-weight (DeepSeek, Qwen, Mistral) qui deviennent compétitifs et offrent une véritable liberté d'utilisation sans restrictions arbitraires
- Un programme de vérification scientifique officiel existe (Life Sciences Verification Program) pour débloquer les garde-fous pour les chercheurs légitimes, montrant une tentative de Anthropic de concilier sécurité et accès
- Les restrictions incohérentes et non transparentes d'Anthropic démontrent le besoin critique d'une régulation gouvernementale ou d'une transition vers des modèles publiquement financés et contrôlés

**Avis négatifs** :
- Les garde-fous biologiques sont excessivement larges et touchent même des requêtes bénignes (mitochondries, TCR sequences, recommandations nutritionnelles), entravant la recherche académique légitime et ralentissant l'innovation scientifique
- Anthropic utilise probablement ses restrictions de sécurité comme stratégie anticoncurrentielle pour geler les chercheurs externes tout en développant en interne ses propres applications biopharma et brevets avec des modèles non limités
- Le comportement d'Anthropic est incohérent et non-déterministe : certains utilisateurs reçoivent des refus arbitraires tandis que d'autres n'en rencontrent pas, ce qui crée une expérience utilisateur imprévisible et frustrante
- Les alternatives (OpenAI, Gemini, DeepSeek) appliquent également des restrictions croissantes, suggérant que la solution du marché libre ne fonctionne pas et que toutes les entreprises de frontier AI convergeront vers le gatekeeping

**Top commentaires** :

- [rcr-anti](https://news.ycombinator.com/item?id=50968657) : I work AI IT at an R1 and help our researchers with AI tooling. Claude has been unusable for our bio or chem folks since Fable 5. It's random, sometimes it works sometimes it doesn't, and depends on the field, but the unreliability is the real issue. Technically there's a certified researcher thing…
- [galenptacek](https://news.ycombinator.com/item?id=50969940) : Anthropic is testing a business model where they continue to offer you access to "frontier models," but lock specific valuable capabilities \(training deep learning models for biopharma, designing microfluidic devices, cybersecurity work\) behind model safeguards. The keys to get past safeguards will…
- [odyssey7](https://news.ycombinator.com/item?id=50968955) : This is a great argument for why Anthropic should be regulated as a utility, made available for all, without being allowed to pick and choose its customers, at a price regulated by the government to ensure affordability. I remember when Andrew Ng was saying that AI would someday be like electricity…

---

[Article original](https://news.ycombinator.com/item?id=50968353) · [Discussion HN](https://news.ycombinator.com/item?id=50968353)
