---
article_fetched_at: '2026-12-26T23:15:16.322954Z'
attempts: 0
content_source: ask_show_hn
discussion_comment_count: 250
discussion_fetched_at: '2026-12-26T23:15:08.804525Z'
error: null
guid: https://news.ycombinator.com/item?id=51063238
hn_item_id: 51063238
hn_url: https://news.ycombinator.com/item?id=51063238
is_ask_or_show_hn: true
llm_input_tokens: 28622
llm_latency_ms: 5549
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 604
our_published_at: '2026-12-26T22:45:41Z'
source_published_at: '2026-12-26T16:42:17Z'
status: summarized
summarized_at: '2026-12-26T23:15:26.192895Z'
title: 'Ask HN: What is with the whole stop reading code posts?'
url: https://news.ycombinator.com/item?id=51063238
---

TLDR; Code is the most precise behavior specification of a program. Natural language does not offer a precise substitute. Even if we don’t write code, reading code produces the best mental model of what is going on.

The past 6 months has been full of “programming is dead”, “don’t read code”, “just prompt the LLM”, etc posts and speeches. However, I still cannot wrap my head around the idea of what is being proposed for 3 simple reasons:

1 - Reading code vs documentation takes roughly about the same amount of time for an expert in a familiar codebase \(I know it does for me in most cases\). So why would I want to read paragraphs of ambiguous-natural-language descriptions of what the precise-programming-language version is already telling me?

2 - As programmers of “real” systems, which I thus define as systems built by a team \(or person\) upon which other teams \(or people\) depend, we need to have strong mental models of the systems we are responsible for. These mental models are best built by understanding the nuances and details of the decisions that culminate into the system. Said nuances, are thoroughly expressed in the code and often skimmed over in documentation.

3 - I enjoy the work I do. I like providing feedback to juniors \(or colleagues\) and see how their style and quality of decisions improves over time. How are we going to teach programmers \(or LLM operators\) to get better if we don’t review the output of their work?

PS: Please don’t compare jumping from assembly to high-level programming languages, to going from high-level programming languages to LLM prompting. Compilation is fairly determininstic and does not embue undecided behavior in code. LLMs decide behavior. In one, we deletate tedious work in the other we delegate decision.

PPS: I write 99% of my code with LLMs today. I still read in detail all the relevant portions of the code.

## Discussion sur Hacker News (250 commentaires)

**Avis positifs** :
- Les LLM sont maintenant suffisamment bons pour générer du code de qualité comparable ou supérieure à celle produite par la plupart des développeurs, réduisant l'intérêt d'une relecture ligne par ligne
- La vélocité de développement augmente drastiquement quand on délègue au LLM sans bottleneck humain ; les tests automatisés et la validation comportementale sont plus efficaces qu'une relecture manuelle pour attraper les bugs
- Dans les projets à faible risque ou éphémères, vérifier l'output suffit ; lire tout le code devient un coût d'opportunité disproportionné face à la productivité gagnée
- Le code généré par IA est souvent aussi bon ou meilleur que celui écrit par des humains pressés, et les 'bugs' trouvés par relecture manuelle sont rares comparés aux outils automatisés modernes
- La spécification et les tests sont plus importants que la lecture du code pour assurer la qualité ; avec des specs claires et une bonne couverture de tests, lire l'implémentation devient optionnel

**Avis négatifs** :
- Ne pas lire le code génère une perte de modèle mental du système, rendant impossible de raisonner sur les comportements futurs ou les 'what-ifs' sans redemander au LLM continuellement
- Les LLM produisent encore régulièrement du code avec des décisions architecturales sous-optimales, des patterns incohérents, ou des bugs subtils que seul un humain responsable peut identifier et corriger
- Abandonner la relecture crée un problème de responsabilité : sans humain qui lit le code, personne ne peut être tenu comptable des bugs, des backdoors potentiels ou des dégâts en production
- C'est une tendance marketing amplifiée par les entreprises vendant des tokens LLM, avec astroturfing coordonné pour normaliser un workflow non-durable économiquement et techniquement
- Les gains de productivité revendiqués (5-10x) sont surestimés ; la réalité montre des améliorations de 20% au mieux, et cacher les coûts réels (maintenance, dettes techniques, complexité galopante) n'accélère que temporairement

**Top commentaires** :

- [layer8](https://news.ycombinator.com/item?id=51064176) : I largely agree. Just one point: \> Compilation is fairly determininstic and does not embue undecided behavior in code. The crucial difference isn’t determinism, but the ability to reason about the programs behavior based on the source code. You can’t confidently reason about the behavior of softwar…
- [bobmarleybiceps](https://news.ycombinator.com/item?id=51065218) : I think LLMs still produce weird or wrong code frequently enough that important things need to be checked. Maybe it's not often "buggy" per-se, but llms pretty often implement something slightly different than what I prompted \(or was trying to convey in my prompt\). The easiest way to check for stuf…
- [something2](https://news.ycombinator.com/item?id=51063950) : I no longer read code. Not for any philosophical reasons or because I believe that it's the "way of the future". My reasons: 1. Reading code takes me longer than asking another AI agent to summarize the code into a flowchart. For most usecases, this is sufficient. Unless there's a bug I don't need…

---

[Article original](https://news.ycombinator.com/item?id=51063238) · [Discussion HN](https://news.ycombinator.com/item?id=51063238)
