---
article_fetched_at: '2026-12-22T21:45:31.314284Z'
attempts: 0
content_source: extracted
discussion_comment_count: 535
discussion_fetched_at: '2026-12-22T21:45:24.756126Z'
error: null
guid: https://news.ycombinator.com/item?id=51006486
hn_item_id: 51006486
hn_url: https://news.ycombinator.com/item?id=51006486
image_url: https://aurorasilicon.org/og-image.png
is_ask_or_show_hn: false
llm_input_tokens: 33138
llm_latency_ms: 8953
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 915
our_published_at: '2026-12-22T21:09:37Z'
rewritten_title: Aurora Silicon propose Linux sur les Macs Apple Silicon M1 à M6
source_published_at: '2026-12-22T13:38:26Z'
status: summarized
summarized_at: '2026-12-22T21:46:04.331640Z'
title: Linux on Apple Silicon M1-M6
url: https://aurorasilicon.org/
---

## Résumé de l'article

Aurora Silicon est un projet qui développe des installateurs Linux pour les Macs équipés de processeurs Apple Silicon (M1 à M6). Le projet adapte le noyau Linux et les pilotes pour permettre l'utilisation des fonctionnalités matérielles natives comme l'écran, les haut-parleurs et le Wi-Fi.

- Plusieurs distributions Linux sont disponibles à l'installation : Omarchy (distribution maison), Fedora, Arch Linux ARM, Debian, NixOS, avec différents environnements de bureau (KDE Plasma, GNOME) ou shell minimal
- Le projet propose également une édition basée sur Ubuntu avec GNOME ou shell minimal
- Aurora Silicon développe en parallèle les pilotes nécessaires pour faire fonctionner Windows directement sur Apple Silicon, sans virtualisation
- La version bêta du projet est actuellement disponible au téléchargement pour les utilisateurs

## Discussion sur Hacker News (535 commentaires)

**Avis positifs** :
- Support matériel impressionnant : fonctionne sur M1 à M6, avec des performances de batterie proches de macOS et des fonctionnalités comme le deep sleep, le déverrouillage par empreinte digitale, et le trackpad très bien intégré.
- Développement extrêmement rapide grâce à l'IA : nouvelles générations de Mac supportées en 2 jours, utilisation quotidienne en 10 heures, amélioration continue sans limitation idéologique contrairement à Asahi.
- Alternative viable à macOS : permet d'utiliser Linux sur du matériel Apple haut de gamme avec un vrai support GPU, containers natifs (podman/docker) sans VM, et meilleure autonomie batterie que sur PC Linux classiques.
- Infrastructure solide : base sur Asahi Linux et Linux mainline, reconstruction rapide après nouvelle version kernel, support pour plusieurs distros (Fedora, Debian, NixOS, Arch) au lieu d'une seule.
- Communauté accueillante et productive : équipe réactive sur Discord, corrections de bugs avant même de les signaler, développeurs utilisant des outils d'IA pour accélérer les correctifs et pull requests.

**Avis négatifs** :
- Approche 'vibe coding' par IA soulève des doutes : code non vérifié manuellement au niveau de l'OS, qualité à long terme incertaine, maintenance et maintenabilité problématiques comparé à code écrit et audité humainement.
- Association problématique avec Omarchy : distro financée par DHH (fondateur de Rails) connu pour des positions controversées sur l'immigration et les minorités, ce qui jette une ombre sur le projet Aurora malgré la disponibilité d'autres distros.
- Pas d'engagement vers l'upstream mainline : politique explicite de ne pas soumettre au kernel Linux officiel, créant une divergence permanente et dépendance vis-à-vis d'une maintenance downstream.
- Support matériel toujours incomplet : M3 moins bien supporté, certains modèles manquent des fonctionnalités (HDMI, Bluetooth, son selon les variantes), 'everything works' est une survente comparé à la réalité.
- Risques éthiques et légaux : code généré par IA sans traçabilité de provenance peut violer GPL, absence de clean-room reverse engineering contrairement à Asahi, préoccupations légales face aux brevets Apple.

**Top commentaires** :

- [erikwb](https://news.ycombinator.com/item?id=51006575) : Been running the alphas on a M1 Air, an M4 Air, and an M5 Max MBP for a couple of months - it's excellent. Everything works, it's fast, battery is great, deep sleep works, etc. Proud of the team for all the work that's gone into this. More optimization to be done \(M3 models aren't yet great gamers\)…
- [frostbyte64](https://news.ycombinator.com/item?id=51007999) : « get excited it's omarchy » I am not touching anything with omarchy as a base. I will wait for other better forks to come up with M5 support.
- [abc42](https://news.ycombinator.com/item?id=51009525) : I'm happy that Omarchy is rising the bar for hardware support here. Linux ARM has been a really neglected part of the ecosystem, although Asahi Linux did superb pioneering work there. Their insistence of not allowing LLM code has already made them fall behind and it's going to get worse, not better…

---

[Article original](https://aurorasilicon.org/) · [Discussion HN](https://news.ycombinator.com/item?id=51006486)
