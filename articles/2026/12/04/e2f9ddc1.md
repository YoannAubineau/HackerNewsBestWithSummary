---
article_fetched_at: '2026-12-04T15:35:21.703086Z'
attempts: 0
content_source: extracted
discussion_comment_count: 247
discussion_fetched_at: '2026-12-04T15:35:19.810645Z'
error: null
guid: https://news.ycombinator.com/item?id=50752861
hn_item_id: 50752861
hn_url: https://news.ycombinator.com/item?id=50752861
image_url: https://wojciechkulik.pl/images/covers/accessibility-permission.jpeg
is_ask_or_show_hn: false
llm_input_tokens: 25298
llm_latency_ms: 10121
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1066
our_published_at: '2026-12-04T14:58:51Z'
rewritten_title: macOS 27.3 introduit une procédure d'accord pour la permission «
  System & App Protection Override »
source_published_at: '2026-12-03T21:41:18Z'
status: summarized
summarized_at: '2026-12-04T15:36:25.832979Z'
title: 'macOS 27.3: New "Accessibility" Permission Warning'
url: https://wojciechkulik.pl/blog/macos-27-3-new-accessibility-permission-warning-is-beyond-ridiculous/
---

## Résumé de l'article

macOS 27.3 renomme et modifie le flux d'attribution de la permission autrefois appelée « Accessibility » (depuis 27.0 : « Device Control and Data Access », maintenant « System & App Protection Override »). Cette permission, largement utilisée par les apps de productivité comme Alfred, Raycast ou Rectangle, permet aux applications de contrôler la souris et le clavier, d'interagir avec d'autres apps et d'améliorer le système, mais reste strictement encadrée : elle ne permet pas d'accéder aux champs texte sécurisés, d'enregistrer l'écran ou d'accéder aux fichiers protégés.

- Apple remplace le simple accès par Paramètres système par une procédure effrayante en 9 clics, avec un grand icône d'avertissement rouge et des messages alarmistes et imprécis.
- Le dialogue affirme à tort que l'app pourra accéder à tous les fichiers et aux comptes bancaires/médicaux, ce qui est trompeur puisque la permission ne garantit pas cet accès et nécessite souvent l'intervention de l'utilisateur.
- Cette approche décourage les utilisateurs d'installer des apps tierces légitimes (notamment les petits développeurs) en les faisant croire qu'il s'agit de malware, sans pour autant améliorer la sécurité réelle.
- Apple montre le même avertissement pour les apps App Store (sandboxées et limitées) et les apps non-App Store, sans tenir compte des différences de risque.
- Le problème fondamental est que la permission est trop large : au lieu de scènes d'effroi, Apple devrait subdiviser cette permission en plusieurs permissions spécifiques avec des objectifs et des portées clairs.

## Discussion sur Hacker News (247 commentaires)

**Avis positifs** :
- Le dialogue alerte correctement les utilisateurs sur les risques réels : une app avec accès complet peut lire les messages, les cookies de navigateur, les fichiers supprimés récemment et contrôler d'autres applications
- La complexité du dialogue est justifiée par l'émergence des agents IA (Muse, Claude, etc.) qui pourraient exploiter ces permissions sans que l'utilisateur comprenne les conséquences
- Les utilisateurs non-techniques ne savent pas que donner l'accès complet signifie vraiment donner un contrôle total de la machine, et ils ont besoin de cette mise en garde
- Le dialogue force un consentement explicite plutôt que passif, réduisant le risque que les utilisateurs cliquent automatiquement sans réfléchir
- Apple tente de protéger les utilisateurs des malwares et des applications compromises via des mises à jour malveillantes, pas seulement des intentions actuelles des développeurs

**Avis négatifs** :
- Apple refuse de fournir des permissions granulaires : c'est tout ou rien, forçant les apps légitimes (gestionnaires de presse-papiers, magnifieurs d'écran) à demander un contrôle complet qu'elles n'utilisent pas réellement
- Le dialogue est trompeur en suggérant une granularité (9 cases à cocher) alors qu'en réalité l'utilisateur doit accepter TOUT pour obtenir une seule permission, créant une illusion de contrôle
- La fatigue des alertes rend les utilisateurs indifférents : avec des dizaines de dialogues d'alerte macOS par jour, les gens cliquent sans lire, réduisant l'efficacité du mécanisme
- Apple a créé ce problème lui-même en bloquant les APIs fines, puis répond par la peur plutôt que de corriger son système de permissions défaillant depuis des années
- Cela décourage les petits développeurs de qualité tout en ne ralentissant pas les acteurs malveillants qui utilisent des tactiques sociales ou des mises à jour compromises pour contourner les avertissements

**Top commentaires** :

- [fitzlol](https://news.ycombinator.com/item?id=50753289) : What class of user is this dialog a problem for? People who already know how the Mac security model works can click past it. But people who don't already know the power that is granted to apps with full disk access or screen control, who may be used to the iPhone security model, definitely need to…
- [jackhogan11](https://news.ycombinator.com/item?id=50753390) : I've seen so much discourse online about these warning/scare screens. I really don't understand what the big deal is with these. They accurately depict what an app can do. After some close calls with Muse doing stuff it really shouldn't even with access to just my calendar \(like almost cancelling f…
- [dofm](https://news.ycombinator.com/item?id=50753213) : « Take a look at the last point. It says that “Full Disk Access” allows the app to take actions on websites you’re signed in to. What?! » Is this wrong? It seems correct to me. \> If that was the intention, they should clearly state that this is a potential risk, not something that the user grants b…

---

[Article original](https://wojciechkulik.pl/blog/macos-27-3-new-accessibility-permission-warning-is-beyond-ridiculous/) · [Discussion HN](https://news.ycombinator.com/item?id=50752861)
