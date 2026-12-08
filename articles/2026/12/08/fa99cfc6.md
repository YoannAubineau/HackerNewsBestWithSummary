---
article_fetched_at: '2026-12-08T11:30:44.691075Z'
attempts: 0
content_source: extracted
discussion_comment_count: 109
discussion_fetched_at: '2026-12-08T11:30:39.333513Z'
error: null
guid: https://news.ycombinator.com/item?id=50799662
hn_item_id: 50799662
hn_url: https://news.ycombinator.com/item?id=50799662
image_url: https://cdn.sanity.io/images/rjtqmwfu/web3-prod/37b39b4dbc602a7cf4db2d5034439fec63629787-3840x2160.png?rect=0,72,3840,2016&w=1200&h=630&q=80&fit=crop&auto=format
is_ask_or_show_hn: false
llm_input_tokens: 12529
llm_latency_ms: 8487
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 991
our_published_at: '2026-12-08T10:52:19Z'
rewritten_title: 'Cohere Transcribe 2 et Transcribe 2 Nano : modèles de reconnaissance
  vocale open-weight haute précision'
source_published_at: '2026-12-07T19:49:54Z'
status: summarized
summarized_at: '2026-12-08T11:32:01.783762Z'
title: 'Cohere Transcribe 2: Open-Weight Speech Recognition'
url: https://cohere.com/blog/transcribe-2
---

## Résumé de l'article

Cohere a lancé deux modèles de reconnaissance vocale automatique (ASR) open-weight : Transcribe 2 et Transcribe 2 Nano. Transcribe 2 atteint le taux d'erreur de mots (WER) le plus bas de tous les modèles ouverts sur les benchmarks anglais et multilingues, tandis que Transcribe 2 Nano offre une taille réduite de 450 millions de paramètres tout en rivalisant avec les API propriétaires commerciales.

- Transcribe 2 est le modèle open-weight le mieux classé du leaderboard Hugging Face Open ASR, avec un WER de 4,39% sur sept datasets anglais et 2,55% sur six langues européennes
- Transcribe 2 Nano, avec 450M paramètres, surpasse plusieurs APIs commerciales (ElevenLabs Scribe v3, Mistral Voxtral Mini) et modèles ouverts de plus grande taille
- Les deux modèles affichent une robustesse supérieure sur l'audio bruyant et lointain, les accents variés, les conversations multilingues et les transcriptions longues
- Les modèles incluent des fonctionnalités demandées : horodatage au niveau du mot, détection automatique du langage et modes transcription verbatim/nettoyée
- Lancés sous licence Apache 2.0, ils peuvent fonctionner sur appareil, en cloud privé ou via l'API Cohere Model Vault, avec des performances de débit exceptionnelles (8 700× le temps réel pour Transcribe 2)

## Discussion sur Hacker News (109 commentaires)

**Avis positifs** :
- Modèle open-weight performant avec de bons résultats sur les benchmarks, notamment supérieurs à Whisper v3 large et comparable à ElevenLabs Scribe v3 selon les leaderboards
- Version Nano très compacte offrant des performances proches du modèle complet, permettant une exécution locale efficace sur MacBook et appareils mobiles
- Excellentes performances sur l'audio bruyant et lointain, sans nécessiter d'audio pristine, avec gestion robuste du code-switching et meilleure reconnaissance des caractères spéciaux (ö, C++, etc.)
- Communauté d'utilisateurs satisfaits rapportant une utilisation quotidienne fiable pour la dictation et diverses applications pratiques (édition vidéo, transcription multilangue)
- Timing opportun dans un écosystème ASR en rapide évolution avec plusieurs modèles concurrents de haute qualité

**Avis négatifs** :
- Comparaisons basées sur une version obsolète de MAI-Transcribe ; les benchmarks ne tiennent pas compte de MAI-Transcribe 2.5 lancé récemment, qui pourrait surpasser le modèle Cohere
- Hallucinations catastrophales rapportées par certains utilisateurs en production (génératio de transcriptions entièrement fictives sans rapport avec l'audio), particulièrement en comparaison avec Whisper v3 sur des cas d'usage réels
- Performance inférieure à Whisper v3 large pour certains domaines spécialisés requérant une reconnaissance haute précision et une latence faible, avec des taux d'erreur deux fois plus élevés sur les enregistrements radio
- Pas de support diarization (séparation des locuteurs) directement intégré, contrairement aux besoins exprimés par plusieurs utilisateurs
- Absence de support streaming malgré la demande communautaire explicite pour cette fonctionnalité

**Top commentaires** :

- [boomskats](https://news.ycombinator.com/item?id=50801003) : I use cohere transcribe all day, every day, for everything. I use it with my little hyprvoice fork, with my obsidian plugin, with my agent harness and on my android phone. I run it on my laptop, my strix halo box, and my gaming pc via my tailnet. It is baffling how accurate it is, and how accurate…
- [nxtfari](https://news.ycombinator.com/item?id=50800331) : Automated speech transcription is a use case of mine, and so for those stress-testing these only so much as using them for dictation, I unfortunately have to say they’re all benchmaxxed similarly to how a new Minimax or Stepfun model drops and you’re like wow the scores are amazing — and they are -…
- [driverdan](https://news.ycombinator.com/item?id=50803318) : I have a scanner setup on an SDR to listen to the local police and fire departments with transcription using whisper large v3. I benchmarked this model using my small, manually labeled subset of recordings. WER is about 2x that of whisper large v3, which isn't particularly good \(10%\) but the best I…

---

[Article original](https://cohere.com/blog/transcribe-2) · [Discussion HN](https://news.ycombinator.com/item?id=50799662)
