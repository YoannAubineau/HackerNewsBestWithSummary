---
article_fetched_at: '2026-12-22T16:21:43.186366Z'
attempts: 0
content_failure_reason: content not usable
content_source: feed_fallback
discussion_comment_count: 391
discussion_fetched_at: '2026-12-22T16:21:38.460943Z'
error: null
guid: https://news.ycombinator.com/item?id=51002442
hn_item_id: 51002442
hn_url: https://news.ycombinator.com/item?id=51002442
image_url: https://cdn.comentr.com/0150CPNGZR000000000C0MENTR/media/content_image/v1/42b92f4df503695e83c2046ac09566a3631b23db4276c2da5c6fb2dbefc01442.0H5NSXXKV3874VHFJTTPR4B631/p1-s4012x736/w1080.webp
is_ask_or_show_hn: false
llm_input_tokens: 27133
llm_latency_ms: 7006
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 726
our_published_at: '2026-12-22T15:34:43Z'
rewritten_title: Claude refuse d'accomplir un audit XSS sur un site personnel sans
  accès défense
source_published_at: '2026-12-22T06:05:14Z'
status: summarized
summarized_at: '2026-12-22T16:22:16.506629Z'
title: Claude won't finish an XSS audit on my own website without “Defense Access”
url: https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27
---

## Résumé de l'article

(unable to load content: content not usable)

## Discussion sur Hacker News (391 commentaires)

**Avis positifs** :
- Les guardrails excessifs créent une asymétrie dangereuse : les attaquants utilisent des modèles sans restrictions (chinois, ablated) tandis que les défenseurs légitimes sont bloqués, rendant la situation moins sûre globalement
- Le problème est structurel : offense et défense en cybersécurité sont intrinsèquement duales, impossible à séparer techniquement, et les classifieurs actuels sont peu fiables et incohérents
- D'autres solutions existent : OpenAI Daybreak, DeepSeek, Mistral et modèles locaux offrent des alternatives sans ces restrictions, poussant les utilisateurs à diversifier leurs outils
- Vérification de propriété possible : des mécanismes éprouvés (DNS, domaine, clés SSH) pourraient permettre des audits de sécurité sur ses propres ressources sans compromettre la sécurité

**Avis négatifs** :
- Impossible de distinguer les intentions légitimes des malveillantes : un attaquant peut prétendre posséder un site, rendant toute vérification insuffisante sans processus lourd et invasif
- Les guardrails reflètent une position défendable : freiner la démocratisation des capacités offensives, même imparfaitement, ralentit les attaques à grande échelle comparé à zéro restriction
- Le coût caché de la confiance : exiger des preuves d'identité (selfie, passeport) est un prix réaliste pour accéder à des outils potentiellement dangereux, comparable aux vérifications bancaires
- Anthropic n'a pas le contrôle total : les modèles chinois et open-source existent déjà sans restrictions, donc les guardrails ne peuvent que ralentir le problème, pas le résoudre
- Le framing des demandes influe : certains utilisateurs obtiennent des audits en reformulant la demande différemment, suggérant que l'outil fonctionne mais nécessite une meilleure communication

**Top commentaires** :

- [gnfargbl](https://news.ycombinator.com/item?id=51007122) : Anthropic has realised that defence and offense are two sides of the same coin, and there's no effective way to facilitate one activity without also facilitating the other. It seems like they're attempting to deal with that dual-use reality by switching all cyber tasks to default-deny, then selecti…
- [landr0id](https://news.ycombinator.com/item?id=51002659) : I'm in Anthropic's CVP program and OpenAI's Daybreak. I've been working on a recompilation project for the Xbox 360's kernel/hypervisor which has multiple known attacks, including one software hypervisor exploit that was discovered and exploited by Grimdoomer publicly last year. I tried running Opu…
- [Teknoman117](https://news.ycombinator.com/item?id=51007016) : It's getting fairly ridiculous. Part of my job is writing device drivers for custom hardware and doing validation work on said hardware. First gpt-6-sol, but now Opus both consider that task to require security access. Nearly all complex hardware has a substantial amount of firmware these days, and…

---

[Article original](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) · [Discussion HN](https://news.ycombinator.com/item?id=51002442)
