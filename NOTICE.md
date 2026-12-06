# TekTab SA — maquette du site (dérivée d'un gabarit tiers)

Ce dossier contient une **maquette de travail** : la structure et le design d'un site
existant ont été conservés, mais **tous les textes ont été réécrits** pour TekTab SA et
**tous les visuels d'origine ont été remplacés**.

## Ce qui a été remplacé

| Élément | État |
| --- | --- |
| Textes (10 pages FR) | Entièrement réécrits pour TekTab SA ; aucun paragraphe d'origine conservé (vérifié par comparaison automatique) |
| Nom, logo, favicon | TekTab SA (monogramme + wordmark), logo d'origine supprimé |
| Photos, portraits, galerie | Supprimées du disque ; remplacées par 7 visuels générés (`img/tek/`) |
| Coordonnées, e-mails, téléphone | Remplacés ; adresse et téléphone restent « à confirmer » |
| Noms de personnes | Remplacés par des fonctions |
| Données structurées, métadonnées, liens LinkedIn/Maps | Neutralisés ou réécrits |

## Ce qui reste à faire avant toute mise en ligne

1. **Code du gabarit.** L'HTML, le CSS (`assets/main-*.css`) et le JavaScript
   (`assets/main-*.js`) proviennent encore du site copié. Les textes et les images ne
   sont plus les siens, mais publier ce code tel quel reste juridiquement discutable :
   avant publication, porter le design dans le projet Next.js de TekTab
   (réécriture des styles) ou faire relire le code par un juriste.
2. **Visuels.** Les 7 images de `img/tek/` sont des illustrations générées. Les
   remplacer par les photographies réelles de l'atelier et des fabrications.
3. **Contenus à valider.** Adresse, téléphone, raison sociale, numéro IDE, mentions
   légales et politique de données sont provisoires.
4. **Cartes.** `img/map-basel.svg` et `img/map-givisiez.svg` sont des fonds de carte
   encore issus du gabarit : à remplacer par la carte de l'atelier TekTab.
5. **Polices.** Cabinet Grotesk et Switzer sont distribuées sous licence Fontshare
   (usage commercial autorisé, à vérifier pour l'auto-hébergement).
6. **Formulaires.** Les envois pointent vers `/api/contact.php` et
   `/api/application.php` ; en local, un serveur de test renvoie une réponse factice.

## Palette

Anthracite `#151C26` (texte, sections sombres), bleu électrique `#1565C0` (accents,
liens, dégradés), gris acier `#B8C1CC` (filets, surfaces secondaires), blanc
`#FFFFFF` (fond). Les couleurs codées en dur du gabarit (verts, beiges, cuivres)
ont été remplacées dans le CSS, le HTML et les scripts ; le trait décoratif vert
du hero a été masqué.

## Vérifications effectuées

- 10 pages FR servies en HTTP 200, aucune image manquante.
- Comparaison automatique avec les fichiers d'origine : plus aucune phrase d'origine.
- Aucune occurrence de « Prophima », « Bâle », « Givisiez », ni de nom de personne
  dans les pages.
- Formulaire de contact testé de bout en bout (envoi, message de confirmation).
