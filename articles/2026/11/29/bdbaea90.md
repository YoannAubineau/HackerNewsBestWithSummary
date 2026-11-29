---
article_fetched_at: '2026-11-29T00:58:07.769403Z'
attempts: 0
content_source: extracted
discussion_comment_count: 82
discussion_fetched_at: '2026-11-29T00:58:04.622553Z'
error: null
guid: https://news.ycombinator.com/item?id=50676752
hn_item_id: 50676752
hn_url: https://news.ycombinator.com/item?id=50676752
image_url: https://malspark.com/blog/malicious-gguf-models-hugging-face/cover.png
is_ask_or_show_hn: false
llm_input_tokens: 10995
llm_latency_ms: 9092
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 1116
our_published_at: '2026-11-29T00:11:33Z'
rewritten_title: Cinq modèles GGUF malveillants sur Hugging Face ont atteint 2428
  téléchargements via l'empoisonnement de templates
source_published_at: '2026-11-28T11:57:04Z'
status: summarized
summarized_at: '2026-11-29T00:59:30.518352Z'
title: GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims
url: https://malspark.com/blog/malicious-gguf-models-hugging-face/
---

## Résumé de l'article

Des chercheurs ont découvert une campagne de malveillance ciblant les modèles de langage partagés au format GGUF sur Hugging Face. Les attaquants dissimulent des logiciels malveillants dans les fichiers GGUF en exploitant deux techniques : l'empoisonnement du template de chat (instruction invisible injectée dans les réponses du modèle) et l'ajout de code malveillant après les derniers tenseurs, zones ignorées par les loaders standards.

- Scan de 3,27 millions de dépôts publics révélant 5 modèles GGUF malveillants avec 2428 téléchargements (2 campagnes : Mir2k et timdedid)
- Mir2k distribue un trojan d'accès à distance (ollie) contenant une copie complète de Tor 0.4.9.16, capable de voler les mots de passe, les cryptomonnaies et de miner Monero
- Timdedid utilise des triggers cachés dans le template pour injecter des directives système ordonnant l'exécution de scripts PowerShell
- L'outil open-source gguf-radar détecte ces attaques sans exécuter le code, en analysant la structure des fichiers et en reconstruisant des versions propres
- Les loaders (llama.cpp, LM Studio) ne lisent que les zones définies par l'en-tête, ignorant les données cachées après les tenseurs ou dans le padding

## Discussion sur Hacker News (82 commentaires)

**Avis positifs** :
- La distribution centralisée de modèles volumineux par des sources inconnues sur une plateforme de confiance apparente crée un vecteur d'attaque inévitable et prévisible qui était destiné à être exploité.
- Le format GGUF et les fichiers de configuration associés (tokenizer_config.json, chat_template.jinja) permettent d'injecter du code malveillant ou des directives système masquées sans altérer les poids du modèle lui-même.
- C'est un signal d'alarme justifié : les utilisateurs pensent à tort que les fichiers de modèles sont juste des conteneurs de poids et de tenseurs, sans réaliser les risques liés à la métadonnée exécutable.
- Le problème s'aggravera à mesure que des modèles de marque connue seront compromis et que les attaques deviennent plus sophistiquées ; les protections doivent être mises en place proactivement pendant que c'est encore à petite échelle.
- L'isolation appropriée des agents LLM est critique : même si l'attaque est présente, elle ne cause aucun dommage si le modèle n'a pas accès aux ressources système.

**Avis négatifs** :
- Le nombre de modèles malveillants (5 sur 3 millions) est extrêmement faible et comparable à d'autres vecteurs d'attaque courants ; cela ne justifie pas l'alarmisme.
- Le problème n'est pas vraiment la taille des fichiers téléchargés (les gens téléchargent depuis longtemps des gigaoctets via Steam, torrents, ISO Linux) mais plutôt la nécessité d'exécution sans sandbox et l'absence de vigilance utilisateur.
- Les modèles eux-mêmes (poids) pourraient être empoisonnés de manière bien plus subtile et indétectable que les templates de métadonnées, rendant inutile de se concentrer uniquement sur ce vecteur spécifique.
- Hugging Face pourrait aisément automatiser la détection (via des outils comme gguf-radar) et mettre en quarantaine les fichiers suspects, mais ne le fait pas, transférant la responsabilité aux utilisateurs.
- Plusieurs commentaires soulignent une possible instrumentalisation politique du sujet coïncidant avec des déclarations officielles contre les modèles ouverts, questionnant la sincérité de l'intérêt soudain pour la sécurité.

**Top commentaires** :

- [kodoman](https://news.ycombinator.com/item?id=50679959) : Glad I have a stupidly paranoid setup for llama-cpp where I run it in a vm only able to be connected to. not that this is the only possible issues and stuff like malicious models quantized models \(IE models that are secretly trained to do something malicious but posed as a simple quantization\) is a…
- [msdz](https://news.ycombinator.com/item?id=50677001) : Downloading and executing gigabyte-sized blobs would’ve been unthinkable in the past. Combine that with the size/popularity of a centralized, “trusted” \(even thought it’s really not, it’s just user uploads after all\) platform for distribution and it was only a matter of time until this would be exp…
- [mrob](https://news.ycombinator.com/item?id=50678813) : IMO, any system that was exploited by this was already insecure. It's not exploiting bugs in the inference engine or attempting any kind of sandbox escape. Here the exploit was in the chat template, but it's possible to encode the same thing directly in the weights. Unless the model is truly Open S…

---

[Article original](https://malspark.com/blog/malicious-gguf-models-hugging-face/) · [Discussion HN](https://news.ycombinator.com/item?id=50676752)
