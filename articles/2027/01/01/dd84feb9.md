---
article_fetched_at: '2027-01-01T23:02:54.690642Z'
attempts: 0
content_source: extracted
discussion_comment_count: 187
discussion_fetched_at: '2027-01-01T23:02:37.427945Z'
error: null
guid: https://news.ycombinator.com/item?id=51148915
hn_item_id: 51148915
hn_url: https://news.ycombinator.com/item?id=51148915
is_ask_or_show_hn: false
llm_input_tokens: 15868
llm_latency_ms: 9688
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1096
our_published_at: '2027-01-01T22:47:29Z'
rewritten_title: TRELLIS.3, modèle de flow matching 3D sans VAE pour générer et éditer
  la géométrie explicite
source_published_at: '2027-01-01T17:06:58Z'
status: summarized
summarized_at: '2027-01-01T23:04:24.793511Z'
title: TRELLIS.3
url: https://microsoft.github.io/TRELLIS.3/
---

## Résumé de l'article

TRELLIS.3 est un modèle de génération 3D basé sur le flow matching qui opère directement sur la géométrie explicite sans utiliser d'autoencodeur variationnel (VAE). Il permet aux créateurs et agents de composer librement des workflows 3D au moment de l'inférence, en générant ou modifiant des régions sélectionnées de manière itérative.

- Le modèle divise l'espace 3D en blocs de voxels et accepte trois types de conditions optionnelles : le texte et les vues pour décrire ce qu'il faut générer, les ancres 3D pour guider l'alignement spatial, et les surfaces voisines à continuer
- Architecture sparse Transformer de 3,88 milliards de paramètres qui traite simultanément les blocs cibles bruyants et le contexte géométrique propre, avec emballage hiérarchique pour réduire les tokens
- Représentation sans étiquettes inside/outside utilisant un champ de déplacement de surface 4D sur la sphère unité, ce qui permet de modéliser les surfaces ouvertes et la géométrie non-variétale
- Découple l'entraînement du modèle de la conception du workflow : les créateurs ou agents inspectent chaque résultat avant de choisir la région suivante, les références à utiliser et ce qu'il faut conserver
- Supporte des tâches variées (génération complète, édition locale, raffinage détaillé, extension de scène) en utilisant les mêmes poids de modèle simplement en changeant le domaine cible et les conditions

## Discussion sur Hacker News (187 commentaires)

**Avis positifs** :
- La capacité d'édition itérative locale transforme les modèles génératifs en véritables outils plutôt qu'en simples générateurs aléatoires, résolvant des problèmes d'ajustement fin (doigts manquants, détails mal placés) via des passes de raffinement
- Démocratise la création de contenu 3D pour les créateurs sans expertise : des nappes cadeaux personnalisées aux modèles de jouets imprimés en 3D, montrant des applications pratiques et amusantes au-delà du jeu vidéo
- Représente un vrai progrès itératif par rapport à TRELLIS.2 avec meilleure inférence des détails arrière et amélioration générale de la qualité topologique, établissant un nouveau standard pour les modèles génératifs 3D
- Combinaison prometteuse avec les imprimantes 3D abordables (BambuLab, etc.) créant une accessibilité sans précédent pour le prototypage et la fabrication personnalisée

**Avis négatifs** :
- Absence de poids pré-entraînés publiquement disponibles limite fortement l'utilité pratique immédiate ; retard systématique de Microsoft (parfois plusieurs semaines) pour les approbations ralentit l'adoption communautaire
- Qualité de la topologie maillage reste problématique : trous, artefacts, géométrie mal formée ; manque total de wireframes ou polygons counts dans le marketing masque probablement ces faiblesses
- Les images d'entrée générées par IA produisent des modèles 3D avec une 'saveur IA' uncanny similaire aux images générées ; les résultats manquent de nuances humaines, de détails incohérents et de cohérence visuelle nécessaires pour les jeux professionnels
- Saturation du marché et uniformité créative : même parmi les créateurs IA, la fatigue face au contenu répétitif augmente ; les modèles convergent vers les mêmes styles sans moyen de les diriger vraiment différemment
- Manque de transparence marketing : démonstrations montrant principalement des résultats multi-passes itératives plutôt que les sorties brutes, résolutions réelles voxel inconsistantes dans la documentation, absence de démo en direct sur le site

**Top commentaires** :

- [Lucasoato](https://news.ycombinator.com/item?id=51150207) : For Christmas, I used AI to generate 20 different napkin holder 3d models with name tags. For each member of the family I used a different style, for example bridge for the grandma, a bank for the mother in law that still works for investment banks, Pokemon and Shrek for the nephews. I then printed…
- [kami23](https://news.ycombinator.com/item?id=51152822) : I ended up making some 3d models this holiday season for a toy my son got for Christmas. I used Astra and have had pretty good success so far. Blogged about it here\[1\]. This use in particular has made me more excited than other things I've been working on as 3d modeling was something I tried to lea…
- [jjcm](https://news.ycombinator.com/item?id=51151152) : Note: no weights currently. I've been using trellis 2 heavily for a friendslop game I've been working on / playing a ton with my friendgroup called "promptknight". It's essentially a battle royale game, except you prompt your skin. It's a bit of a production workflow \(image -\> trellis 2 -\> 45 separ…

---

[Article original](https://microsoft.github.io/TRELLIS.3/) · [Discussion HN](https://news.ycombinator.com/item?id=51148915)
