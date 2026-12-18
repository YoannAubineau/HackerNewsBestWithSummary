---
article_fetched_at: '2026-12-18T18:31:54.806453Z'
attempts: 0
content_source: extracted
discussion_comment_count: 151
discussion_fetched_at: '2026-12-18T18:31:41.784105Z'
error: null
guid: https://news.ycombinator.com/item?id=50947421
hn_item_id: 50947421
hn_url: https://news.ycombinator.com/item?id=50947421
image_url: https://opengraph.githubassets.com/b62c3b4bbba90b48863ec3a8a337a0ef7f038b4f9e14925a53fc5daff05b4020/jonathanmuller/NoModem
is_ask_or_show_hn: false
llm_input_tokens: 15710
llm_latency_ms: 10643
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1213
our_published_at: '2026-12-18T17:58:53Z'
rewritten_title: 'NoModem: implémenter la 4G LTE sur un ESP32-S3 sans modem ni carte
  SIM'
source_published_at: '2026-12-18T05:40:48Z'
status: summarized
summarized_at: '2026-12-18T18:33:23.356632Z'
title: 'NoModem – LTE on a $5 ESP32-S3: no modem chip, no SIM card'
url: https://github.com/jonathanmuller/NoModem
---

## Résumé de l'article

NoModem est un projet qui transforme la radio Wi-Fi d'un microcontrôleur ESP32-S3 (coûtant environ 5 dollars) en téléphone 4G LTE fonctionnel, sans matériel supplémentaire ni puce modem dédiée. Le projet utilise une radio logicielle (SDR), une pile LTE en logiciel basée sur srsRAN, et un SoftSIM (profil SIM en fichier) pour établir une connexion réseau mobile réelle et échanger du trafic UDP et TCP.

- Le cœur technique repose sur la radio Wi-Fi reprogrammée en tant que radio logicielle (SDR) pour lire et émettre les signaux I/Q, associée à une implémentation logicielle complète du protocole LTE et d'une SIM virtuelle (fichier de profil).
- La transmission est restreinte aux laboratoires de test avec équipement autorisé et fréquences licenciées ; la réception (scanning) est généralement légale dans la plupart des pays.
- Le scanner de cellules intégré détecte les tours à proximité sans transmettre ; la configuration requiert un ESP32-S3 avec 4 Mo de flash minimum, une antenne optionnelle et un profil SoftSIM valide.
- 24 tests consécutifs ont démontré la connexion au réseau, l'obtention d'une adresse IP et l'échange de trafic DNS, UDP et TCP en utilisant une interface réseau standard (sockets ordinaires).
- Le projet est open source sous AGPL-3.0, avec limitation de MTU à 80 octets, durée de lien d'environ une minute, et obligation de charger le profil SIM après chaque redémarrage.

## Discussion sur Hacker News (151 commentaires)

**Avis positifs** :
- Réalisation technique impressionnante : utiliser un ESP32-S3 à 5$ pour implémenter une couche LTE par logiciel, sans puce modem dédiée, est un exploit d'ingénierie comparable à la réappropriation du RTL-SDR pour les communications radio.
- Réutilisation créative du matériel existant : exploit intéressant d'une capacité du WiFi comme radio logicielle, montrant comment du matériel bon marché déjà omniprésent peut être repurposé de manière innovante.
- Applications pratiques légitimes : permet la mesure de force de signal des tours cellulaires, la géolocalisation, les réseaux hors réseau ou IoT locaux, et les déploiements de petits laboratoires LTE avec coûts réduits.
- Réduction des coûts pour l'IoT : offre une alternative bon marché aux modules LTE industriels onéreux, notamment pour les systèmes embarqués et capteurs distants nécessitant une bande passante supérieure à LoRa.

**Avis négatifs** :
- Utilisation fortement limitée par les réglementations : certification FCC/CE très coûteuse et procédure longue requise pour toute utilisation légale, appareil limité à une utilisation en laboratoire Faraday avec équipement RF de test très cher (~2000$+).
- Documentation suspecte écrite par IA : code et explications en langage Claude problématique, remplis de répétitions et détails inutiles, rendant le projet difficile à comprendre et maintenir; absence de justifications techniques profondes sur les limitations réelles.
- Limitations matérielles sévères : fonctionne uniquement sur bande 2.4 GHz (TDD), incapable de communiquer avec les vrais réseaux LTE FDD réels (600/700/800/1700/1900/2100/2500 MHz); performances limitées (~0.6-2s par paquet), inadapté aux appels audio/vidéo.
- Risques de sécurité réseau : potentiellement contournable dans des réseaux air-gappés grâce à des appareils IoT ubiquitaires (ampoules LED, câbles), ouvrant des vecteurs d'attaque non-détectables par audits USB traditionnels.
- Préoccupations éthiques et légales majeures : potentiel pour le clonage d'IMEI/eSIM, l'usurpation d'identité, l'interférence avec réseaux réels, et l'évasion de surveillance; utilisation en dehors d'un labo constitue une infraction pénale (prison dans plusieurs juridictions).

**Top commentaires** :

- [cmiles8](https://news.ycombinator.com/item?id=50955274) : This looks cool but also highly illegal \(at least in the US\) outside an enclosed lab environment. One can’t just go about blasting RF into the LTE bands. The FCC would not be amused.
- [bluGill](https://news.ycombinator.com/item?id=50950670) : Everyone is now warned there's no such thing as an air gapped network unless it's also inside a good Faraday cage. A nation state level hacker who manages to get one USB stick snuck onto your network can get a phone connection to your cell towers to get further communication. Nation state isn't req…
- [userbinator](https://news.ycombinator.com/item?id=50948793) : This is actually not too surprising, as the low-end have always done most of their signal processing in firmware, so as long as the radio can transmit and receive on the appropriate frequencies \(no chance of getting the 850/900MHz bands with this\) and the CPU is fast enough, this is theoretically p…

---

[Article original](https://github.com/jonathanmuller/NoModem) · [Discussion HN](https://news.ycombinator.com/item?id=50947421)
