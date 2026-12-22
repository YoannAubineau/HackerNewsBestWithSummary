---
article_fetched_at: '2026-12-22T21:45:31.500515Z'
attempts: 0
content_source: extracted
discussion_comment_count: 252
discussion_fetched_at: '2026-12-22T21:45:27.494390Z'
error: null
guid: https://news.ycombinator.com/item?id=51009951
hn_item_id: 51009951
hn_url: https://news.ycombinator.com/item?id=51009951
image_url: https://assets.claude.com/26405c035709d52fa89dc05b741a4bf2a229fac9.png?rect=0%2C72%2C3840%2C2016&w=2400&h=1260&fit=crop
is_ask_or_show_hn: false
llm_input_tokens: 15818
llm_latency_ms: 7165
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 785
our_published_at: '2026-12-22T21:09:37Z'
rewritten_title: Claude Opus 5.6 conserve les données par défaut sauf pour les clients
  enterprise avec options spéciales
source_published_at: '2026-12-22T17:21:32Z'
status: summarized
summarized_at: '2026-12-22T21:46:17.499647Z'
title: Claude Opus 5.6 requires data retention by default
url: https://claude.com/changelog/claude-opus-5-6-data-retention
---

## Résumé de l'article

Claude Opus 5.6, le dernier modèle d'IA d'Anthropic, applique une politique de conservation des données par défaut pour la plupart des utilisateurs, mais offre des alternatives sans conservation aux clients enterprise.

- Les plans Claude Free, Pro, Max et Ultra ne subissent aucun changement de politique de conservation des données
- Pour les clients self-serve sur Claude Platform, Opus 5.6 conserve les données pendant 30 jours avant suppression, sauf cas exceptionnels
- Les clients enterprise peuvent accéder à Zero Data Retention (ZDR) via Claude Platform ou des partenaires cloud d'Anthropic
- Anthropic propose Enterprise Frontier Safeguards (EFS) : les clients chiffrent et stockent eux-mêmes leurs données tandis que les systèmes d'Anthropic surveillent les abus sans accéder aux contenus
- La conservation des données est justifiée par Anthropic pour des raisons de sécurité et de détection des attaques sophistiquées multi-sessions

## Discussion sur Hacker News (252 commentaires)

**Avis positifs** :
- La rétention de données est standard chez tous les grands fournisseurs (OpenAI, Mistral, Google, etc.), pas une exclusivité d'Anthropic
- 30 jours de rétention sont nécessaires pour détecter les usages malveillants et les failles de sécurité, notamment les clés d'entreprise volées
- Les clients Enterprise conservent accès à ZDR (zéro rétention) via contrats négociés, et les options de confidentialité pour refuser l'entraînement restent honorées légalement
- Opus 5.6 offre des améliorations techniques réelles en analyse de code malveillant et autres tâches complexes malgré la controverse

**Avis négatifs** :
- Anthropic élimine progressivement la confiance des utilisateurs individuels en durcissant les restrictions d'accès et refusals sur chaque release
- Le timing et l'absence de clarté ressemblent à un sabotage délibéré : changements de politique en dot release, langage opaque sur la durée et finalité exacte de la rétention
- Le modèle crée une hiérarchie cynique où seules les entreprises riches obtiennent ZDR, forçant les autres à accepter l'extraction de données propriétaires pour entraînement futur
- Pattern global révélateur : refusals croissants, blocages de recherche mathématique/biologie, extraction systématique d'IP clients, tout enrobé d'un discours de sécurité moralisateur typique d'une secte EA
- Les alternatives (Gemini, DeepSeek, Qwen, OpenRouter) rattrappent Claude rapidement, éliminant tout avantage justifiant ces abus

**Top commentaires** :

- [Aurornis](https://news.ycombinator.com/item?id=51011589) : This is a weird page to have on their site because it doesn't explain anything. If you didn't have an Enterprise agreement, Bedrock, or some other explicit ZDR plan then, as far as I can tell, nothing actually changes for you. The standard subscription plans and API already had the 30-day retention…
- [ceroxylon](https://news.ycombinator.com/item?id=51010253) : This is the first Anthropic release I've seen where 90% of the buzz is negative, despite the model being better. I remember really enjoying Midjourney for months, until one day my normal generations were hit with the error "your prompt was safe, but we think the image that was generated goes agains…
- [droidjj](https://news.ycombinator.com/item?id=51010608) : As a lawyer and hacker, I spend a lot of time thinking about how to use AI while maintaining client confidences. I’ve never been able to use Claude for legal work because of crap like this.

---

[Article original](https://claude.com/changelog/claude-opus-5-6-data-retention) · [Discussion HN](https://news.ycombinator.com/item?id=51009951)
