# TekTab SA — site vitrine

Site statique (HTML/CSS/JS, 10 pages en français) pour TekTab SA, fabricant de
tableaux électriques basse tension en Suisse romande.

## Structure

- `fr/` — pages du site : accueil, entreprise, prestations, réalisations,
  recrutement (+ fiche de poste), partenaires, contact, mentions légales,
  protection des données.
- `assets/` — styles et scripts du gabarit, plus `tek.css` (identité, palette,
  corrections de mise en page).
- `img/tek/` — visuels d'illustration ; `img/logo/` — logo et favicon vectoriels.
- `fonts/` — Cabinet Grotesk et Switzer (licence Fontshare, auto-hébergées).

## Lancer en local

```bash
bun run serve.mjs . 4173    # ou: python -m http.server 4173
```

Puis ouvrir http://127.0.0.1:4173/fr/.

## Palette

| Rôle | Couleur |
| --- | --- |
| Anthracite (texte, fonds sombres) | `#151C26` |
| Bleu électrique (accent) | `#1565C0` |
| Gris acier (filets, surfaces) | `#B8C1CC` |
| Blanc (fond) | `#FFFFFF` |

## À compléter avant publication

Adresse, téléphone, numéro IDE, mentions légales définitives, photographies
réelles de l'atelier (les visuels actuels sont des illustrations générées) et
branchement des formulaires sur un backend (les endpoints `/api/contact.php` et
`/api/application.php` ne sont pas fournis).

Voir `NOTICE.md` pour la provenance du gabarit et les points à traiter avant
une mise en ligne publique.
