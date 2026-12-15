---
article_fetched_at: '2026-12-15T05:56:58.847802Z'
attempts: 0
content_source: extracted
discussion_comment_count: 134
discussion_fetched_at: '2026-12-15T05:56:31.676958Z'
error: null
guid: https://news.ycombinator.com/item?id=50894248
hn_item_id: 50894248
hn_url: https://news.ycombinator.com/item?id=50894248
image_url: https://ethanmarcotte.com/opengraph/no-home-ca1c02374d9c47bb5475721f4446a1b7.png
is_ask_or_show_hn: false
llm_input_tokens: 13625
llm_latency_ms: 8686
llm_models_used:
- anthropic/claude-haiku-4.5
llm_output_tokens: 970
our_published_at: '2026-12-15T05:27:53Z'
rewritten_title: Un designer découvre une tentative d'accès au microphone dans son
  logiciel de conception
source_published_at: '2026-12-14T18:15:13Z'
status: summarized
summarized_at: '2026-12-15T05:57:31.267532Z'
title: No home
url: https://ethanmarcotte.com/wrote/no-home/
---

## Résumé de l'article

Un designer a découvert qu'une fenêtre modale dans son logiciel de conception contenait une icône de microphone active, le mettant face à des questions sur la surveillance audio potentielle. L'incident révèle des enjeux plus larges : la fatigue liée à la multiplication des demandes de permissions, l'absence apparente de réflexion éthique dans le développement produit, et le sentiment d'être constamment trahi par des logiciels qui tentent d'accéder à des données personnelles.

- Une icône de microphone allumée a surgi dans une modal de conception, déclenchant d'abord panique et confusion chez l'auteur
- Après investigation, l'icône menait simplement à une demande de permission macOS, sans enregistrement actif en cours
- L'incident symbolise une question plus profonde : comment les équipes produit en arrivent-elles à concevoir des fonctionnalités de surveillance sans opposition interne
- L'auteur exprime son épuisement face au modèle actuel : permissions fragmentées, politiques de confidentialité opaques, et absence de contrôle réel sur ses propres appareils
- Le vrai souhait n'est pas seulement d'éviter la surveillance, mais de vivre dans une industrie tech qui ne la concevrait même pas comme une option

## Discussion sur Hacker News (134 commentaires)

**Avis positifs** :
- macOS et autres OS modernes offrent des indicateurs visuels (lumière, icône) pour signaler l'accès au micro/caméra, ce qui constitue une avancée importante en matière de transparence utilisateur
- La frustration décrite reflète un malaise largement partagé : accumulation de popups, permissions requises, interruptions du flux de travail et features non demandées devenues la norme industrie
- Le problème systémique révèle des priorités mal alignées chez les éditeurs : métriques d'engagement, croissance perpétuelle et modèles ad-driven créent une incitation naturelle à la surveillance et la manipulation utilisateur
- Les indicateurs de confidentialité macOS (notification de caméra/micro) sont réellement une exception positive montrant qu'une meilleure approche est techniquement possible
- Nommer les produits offensants (Figma, Adobe, ServiceNow) permettrait une responsabilité réelle et aiderait les utilisateurs à faire des choix informés plutôt que de rester anonymes

**Avis négatifs** :
- Le micro de Figma ne s'activait qu'après clic explicite de l'utilisateur : la permission était requise et jamais pré-accordée, donc il n'y avait pas de surveillance réelle, seulement une apparence trompeuse due à la palette de couleurs
- Les modales de permission sont critiquées mais représentent l'alternative nécessaire : sans elles, les apps accèderaient simplement aux ressources sans demander, comme avant les restrictions OS modernes
- Accuser l'industrie entière d'intentions malveillantes occulte que beaucoup de mauvaises décisions UX résultent de l'ineptie ou de l'optimisation métrique plutôt que d'une malveillance délibérée
- Le design du site de l'auteur reste une exception agréable mais ne prouve pas qu'une expérience épurée soit commercialement viable pour les produits complexes à usage quotidien
- Le rejet des features vocales et IA semble catégorique alors que certains utilisateurs, notamment ceux ayant des limitations motrices ou de dactylographie, en deviendraient dépendants

**Top commentaires** :

- [antiloper](https://news.ycombinator.com/item?id=50895864) : « I’m not trying to single out any specific application here » Bad behaviors ought to be called out. It's Figma. Edited to add a link to a video demonstrating this "feature", with the blue mic: https://youtu.be/ZjnmbxmmfPM?t=581 \(and to get the pop up on the canvas itself click on the "generic AI s…
- [makmanalp](https://news.ycombinator.com/item?id=50897677) : « Every product feature is a story about the organization that shipped it. It’s a story about the priorities they set for themselves, and how they allocated time, money, and people. » Amen. \> I couldn’t help but wonder: did anyone on this product team raise any objections when they were asked to bu…
- [zefhous](https://news.ycombinator.com/item?id=50898501) : Only tangentially related, but this made me think of a bad experience I had after a recent iOS update. I was listening to Music, and I felt a surprisingly strong sense of being violated when I unexpectedly heard my music transition between songs. Apparently they decided to turn on their new Song Tr…

---

[Article original](https://ethanmarcotte.com/wrote/no-home/) · [Discussion HN](https://news.ycombinator.com/item?id=50894248)
