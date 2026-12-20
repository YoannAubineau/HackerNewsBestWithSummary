---
article_fetched_at: '2026-12-20T22:58:44.281022Z'
attempts: 0
content_failure_reason: content not usable
content_source: feed_fallback
discussion_comment_count: 45
discussion_fetched_at: '2026-12-20T22:58:36.663989Z'
error: null
guid: https://news.ycombinator.com/item?id=50961089
hn_item_id: 50961089
hn_url: https://news.ycombinator.com/item?id=50961089
image_url: https://res.cloudinary.com/about-gitlab-com/image/upload/v1797628723/n3zdgzfbw4lxqskgkewj.png
is_ask_or_show_hn: false
llm_input_tokens: 6797
llm_latency_ms: 5706
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 650
our_published_at: '2026-12-20T22:49:19Z'
rewritten_title: GitLab.com ajoute la prise en charge des clés SSH post-quantiques
source_published_at: '2026-12-19T03:32:27Z'
status: summarized
summarized_at: '2026-12-20T22:59:55.660435Z'
title: Gitlab.com now supports post-quantum SSH keys
url: https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/
---

## Résumé de l'article

(unable to load content: content not usable)

## Discussion sur Hacker News (45 commentaires)

**Avis positifs** :
- GitLab avance plus vite que GitHub sur le support des clés SSH post-quantiques, comblant un gap en matière de sécurité future
- Le support hybride ML-DSA-44/Ed25519 offre une protection immédiate contre les attaques de type « store-now-decrypt-later » sans attendre les versions futures
- C'est un pas pragmatique et pertinent vers la conformité avec les recommandations officielles (NIST, agences de cybersécurité) en matière de cryptographie post-quantique
- Le support des clés logicielles post-quantiques sur une plateforme majeure encourage l'adoption plus large et l'amélioration des outils (clients, bibliothèques, matériel)

**Avis négatifs** :
- ML-DSA-44 est actuellement la version la plus faible disponible, plus grande et plus lente que RSA-4096 existant, sans bénéfice contre les attaques classiques — il faudrait attendre ML-DSA-87/P-384 pour une véritable amélioration
- Les menaces quantiques concrètes n'existent pas aujourd'hui ; les ordinateurs quantiques cryptographiquement pertinents n'arriveront probablement pas avant plusieurs années, rendant l'urgence discutable
- Support matériel très limité pour les clés post-quantiques (YubiKey seulement en bêta, Secure Enclave de macOS insuffisant) ; la plupart des utilisateurs sont bloqués sur les clés logicielles
- GitLab (comme GitHub) devrait plutôt forcer ou encourager fortement les clés de sécurité (-SK) existantes plutôt que de promouvoir des clés logicielles post-quantiques, qui restent moins sécurisées que le matériel
- L'absence de ML-DSA-87 et l'adoption de ML-DSA-44 divergent des recommandations officielles de l'UE (ECCG) qui omettent explicitement ML-DSA-44

**Top commentaires** :

- [sandeepkd](https://news.ycombinator.com/item?id=50962990) : I really feel a bit stupid from business standpoint. I read the announcement - https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA... and spend quite some good time to update and test for ML-DSA-87 and ML-KEM-1024 in my own product. Turns out everyone else took the easier path for ML-DSA-4…
- [deknos](https://news.ycombinator.com/item?id=50964987) : Why does no one use SLH-DSA? That would, at least for signing, eliminate the need for anything else \(if there's no implementation bug, which is the same or more for lattices\). Especially for Git or SSH i would have thought, this makes sense.
- [deepsun](https://news.ycombinator.com/item?id=50962879) : Cannot do on hardware-backed keys \(like YubbiKey\) :\(

---

[Article original](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) · [Discussion HN](https://news.ycombinator.com/item?id=50961089)
