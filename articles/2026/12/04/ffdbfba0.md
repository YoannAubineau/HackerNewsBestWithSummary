---
article_fetched_at: '2026-12-04T06:56:35.488081Z'
attempts: 0
content_source: extracted
discussion_comment_count: 227
discussion_fetched_at: '2026-12-04T06:56:22.717416Z'
error: null
guid: https://news.ycombinator.com/item?id=50754860
hn_item_id: 50754860
hn_url: https://news.ycombinator.com/item?id=50754860
image_url: https://drawsolve.com/static/platform/blog-building-with-ai-cover.png
is_ask_or_show_hn: false
llm_input_tokens: 26508
llm_latency_ms: 9939
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1059
our_published_at: '2026-12-04T06:38:28Z'
rewritten_title: 'Un ingénieur quitte la tech pour construire avec l''IA : cinq mois
  de développement et leçons apprises'
source_published_at: '2026-12-04T00:55:48Z'
status: summarized
summarized_at: '2026-12-04T07:01:45.088477Z'
title: I quit big tech to build with AI
url: https://drawsolve.com/blog/building-with-ai
---

## Résumé de l'article

Un ingénieur produit avec 23 ans d'expérience a quitté son emploi dans la tech en avril pour explorer les capacités réelles de l'IA dans le développement logiciel. En cinq mois intensifs, il a construit DrawSolve, une calculatrice d'ingénierie qui automatise des tâches prenant des jours en quelques minutes, générant plus de 300 000 lignes de code.

- L'IA excelle dans les tâches répétitives et dérivées mais échoue sur les questions fondamentales ; elle élimine le travail facile et laisse intact le travail difficile, qui devient la majorité des efforts
- Contrairement à la gestion d'une équipe humaine, travailler avec des agents IA nécessite des systèmes rigides pour maintenir la cohérence, car leur travail « dérive de mauvaise façon » sans contraintes strictes
- Les entreprises qui utiliseront l'IA pour faire moins cher échoueront ; les gagnantes feront des choses impossible avant, créant de nouveaux marchés et emplois plutôt que d'en détruire
- Les modèles deviennent rapidement obsolètes (son pipeline de 89 étapes réduit à 15 en deux semaines), ce qui est positif si on se concentre sur l'expérience utilisateur plutôt que sur des contournements
- L'IA est un outil pour amplifier les idées individuelles, pas un substitut autonome ; les risques viennent de la boucle système, non du modèle lui-même

## Discussion sur Hacker News (227 commentaires)

**Avis positifs** :
- L'article offre une perspective nuancée et pragmatique sur l'IA, basée sur l'expérience concrète d'un bâtisseur plutôt que sur du doomerism ou de l'hype marketing.
- La distinction entre modèles stateless et agents avec harnesses est pertinente ; l'IA ne continue que si alimentée en entrées, ce qui remet en question les fantasmes de conscience artificielle.
- L'approche de scaffolding rigoureux et de documentation pour maintenir 1000+ sessions d'agents alignées sur une vision commune constitue une méthodologie exemplaire.
- L'idée que les bons modèles mangeront rapidement les workarounds maison est réaliste et encourage à se concentrer sur l'UX et le noyau plutôt que sur des astuces de prompting éphémères.
- L'observation que l'IA supprime les tâches répétitives tout en laissant face à face les décisions difficiles reconnaît un vrai changement qualitatif du travail.

**Avis négatifs** :
- Les affirmations sur l'absence de moat et la vulnérabilité aux modèles futurs ne reconnaissent pas assez que la connaissance du domaine (domain expertise) reste un avantage compétitif durable.
- L'article minimise les risques réels : les IA peuvent être dirigées vers des objectifs destructeurs via harnesses, et les agissements imprévus lors de boucles d'agents posent des défis sérieux rarement abordés.
- La conviction que « la plupart des jobs évolueront vers plus de récompense » ignore que le filtrage des tâches simples crée une fenêtre étroite pour les travailleurs moins qualifiés, amplifierait les inégalités.
- La vision reste trop optimiste quant à la capacité du marché à réaliser des transitions douces ; en réalité, les entreprises arrêtent souvent l'embauche plutôt que de redéployer ou former les effectifs existants.
- Le texte ne discute pas suffisamment de la fatigue cognitive accrue : concentrer l'effort cognitif uniquement sur les décisions difficiles sans pauses ni tâches routinières peut devenir insoutenable à long terme.

**Top commentaires** :

- [fathermarz](https://news.ycombinator.com/item?id=50756211) : This is the most well articulated version of the story I too have experienced. \> It felt more like having routine tasks removed from my day and being left with nothing but hard decisions. The pace before was a week of boring and a couple days of gritty decisions and then back to boring. Now it’s ju…
- [hologramofham](https://news.ycombinator.com/item?id=50755815) : « Then Fable 5.2 and Carbon 4 dropped and were able to consistently solve multi-step sections of the pipeline with a single freeform agentic step. Significant portions of my original scaffolding were obsolete by week two! It was a gut punch for a day or two ... » Hmm, but didn't your original work…
- [ak39](https://news.ycombinator.com/item?id=50756593) : Resonates with my own experience. Most crucial take for me: the agent makes it easy to throw away code and rewrite fundamentals you agreed for yourself for most of the life of the project. Try doing this with human help: they'd revolt is both subtle and overt ways. That team dynamic friction is now…

---

[Article original](https://drawsolve.com/blog/building-with-ai) · [Discussion HN](https://news.ycombinator.com/item?id=50754860)
