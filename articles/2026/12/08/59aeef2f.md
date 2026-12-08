---
article_fetched_at: '2026-12-08T22:51:28.406096Z'
attempts: 0
content_source: extracted
discussion_comment_count: 361
discussion_fetched_at: '2026-12-08T22:51:19.513304Z'
error: null
guid: https://news.ycombinator.com/item?id=50810966
hn_item_id: 50810966
hn_url: https://news.ycombinator.com/item?id=50810966
image_url: https://storage.googleapis.com/gweb-uniblog-publish-prod/images/nano-banana__blog-header__light__16-9.width-1300.png
is_ask_or_show_hn: false
llm_input_tokens: 29710
llm_latency_ms: 9979
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1101
our_published_at: '2026-12-08T22:02:49Z'
rewritten_title: Nano Banana 3 offre des contrôles créatifs précis pour l'édition
  d'images
source_published_at: '2026-12-08T17:03:55Z'
status: summarized
summarized_at: '2026-12-08T22:51:48.495087Z'
title: Nano Banana 3
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
---

## Résumé de l'article

Nano Banana 3 est un modèle de génération et d'édition d'images lancé par Google qui permet aux utilisateurs de modifier des images avec une précision accrue via des contrôles granulaires et une meilleure compréhension spatiale des objets.

- Isoler et éditer des objets individuels sans affecter le reste de l'image, grâce à une meilleure reconnaissance spatiale et la capacité à diviser les images en calques distincts
- Nouveaux contrôles créatifs : recolorisation par code hex, modification des polices, création de fonds transparents, et édition de texte en direct via sorties SVG
- Améliorations de la cohérence entre éditions successives, meilleure qualité visuelle et rendu de texte, support des rapports d'aspect variables
- Intégrations dans les outils existants (Adobe, Figma, Comfy, Unreal Engine) et lancement global via Gemini app, Google Search et API
- Système de vérification d'authenticité : chaque image générée porte un filigrane SynthID imperceptible et des credentials C2PA pour tracer l'origine et l'historique d'édition

## Discussion sur Hacker News (361 commentaires)

**Avis positifs** :
- Amélioration significative de la compréhension physique et spatiale : génère des diagrammes corrects (par ex. zipper merge), gère mieux les objets complexes (camions à 4 essieux, ailes de voiture) et évite les erreurs manifestes des versions précédentes
- Qualité visuelle supérieure avec esthétique plus naturelle : moins de saturation excessive, meilleure profondeur de champ, couleurs plus réalistes et moins d'artefacts typiquement 'IA' comparé à NB 2.1
- Avancées techniques impressionnantes : support des images transparentes, édition sélective d'objets sans altérer le reste de la scène, génération en couches (arrière-plan, objets, texte) et vitesse de génération améliorée
- Accessibilité immédiate et tarification compétitive : disponible gratuitement sur gemini.google.com, coût identique à NB 2.1 (75% moins cher que NB Pro), intégration sans friction avec les services Google
- Approche utilisateur-centric : accent sur le contrôle créatif et l'édition itérative plutôt que sur la génération unique, comparable aux workflows traditionnels d'illustration

**Avis négatifs** :
- Persistent inability to handle certain fundamental visual patterns : échoue toujours sur des tests simples comme les nœuds correctement noués, les chaînes de hôtel, les dés à six faces, et génère régulièrement des détails absurdes (4 oranges pour 3, blinker mal positionnés)
- Préoccupations éthiques sur l'érosion de la confiance aux images et l'amplification de la désinformation : modèle capable de générer des preuves visuelles convaincantes mais fausses à l'échelle massive, risque d'utilisation malveillante en dépassant largement les capacités de Photoshop
- Esthétique homogénéisée et dégradation de l'espace créatif : inonde les espaces publics et numériques de contenu 'slop' générique, risque de remplacer les artistes, photographes et designers sans amélioration qualitative tangible pour la majorité des cas d'usage
- Manque de fiabilité cohérente pour des tâches spécialisées : incompétent pour l'art pixel correctement aligné sur une grille, les palettes limitées, l'animation en sprite sheet et l'esthétique artistique spécifique (pixel art, aquarelle)
- Confusion sur la transparence et l'information : Gemini lui-même ne reconnaît pas correctement NB3, absence d'informations EXIF claires sur le modèle utilisé, et questions persistantes sur la véracité des améliorations revendiquées

**Top commentaires** :

- [scottlamb](https://news.ycombinator.com/item?id=50811205) : I asked it to generate a diagram of cars doing a zipper merge \(on gemini.google.com, using Hydrogen, and as I clicked through something about Nano Banana 3, I assume it handed off the image generation to the new model\). The diagram actually made sense! Previous models produced scenes of carnage wit…
- [seizethecheese](https://news.ycombinator.com/item?id=50812110) : I'm curious how much of an improvement Nano Banana 3 is over 2.1 on straightforward image generation, so I built a throwaway app for HN to see images generated by each model head to head: https://hn-nano-banana-vote.vercel.app/. The prompts are inspired by simonw's pelicans. I asked my agent to gen…
- [ftj](https://news.ycombinator.com/item?id=50811996) : \[disclaimer: Googler\] I have to brag on a colleague's work with this model. @genevieve\_h built a skill that combines generating transparent images with NB3 and parallax scrolling on the web to build absolutely insane websites that in my younger years as a FE developer would've taken MONTHS. Check i…

---

[Article original](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) · [Discussion HN](https://news.ycombinator.com/item?id=50810966)
