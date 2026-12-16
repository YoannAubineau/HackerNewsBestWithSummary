---
article_fetched_at: '2026-12-16T01:49:56.098717Z'
attempts: 0
content_source: extracted
discussion_comment_count: 152
discussion_fetched_at: '2026-12-16T01:49:40.392319Z'
error: null
guid: https://news.ycombinator.com/item?id=50896804
hn_item_id: 50896804
hn_url: https://news.ycombinator.com/item?id=50896804
image_url: https://opengraph.githubassets.com/24b2378e1b9cd26eb61deb52ac7523a317e3888d131f3ddf6923d300abc16530/ds-kimi/keytremor
is_ask_or_show_hn: false
llm_input_tokens: 16762
llm_latency_ms: 9016
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1047
our_published_at: '2026-12-16T00:54:35Z'
rewritten_title: Un chercheur démontre la lecture des frappes clavier MacBook via
  les capteurs de mouvement
source_published_at: '2026-12-14T20:43:21Z'
status: summarized
summarized_at: '2026-12-16T01:52:56.839165Z'
title: 'MacBooks can feel what you type: read keystrokes from the built-in motion
  sensor'
url: https://github.com/ds-kimi/keytremor
---

## Résumé de l'article

Keytremor est un projet de recherche en sécurité qui démontre comment lire les caractères tapés sur un MacBook en analysant les vibrations captées par l'accéléromètre et le gyroscope intégrés. L'accès à ces capteurs ne nécessite aucune permission ni indicateur sur macOS 26 et 27, ce qui permet à n'importe quelle application de capturer les frappes clavier avec 93% de précision dans les tests.

- Les capteurs de mouvement se lisent à 800 Hz sans permission ; chaque frappe crée une signature vibratoire unique selon la position de la touche sur le clavier
- Un réseau de neurones entraîné sur quelques minutes de dactylographie personnelle récupère 93% des caractères tapés et 81,8% des mots complets dans les tests contrôlés
- Le timing des frappes peut être obtenu via HIDIdleTime (compteur de repos du clavier) avec 99,7% de précision, sans permission
- L'attaque a d'abord été décrite dans BRUTUS (arXiv:2609.21569) ; ce projet en fournit une implémentation complète, le code source et des défenses possibles
- Cette démonstration reste limitée à un typiste unique sur un MacBook Air M5, mais un attaquant disposant de plus de ressources pourrait entraîner un modèle générique fonctionnant sur de nouveaux utilisateurs sans données d'entraînement préalables

## Discussion sur Hacker News (152 commentaires)

**Avis positifs** :
- La vulnérabilité est réelle et grave : contrairement au microphone, l'accéléromètre ne requiert aucune permission sur macOS et permet de reconstituer les frappes avec une fidélité suffisante pour extraire mots de passe et identifiants.
- C'est un angle d'attaque nouveau et particulièrement insidieux : chaque application peut accéder à ces capteurs sans alerte utilisateur, contrairement à l'accès microphone ou caméra qui sont protégés.
- Le problème s'étend au-delà des MacBooks : les capteurs de mouvement sont courants sur les appareils mobiles et certains portables, créant une surface d'attaque généralisée que la plupart des utilisateurs ignorent.
- La faisabilité est démontrée : plusieurs commentateurs rapportent avoir construit des prototypes similaires dans les années 2000 et confirment que les timing des frappes et les patterns acoustiques suffisent à reconstruire le texte tapé.
- Une correction est urgente : Apple devrait ajouter des demandes de permission explicites pour l'accès aux capteurs de mouvement, similaires à celles du microphone.

**Avis négatifs** :
- Le microphone reste plus efficace pour cette attaque et ne nécessite pas l'accès physique au capteur d'accélération du laptop, ce qui en fait une menace bien plus pratique pour les attaquants réels.
- La menace requiert que l'application malveillante soit installée ou exécutée sur l'appareil cible, ce qui impose déjà un niveau de compromission significatif.
- L'authentification multifacteur et les normes de sécurité modernes réduisent drastiquement l'impact pratique du vol de credentials basé uniquement sur un nom d'utilisateur et mot de passe.
- Restreindre l'accès aux capteurs de mouvement éliminerait les usages légitimes (applications d'accessibilité, développement mobile, diagnostics matériels), créant une tension entre sécurité et fonctionnalité.
- Les systèmes plus anciens sans protections sophistiquées n'étaient pas nécessairement plus sécurisés : la sécurité par l'obscurité et l'absence d'attaquants intéressés ne constituent pas une véritable sécurité.

**Top commentaires** :

- [nikisweeting](https://news.ycombinator.com/item?id=50905140) : You can do all kinds of crazy things with all the hardware sensors in modern macs: https://pirate.github.io/mac-hardware-toys/
- [teravor](https://news.ycombinator.com/item?id=50897304) : you can do so much better using a microphone. here is one of the first ancient showcases of this: https://github.com/shoyo/acoustic-keylogger one way how you could actually do it these days would be to develop a model which isolates individual acoustic key-actions and clusters them. then you end up…
- [0l](https://news.ycombinator.com/item?id=50897176) : Original paper on which this is based: https://arxiv.org/abs/2609.21569

---

[Article original](https://github.com/ds-kimi/keytremor) · [Discussion HN](https://news.ycombinator.com/item?id=50896804)
