---
article_fetched_at: '2026-12-11T05:02:37.991402Z'
attempts: 0
content_source: extracted
discussion_comment_count: 254
discussion_fetched_at: '2026-12-11T05:01:17.250464Z'
error: null
guid: https://news.ycombinator.com/item?id=50841026
hn_item_id: 50841026
hn_url: https://news.ycombinator.com/item?id=50841026
image_url: https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini_transcribe_bundle__blog-header.width-1300.jpg
is_ask_or_show_hn: false
llm_input_tokens: 18249
llm_latency_ms: 8591
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1030
our_published_at: '2026-12-11T04:47:44Z'
rewritten_title: Google annonce Gemini Transcribe 1 et Gemini Transcribe Live 1 pour
  transcription audio précise
source_published_at: '2026-12-10T17:17:34Z'
status: summarized
summarized_at: '2026-12-11T05:03:31.167704Z'
title: Gemini Transcribe 1
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
---

## Résumé de l'article

Google lance deux nouveaux modèles de transcription audio : Gemini Transcribe Live 1 pour la transcription en temps réel sur appels téléphoniques et agents vocaux, et Gemini Transcribe 1 pour la transcription par lot d'enregistrements jusqu'à 8 heures. Ces modèles offrent une meilleure précision que leurs prédécesseurs et intègrent des fonctionnalités avancées comme les horodatages au niveau des mots et la reconnaissance multi-locuteurs.

- Gemini Transcribe Live 1 excelle en transcription en temps réel sur audio 8kHz, avec un taux d'erreur en mots (WER) de 2,6% sur les benchmarks externes, et gère efficacement le bruit de fond et les réponses courtes
- Gemini Transcribe 1 traite les enregistrements jusqu'à 8 heures avec horodatages au niveau des mots, 30% plus rapide que le modèle précédent, et reconnaît jusqu'à 8 locuteurs distincts
- Les deux modèles supportent respectivement 88 et 93 langues, avec précision constante à travers 25 langues majeures et 7 accents différents
- Fonction de vocabulaire personnalisé permettant d'ajouter jusqu'à 1 000 termes spécialisés (noms de médicaments, symboles boursiers, etc.) pour améliorer la précision
- Disponibilité immédiate pour développeurs via Gemini API et Google AI Studio, pour entreprises via Gemini for business, et pour utilisateurs dans l'appli Gemini et YouTube

## Discussion sur Hacker News (254 commentaires)

**Avis positifs** :
- Le modèle offre des améliorations réelles en latence et précision (WER) comparé aux alternatives existantes, particulièrement pour les appels téléphoniques bruyants et les cas d'usage multilingues exigeants
- Pour certains marchés professionnels (médecins, transcripteurs, centres d'appels), le coût de ~0,38$/heure est justifié comparé aux humains coûtant 20$/heure ou plus, et crée de nouveaux marchés qui n'existaient pas avant
- Les modèles ouverts comme Parakeet et Cohere 2 peuvent désormais supporter la transcription en temps réel grâce à des implémentations créatives, ce qui légitime les comparaisons avec les solutions propriétaires
- La transcription automatique en contexte médical et professionnel peut améliorer la documentation et libérer du temps cognitif, contrairement à la croyance qu'elle élimine le traitement critique

**Avis négatifs** :
- Le coût reste injustifié pour la plupart des cas d'usage généraux face aux modèles auto-hébergés (Parakeet, Cohere 2, Qwen) qui sont un ordre de grandeur moins chers et suffisants pour de nombreux besoins
- Les problèmes de confidentialité et de surveillance constante des conversations privées sont profonds : chaque conversation enregistrée et stockée indéfiniment crée un précédent inquiétant de dystopie (similaire à 1984 et Black Mirror)
- La nomenclature produit Google est chaotique et confuse (Gemini Transcribe 1 succède à Gemini 3.5 Transcribe ; les noms d'éléments ne suivent aucune logique cohérente), frustrant les utilisateurs potentiels
- La livraison reste principalement via API cloud, ne répondant pas au besoin crucial de modèles locaux pour la vie privée, l'indépendance vis-à-vis des fournisseurs, et l'absence de dépendance réseau

**Top commentaires** :

- [boplicity](https://news.ycombinator.com/item?id=50841594) : It seems increasingly likely that almost every conversation happening in almost every room will be transcribed and stored indefinitely. The future is looking strange and frightening.
- [daemonologist](https://news.ycombinator.com/item?id=50841140) : Pricing is per-token, estimated blended rate per AI Studio is $0.19 / hour for Transcribe 1 and $0.38 / hour for Live 1. Hard to justify when self-hosted Parakeet or Cohere 2 is an order of magnitude cheaper, unless you really need that WER.
- [eleventen](https://news.ycombinator.com/item?id=50841557) : Cohere 2 is fantastic but does not support a domain word list for known speaker names or technical terms. I'm doing transcription of city council meetings and have resorted to an expensive second pass with an LLM to correct names and other jargon. It looks like Gemini Transcribe could solve that fo…

---

[Article original](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) · [Discussion HN](https://news.ycombinator.com/item?id=50841026)
