---
article_fetched_at: '2026-12-02T06:23:45.803795Z'
attempts: 0
content_source: extracted
discussion_comment_count: 76
discussion_fetched_at: '2026-12-02T06:23:28.876673Z'
error: null
guid: https://news.ycombinator.com/item?id=50702171
hn_item_id: 50702171
hn_url: https://news.ycombinator.com/item?id=50702171
image_url: https://substackcdn.com/image/fetch/$s_!O6ao!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa4ed0d90-d517-4254-9ca3-56c1434d6cd7_2048x1512.png
is_ask_or_show_hn: false
llm_input_tokens: 12777
llm_latency_ms: 8599
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1022
our_published_at: '2026-12-02T06:22:23Z'
rewritten_title: Comparaison visuelle de cinq architectures d'agents logiciels et
  leurs différences
source_published_at: '2026-11-30T16:45:17Z'
status: summarized
summarized_at: '2026-12-02T06:29:35.815323Z'
title: A Visual Guide to Agent Harnesses
url: https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses
---

## Résumé de l'article

Un agent logiciel est un modèle de langage augmenté d'une architecture (harness) qui ajoute mémoire, outils et capacités d'interaction avec l'environnement. Cet article compare cinq implémentations : TinyAgent (éducatif, 600 lignes), Pi (minimaliste, 100k lignes), OpenCode (serveur partagé), Hermes (assistant personnel) et OpenClaw (l'architecture la plus complexe avec 30+ canaux de chat).

- Toutes les architectures utilisent la boucle ReAct (raisonner → agir → observer) pour orchestrer les appels d'outils, mais diffèrent sur la compaction de contexte (Pi : résumés LLM, OpenClaw : mémoire distribuée sur plusieurs jours).
- Pi introduit des fonctionnalités clés : édition chirurgicale de fichiers, troncature des logs, branchement de conversations comme dans git, et direction en temps réel de l'exécution.
- OpenCode ajoute un serveur HTTP et une base de données SQLite pour permettre plusieurs clients partageant une session, utilise le Code Mode pour enchaîner les appels d'outils et crée des sous-agents pour compresser les tâches de lecture.
- Hermes enrichit l'architecture avec une couche assistant personnel : 50+ compétences bundlées, USER.md et MEMORY.md pour la personnalisation, apprentissage de nouvelles compétences via agent de révision, et sous-agents parallèles.
- OpenClaw est la plus complexe : multicanal (sessions privées vs groupe), heartbeat toutes les 30 minutes pour détecter tâches, mémoire hybride RAG (BM25 + embeddings), et "dreaming" nocturne (consolidation en trois étapes : light, deep, REM).

## Discussion sur Hacker News (76 commentaires)

**Avis positifs** :
- Les harnesses permettent de guider efficacement les LLM locaux plus petits en leur fournissant des outils et une structure, contrairement aux modèles frontière qui peuvent fonctionner avec peu de guidance
- Pi excelle par sa minimalité et sa capacité à s'auto-étendre : l'agent peut modifier le harness lui-même en écrivant des extensions, créant un cycle vertueux d'amélioration continue
- Les choix architecturaux du harness (outils, prompt, structure) impactent significativement les performances du LLM et les coûts, justifiant l'investissement en ingénierie des harnesses
- Les API bien définies et les 'seams' (points d'extension) préviennent l'accumulation de code mal structuré et facilitent l'évolution du système
- L'article est bien écrit avec une prose claire et technique, facile à comprendre comparé à du contenu généré par IA

**Avis négatifs** :
- Les LLM modernes avec capacités de tool calling natif rendent les harnesses moins nécessaires ; on peut obtenir des résultats sans infrastructure élaborée
- Les harnesses ont une durée de vie très courte (estimée à ~3 mois) car les capacités natives des LLM évoluent rapidement, rendant les optimisations obsolètes
- Pi manque de flexibilité profonde : certaines APIs sont limitées, des outils sont en dur (find, grep), et aucun moyen réel de les intercepter ou les remplacer complètement
- Les LLM souffrent d'ancrage cognitif et gèrent mal les changements de faits en contexte long ; aucun harness ne résout vraiment ce problème
- Les harnesses ne résolvent pas le problème de mémoire conflictuelle ou obsolète : les modèles ne peuvent pas correctement reconnaître qu'une information est devenue fausse

**Top commentaires** :

- [kristophph](https://news.ycombinator.com/item?id=50711975) : Still reading the article and so far I really like it. I just wanted to mention how refreshing it feels to read something that is not AI generated prose about a technical subject I want to learn about. Somehow AI prose is still much more "senseless" or confusing to read than what a human would writ…
- [PaulKeeble](https://news.ycombinator.com/item?id=50706049) : Pi's main super power is that it gives the agent the ability to edit the harness, the harness provides skills and tools as the user adds them, which they can do manually from outside pi, within pi or ask the agent to build something and it then accesses the guides to do so. It comes with no skills…
- [raju](https://news.ycombinator.com/item?id=50714572) : Somewhat related—I am currently reading the OPs \(along with Jay Alammar's\) book "An Illustrated Guide to AI Agents: Concepts and Code for Building Agents with LLMs, Tools, and Memory" \(https://www.amazon.com/Illustrated-Guide-AI-Agents-Concepts/...\) and it is very well written. Only upto chapter 5…

---

[Article original](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) · [Discussion HN](https://news.ycombinator.com/item?id=50702171)
