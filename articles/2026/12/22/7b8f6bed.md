---
article_fetched_at: '2026-12-22T16:21:42.571367Z'
attempts: 0
content_source: ask_show_hn
discussion_comment_count: 369
discussion_fetched_at: '2026-12-22T16:21:37.619046Z'
error: null
guid: https://news.ycombinator.com/item?id=51002896
hn_item_id: 51002896
hn_url: https://news.ycombinator.com/item?id=51002896
is_ask_or_show_hn: true
llm_input_tokens: 29170
llm_latency_ms: 5188
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 558
our_published_at: '2026-12-22T15:34:43Z'
source_published_at: '2026-12-22T07:21:28Z'
status: summarized
summarized_at: '2026-12-22T16:22:03.497654Z'
title: 'Ask HN: Where did you move to from Claude Code'
url: https://news.ycombinator.com/item?id=51002896
---

For the past year I’ve been paying Anthropic for a max subscription, and was very happy with the results.

With the recent guardrails changes, I no longer trust the model to write secure code.

Where did you move your agentic coding to? Do you pay subscription or per token? What harness do you use?

Thanks!

## Discussion sur Hacker News (369 commentaires)

**Avis positifs** :
- Les modèles alternatifs (DeepSeek, Gemini Neon, Astra 6.3, Mistral) offrent un bon rapport qualité-prix et suffisent pour la plupart des tâches de codage, même pour du travail sérieux.
- Les harnesses open-source (Pi, OpenCode, OpenChamber) offrent plus de flexibilité, permettent de basculer entre modèles et fournisseurs, et évitent la dépendance à un seul éditeur.
- Les modèles locaux (DeepSeek, Qwen) deviennent suffisamment performants pour remplacer les modèles frontier dans beaucoup de cas, avec des économies substantielles et plus de confidentialité.
- Google Gemini Neon et les modèles d'OpenAI offrent une expérience utilisateur plus naturelle, sans jargon AI excessif, et génèrent du code de qualité comparable à Claude.
- La diversification entre plusieurs modèles et fournisseurs (frontier pour la planification, modèles bon marché pour l'exécution) améliore la vélocité de développement tout en réduisant les coûts.

**Avis négatifs** :
- Les modèles open-source et alternatifs restent significativement moins capables que les modèles frontier (Claude Opus, GPT-6) pour les tâches complexes et l'architecture logicielle.
- Anthropic renforce les restrictions sur les harnesses tiers et applique des refus arbitraires, ce qui rend la plateforme moins fiable et plus coûteuse à long terme.
- Les modèles chinois (DeepSeek, GLM) posent des problèmes potentiels de confidentialité et de sécurité des données, particulièrement pour les travaux sensibles.
- Gérer plusieurs abonnements, comptes et providers impose une complexité opérationnelle significative comparée à une solution unique centralisée.
- Basculer entre harnesses et modèles comporte des risques de cache-busting et peut augmenter les coûts réels malgré une apparence d'économie.

**Top commentaires** :

- [abalashov](https://news.ycombinator.com/item?id=51006495) : I've been using mostly Chinese open-weight models for a year and a half \(via OpenRouter\). For smart/important stuff, Kimi K3, for daily drivers \(including our operations chatbot\) GLM-5.3-Flash and DeepSeek-V4.x-Flash, for local pedestrian stuff, Qwen4-35B-A3B \(it's the goat, even though it's an MoE…
- [lukehandcool](https://news.ycombinator.com/item?id=51003632) : I pivoted to 100% open weight models, built my own harness and even started a consulting company for businesses that want to implement local, private AI solutions. Personally I switch models fairly often but lately I most often use DeepSeek V 4.1 Flash. I'm more productive now then I ever have been…
- [andai](https://news.ycombinator.com/item?id=51006470) : You can make your own harness in ~50 lines. Then add any actual missing features by just complaining \(to your harness\). Bash is all you need. Show HN: General purpose AI agent \(coding, bash, web search\) in 69 lines of bash https://news.ycombinator.com/item?id=50918700 I like GUIs though so I used t…

---

[Article original](https://news.ycombinator.com/item?id=51002896) · [Discussion HN](https://news.ycombinator.com/item?id=51002896)
