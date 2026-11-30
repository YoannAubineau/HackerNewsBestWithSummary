---
article_fetched_at: '2026-11-30T17:53:29.748255Z'
attempts: 0
content_source: extracted
discussion_comment_count: 205
discussion_fetched_at: '2026-11-30T17:53:19.980248Z'
error: null
guid: https://news.ycombinator.com/item?id=50693569
hn_item_id: 50693569
hn_url: https://news.ycombinator.com/item?id=50693569
image_url: https://radar.cloudflare.com/assets/images/og-v2.png
is_ask_or_show_hn: false
llm_input_tokens: 17984
llm_latency_ms: 7206
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 802
our_published_at: '2026-11-30T17:08:40Z'
rewritten_title: L'adoption du chiffrement post-quantique dans les requêtes HTTPS
source_published_at: '2026-11-29T23:31:48Z'
status: summarized
summarized_at: '2026-11-30T17:54:05.027433Z'
title: Post-quantum encryption adoption
url: https://radar.cloudflare.com/post-quantum
---

## Résumé de l'article

Cloudflare a activé l'échange de clés hybride post-quantique sur tous les domaines de son réseau. Le graphique montre l'évolution du pourcentage de requêtes HTTPS utilisant cet échange de clés post-quantique au fil du temps.

- Cloudflare propose un chiffrement post-quantique par défaut sur tout son réseau, incluant ses propres domaines
- L'adoption du chiffrement post-quantique dépend du support côté client (navigateur) et du support côté serveur
- L'échange de clés utilise un modèle hybride, combinant probablement les protocoles classiques et post-quantiques pour la sécurité
- La courbe d'adoption peut servir d'indicateur de la préparation des clients et de la disponibilité du déploiement

## Discussion sur Hacker News (205 commentaires)

**Avis positifs** :
- L'adoption du chiffrement post-quantique est justifiée : même si les ordinateurs quantiques ne sont pas imminents, les données sensibles actuelles pourraient être décryptées rétrospectivement si l'on attend trop longtemps.
- Les schémas hybrides (combinant cryptographie classique et post-quantique) offrent une assurance contre l'échec d'un seul algorithme, sans coût significatif comparé aux énormes clés des algorithmes PQC seuls.
- Cloudflare a atteint 28,7% de support post-quantique sur les origines, ce qui est une progression acceptable dans un écosystème technologique généralement lent à se mettre à jour.
- Les systèmes de transport utilisant ML-KEM et ECC hybrides (comme X25519MLKEM768) démontrent que l'adoption pratique est possible et compatible sans casser les clients.

**Avis négatifs** :
- Les rumeurs sur une rupture potentielle des schémas post-quantiques par l'IA (ML-KEM, ML-DSA) suggèrent que les nouveaux algorithmes n'ont pas été éprouvés aussi longtemps que RSA, créant un risque de remplacer un problème connu par un inconnu.
- Le déploiement de schémas purement post-quantiques (non-hybrides) avant une compréhension suffisante représente une prise de risque prématurée : les nouvelles découvertes mathématiques sur les lattices pourraient affaiblir considérablement ces algorithmes.
- L'infrastructure de Cloudflare reste problématique avec des modes SSL dangereux (Flexible, Full non-strict) présentés comme normaux, ce qui contredit le message de sécurité renforcée.
- Pour la plupart des applications, le délai d'attente jusqu'à l'émergence réelle des ordinateurs quantiques serait plus prudent : les données sensibles sont souvent obsolètes après quelques années et les nouveaux algorithmes pourraient avoir des défauts découverts d'ici là.

**Top commentaires** :

- [nr378](https://news.ycombinator.com/item?id=50698349) : Half the rumours are about RSA breaking \(pre-quantum encryption\), but the other half of the rumours now are about euclidean lattices breaking \(ML-KEM / ML-DSA\), which is post-quantum encryption. It may be that lattice encryption is broken\[1\] but RSA is still fine \(for now\). There's an argument for…
- [nr378](https://news.ycombinator.com/item?id=50700038) : The title of the new Anthropic paper appears to be "Quasi-polynomial quantum algorithms for integral lattices and module lattices of small rank over power-of-two cyclotomic rings"\[1\]. This likely implies some elements of NIST's flagship post-quantum suite are broken: ML-KEM \(Kyber, FIPS 203\), ML-DS…
- [bjoli](https://news.ycombinator.com/item?id=50697272) : I disabled non-hybrid schemes on on a site I run that has about 200hits/h. \(About 400 recurring daily users\). I had no client negotiation issues, except for bots.

---

[Article original](https://radar.cloudflare.com/post-quantum) · [Discussion HN](https://news.ycombinator.com/item?id=50693569)
