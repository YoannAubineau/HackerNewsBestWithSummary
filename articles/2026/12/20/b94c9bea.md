---
article_fetched_at: '2026-12-20T15:04:10.141944Z'
attempts: 0
content_source: extracted
discussion_comment_count: 233
discussion_fetched_at: '2026-12-20T15:04:08.432478Z'
error: null
guid: https://news.ycombinator.com/item?id=50976255
hn_item_id: 50976255
hn_url: https://news.ycombinator.com/item?id=50976255
image_url: https://opengraph.githubassets.com/f56acfbed9c0c56cd1add85f1f7c818970aabaac3a94337f6777e36f89bd5ead/LEXUGE/robotic
is_ask_or_show_hn: false
llm_input_tokens: 16750
llm_latency_ms: 8882
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1003
our_published_at: '2026-12-20T14:28:40Z'
rewritten_title: Bloquer le trafic d'Anthropic sur vos sites avec nftables ou Cloudflare
source_published_at: '2026-12-20T12:37:23Z'
status: summarized
summarized_at: '2026-12-20T15:05:05.940070Z'
title: Block Anthropic traffic from your websites
url: https://github.com/LEXUGE/robotic
---

## Résumé de l'article

Un guide technique pour bloquer les adresses réseau connues d'Anthropic, suite à l'annonce de l'entreprise en décembre 2026 de restreindre la recherche publique en IA tout en conservant des capacités de recherche internes sans limitation.

- Deux méthodes de blocage : nftables pour les serveurs Linux (charge du fichier anthropic.nft) ou Cloudflare WAF via règle personnalisée
- Pour nftables, les règles filtrent le trafic entrant sur tous les ports/protocoles mais pas le trafic acheminé ; persistance possible via /etc/nftables.d/
- Cloudflare propose deux options : intégrer une règle inline dans l'Expression Editor ou créer une liste d'IP personnalisée au niveau du compte et l'utiliser dans une règle WAF
- Maintenance locale via script Python 3.10+ (data/update.py) pour synchroniser anthropic.json avec les listes d'export ; révision du diff recommandée avant déploiement
- Les CSV importés à Cloudflare ajoutent/mettent à jour les entrées ; suppression manuelle nécessaire pour les adresses retirées

## Discussion sur Hacker News (233 commentaires)

**Avis positifs** :
- Anthropic s'est rendu impopulaire en se présentant comme autorité morale sur la sécurité de l'IA tout en mettant en place des restrictions asymétriques (blocages pour le public, modèles internes non limités) et des safeguards agressifs qui étouffent l'innovation open-source
- Le blocage des crawlers coûteux réduit les factures d'hébergement et empêche les bots de saturer les serveurs avec du trafic non-conversionnaire, ce qui bénéficie aux créateurs de contenu
- Anthropic a annoncé bloquer la recherche publique en modèles de pretraining tout en gardant ses propres outils internes sans restrictions, ce qui constitue une capture réglementaire anticoncurrentielle visant à monopoliser l'IA avancée
- Les créateurs de contenu voient leur travail réutilisé sans compensation, réduisant les incitations à produire du contenu de qualité et menaçant la viabilité du web indépendant
- Le blocage est justifié au moins pour certains acteurs : mieux vaut punir les premiers contrevenants à des normes décentes pour dissuader les autres de suivre

**Avis négatifs** :
- Cibler uniquement Anthropic tout en éparggnant OpenAI, Google, Mistral et d'autres ressemble à une campagne PR et échoue à traiter le problème systémique des crawlers IA de manière cohérente
- Les blocages sont inefficaces à long terme : Anthropic peut contourner via VPNs, proxies résidentiels, Common Crawl, ou en faisant crawler par des utilisateurs humains avec navigateurs normaux
- Pour les utilisateurs finaux et les petites entreprises, cela réduit l'accès à des outils utiles et l'indexation par les IA, créant une dépendance vis-à-vis des grandes entreprises établies et détruisant la découvrabilité
- Le blocage punira les utilisateurs humains légitimes (extensions Claude, outils cloud) bien plus que l'entreprise elle-même, avec des effets de bord dommageables sur les startups et services managés
- La vraie solution n'est pas le blocage réactif mais la réforme légale (respect de robots.txt, licences explicites, compensations) ; sans cadre légal, bloquer est du virtue-signaling futile face à une tendance technologique inévitable

**Top commentaires** :

- [catab](https://news.ycombinator.com/item?id=50976340) : Hello! \(Full disclosure: I am the author. No AI used to create this post. No AI used to create AI-drop.\) Or use AI-drop \(GPL\) and block all misbehaving crawlers. https://rocketgit.com/user/catalinux/ai-drop Presentation: https://rocketgit.com/user/catalinux/ai-drop/artefacts/downl...
- [lez](https://news.ycombinator.com/item?id=50977068) : The better strategy to cripple Anthropic would be to add NO-ANTHROPIC MIT licenses to all our projects, and we should do the equivalent for websites. Just put a big license on the website that Anthropic can in no way reuse, retransmit or process the content found on this site. Then just sue it if i…
- [rikschennink](https://news.ycombinator.com/item?id=50976957) : I’m considering only publishing half of a post and plan to put the crux behind a “I’m human” button. I know it won’t be perfect but it’s killing me that these companies keep stealing my content for profit. I need to do something to become motivated to write again, because with the way things are ri…

---

[Article original](https://github.com/LEXUGE/robotic) · [Discussion HN](https://news.ycombinator.com/item?id=50976255)
