---
name: Direct Aid Burundi
description: Identité existante, fondée sur le logo Direct Aid, à préserver.
colors:
  logo-green: "#104f38"
  logo-yellow: "#f5df69"
  text-green: "#193a2d"
  home-background: "#f7f3ea"
  page-background: "#f6f8f4"
  surface-white: "#ffffff"
  muted-text: "#59685e"
  border: "#dce3da"
  footer-green: "#103f31"
  destructive: "#ad3535"
typography:
  display:
    fontFamily: "Georgia, 'Times New Roman', serif"
    fontWeight: 400
    lineHeight: 1.05
  headline:
    fontFamily: "Georgia, 'Times New Roman', serif"
    fontSize: "clamp(2.3rem, 4vw, 3.6rem)"
    fontWeight: 400
    lineHeight: 1.12
    letterSpacing: "-0.035em"
  body:
    fontFamily: "'Segoe UI', Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "'Segoe UI', Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 700
    letterSpacing: "0.17em"
rounded:
  control: "999px"
  circle: "50%"
  editorial-card: "24px"
  action-panel: "28px"
  testimonial: "64px"
  testimonial-mobile: "40px"
spacing:
  small: "8px"
  control-gap: "12px"
  medium: "16px"
  large: "24px"
  section-desktop: "88px"
components:
  button-primary:
    backgroundColor: "{colors.logo-green}"
    textColor: "{colors.surface-white}"
    rounded: "{rounded.control}"
    padding: "10px 24px"
  button-donate:
    backgroundColor: "{colors.logo-yellow}"
    textColor: "{colors.text-green}"
    rounded: "{rounded.control}"
    padding: "12px 23px"
  input:
    backgroundColor: "{colors.surface-white}"
    textColor: "{colors.text-green}"
    rounded: "{rounded.control}"
  action-card:
    backgroundColor: "{colors.surface-white}"
    textColor: "{colors.text-green}"
    rounded: "{rounded.control}"
    padding: "18px"
  campaign-title:
    backgroundColor: "{colors.logo-green}"
    textColor: "{colors.surface-white}"
    rounded: "{rounded.control}"
    padding: "10px 28px 16px"
---

# Design System: Direct Aid Burundi

## Overview

**Creative North Star: "L’identité Direct Aid existante"**

Cette référence décrit le site actuel ; elle ne propose pas de nouvelle direction artistique. Le responsable a confirmé le 1er décembre 2026 de garder le style et de fonder la paire de couleurs sur le logo Direct Aid. Les noms « vert du logo » et « jaune du logo » désignent les valeurs d’interface existantes, sans prétendre constituer une mesure colorimétrique du fichier du logo.

Le public associe photographies, grands titres à empattements, fonds clairs et contrôles très arrondis. L’administration conserve les couleurs et les arrondis, avec une typographie sans empattements et une densité plus adaptée à la gestion. Les ombres existantes restent discrètes ; leur présence ne justifie pas d’en ajouter partout.

**Key Characteristics:**
- Couleurs rattachées au logo fourni par l’association.
- Formes en pilule pour les contrôles et les choix.
- Photographies au premier plan, contrastées par des voiles verts lorsqu’elles portent du texte.
- Hiérarchie éditoriale dans le public, lisibilité fonctionnelle dans l’administration.

Sources : état du code après le commit `67c22d9`, styles calculés et captures locales du 1er décembre 2026 à 1440 × 900 et 390 × 844. Connexion admin vérifiée dans le navigateur ; tableau de bord décrit depuis son code et les captures locales antérieures correspondant à cette implémentation. Ces observations ne certifient pas le fonctionnement de la production.

## Colors

La paire du logo porte l’identité ; les neutres servent la lecture et les surfaces.

### Primary
- **Vert du logo** — `logo-green` : en-tête, navigation admin, boutons principaux, titres et états sélectionnés.
- **Jaune du logo** — `logo-yellow` : appel au don, accent des images de couverture, indicateurs actifs et détails sur fond vert.

### Neutral
- **Vert de lecture** — `text-green` : texte principal sur fond clair.
- **Fond clair de l’accueil** — `home-background` : sections claires de l’accueil. La règle finale de `refresh.css` remplace les anciennes variations de fond de ces sections.
- **Fond des autres pages** — `page-background` : coque publique hors accueil ; ne pas le confondre avec le fond racine de secours `--background`.
- **Blanc des surfaces** — `surface-white` : cartes et formulaires.
- **Texte secondaire** — `muted-text` : explications et métadonnées.
- **Bordure claire** — `border` : séparation légère. Des variantes locales existent pour les champs et les cartes.
- **Vert du pied de page** — `footer-green` : variante sombre existante.

Le rouge `destructive` est réservé aux erreurs et aux actions de suppression. Les variations vert pâle des options sélectionnées et du tableau de bord sont des surfaces secondaires, pas de nouvelles couleurs de marque.

Les gammes tonales du fichier compagnon `.impeccable/design.json` sont dérivées pour sa prévisualisation ; elles ne constituent pas de nouvelles couleurs de marque ni des valeurs supplémentaires à appliquer au site.

## Typography

**Display Font:** Georgia, avec Times New Roman et serif en secours.
**Body Font:** Segoe UI, avec Arial et sans-serif en secours.

Les titres publics peuvent employer les empattements et l’italique ; les formulaires et l’administration emploient la pile sans empattements. Ne pas remplacer cette association : le responsable a explicitement demandé de revenir à la typographie antérieure.

- **Display** : grands titres de couverture, poids 400, ligne proche de 1.05 ; taille responsive propre au hero dans `globals.css`.
- **Headline** : titres publics courants avec la taille fluide du frontmatter. Les titres de cartes sont plus petits.
- **Title fonctionnel** : sans empattements, poids 600–750 selon le composant ; ne pas imposer le style du hero aux panneaux admin.
- **Body** : base de 16 px et interligne 1.65. Les interfaces compactes utilisent des tailles locales plus petites.
- **Label** : libellés de section courts, généralement en capitales espacées. Les vrais labels de champs gardent une casse et un espacement ordinaires.
- **Exception établie** : « Nos campagnes » est un titre sans empattements, blanc sur pilule verte, poids 750 et `clamp(2rem,4vw,3.2rem)`. Son padding inférieur plus grand compense visuellement les métriques du texte.

## Layout

- Conteneurs publics généralement limités à 1440 px, marges latérales de 5–6 %. La page d’action avec carrousel est limitée à 1500 px.
- Espacements locaux fréquents : 8, 12, 16, 20, 24 et 28 px. Les sections publiques utilisent une respiration plus large que les panneaux admin.
- Cartes d’actions : deux colonnes sur grand écran ; une colonne à 900 px et en dessous. À gauche, image ronde ; au centre, titre et résumé ; à droite, flèche circulaire.
- Carrousel et formulaire d’action : deux colonnes de hauteur commune sur grand écran ; empilement à 900 px. Sur téléphone, le formulaire suit le défilement de la page, sans masquer le champ de montant libre dans un défilement interne.
- Navigation publique : menu compact selon les seuils existants de 1100, 900, 760 et 700 px ; vérifier le composant concerné plutôt que déduire un seuil global.
- Administration : coque dans la hauteur du viewport, barre latérale sur grand écran, menu escamotable à 850 px. Seul l’onglet actif défile. Statistiques repliables sur téléphone à 600 px.
- Conserver les ajustements aux écrans de faible hauteur. Pour l’arabe, utiliser les espacements logiques et inverser les flèches directionnelles, sans inverser les photographies.

## Elevation & Depth

Le relief actuel repose surtout sur les fonds, les bordures et de faibles ombres teintées de vert. Le hero et les carrousels utilisent des dégradés sombres pour rendre le texte lisible sur une image. L’admin possède aussi son fond dégradé clair existant.

- **Carte d’action** : `0 5px 24px #104f3805` ; survol `0 12px 30px #104f3812`.
- **Carte de témoignage** : `0 16px 42px #123e2b0d`.
- **Formulaire de don courant** : bordure légère, sans ombre dans la règle finale de `donation-model.css`.
- Focus clavier : anneaux verts ou jaunes selon le contexte. Les états invalides doivent conserver leur traitement rouge.

## Shapes

`app/rounded-controls.css` est l’autorité finale pour les champs, sélecteurs, zones de texte, boutons, onglets et options `.choice` : rayon `--control-radius:999px`. Le fichier intervient après les styles des composants ; ne pas recopier comme règle actuelle leurs anciens rayons de 8–12 px.

Les cases à cocher, boutons radio natifs, sliders et champs couleur sont exclus de ce traitement général. Les boutons invisibles de prévisualisation de carte et les poignées photo conservent leur forme de support. Le texte des champs longs reçoit du padding pour rester dans la surface arrondie. Les options tarifées s’empilent sur téléphone ; les contrôles et étapes se réorganisent selon la place disponible lorsque le texte est agrandi.

Les cartes éditoriales et les panneaux image/formulaire gardent leurs rayons propres de 24–28 px. Les témoignages et leur viewport partagent un rayon de 64 px, réduit à 40 px sur téléphone : arrondir seulement la carte laisserait apparaître les angles du fond ou de l’ombre.

## Components

- **Bouton principal** : pilule verte, texte blanc, état désactivé identifiable. Les boutons de don de l’en-tête et du hero utilisent le jaune de marque.
- **Champ** : surface claire, bordure fine, label explicite et rayon en pilule. Préserver les places réservées aux icônes de mot de passe et aux contrôles de date.
- **Montants suggérés** : boutons ronds de 56 px, 50 px sur téléphone ; sélection verte avec texte jaune. Champ de montant libre arrondi et centré.
- **Choix de fréquence** : boutons à état ponctuel/mensuel dans un groupe nommé centré, bordure verte et segment actif vert. Les choix tarifés gardent le montant et la quantité correspondants.
- **Carte d’action de l’accueil** : capsule horizontale avec photo ronde et flèche verte/jaune. Toute la carte est un lien ; la flèche n’est pas un bouton imbriqué.
- **Titre de campagne** : pilule verte centrée, avec alignement optique vertical du texte.
- **Carrousel d’action** : photo en couverture du panneau, voile vert, titre et texte en bas, pagination et commandes. Sur l’accueil en dessous de 700 px, le hero est plus court : les grands titres et le bouton de l’action restent superposés à la photo centrée, sans paragraphe ni lien secondaire. Avance automatique toutes les 6,5 secondes, pause explicite ; tenir compte des préférences de réduction du mouvement.
- **Modale de réalisation** : dimensions stables, carrousel à hauteur fixe, seul le texte long défile. Ouverture animée d’environ 320 ms.
- **Cartes admin** : taille compacte, aperçu au clic ; les actions Modifier/Supprimer restent distinctes. Les miniatures d’édition peuvent être déplacées et disposent aussi de flèches d’ordonnancement.
- **Témoignages** : grandes cartes claires, titre ou citation lisible, pagination, pause persistante et flèches sous le carrousel ; déplacement adapté au sens arabe. Garder le rayon cohérent entre la carte et son viewport.

## Do's and Don'ts

### Do:
- **Do** conserver les couleurs de marque existantes rattachées au logo Direct Aid.
- **Do** respecter les demandes d’arrondis dans le public, l’admin et les fenêtres superposées.
- **Do** vérifier les styles calculés : les feuilles tardives remplacent plusieurs valeurs historiques.
- **Do** conserver les distinctions public/admin, les labels, le focus et les états d’erreur.
- **Do** vérifier téléphone, tablette, grand écran et arabe avant de valider une extension.

### Don't:
- **Don't** remplacer le style ou la typographie sans demande explicite du responsable.
- **Don't** transformer les ombres, tons dérivés ou dégradés existants en nouvelles couleurs de marque.
- **Don't** arrondir un fond sans ajuster son viewport lorsque cela révèle des angles derrière une carte.
- **Don't** modifier la logique de don pour faire correspondre un formulaire à une référence visuelle.
- **Don't** utiliser une photographie ou un témoignage comme preuve au-delà de ce qui est confirmé dans PRODUCT.md.

<!-- Audit corrigé le 1er décembre 2026 : contraste des textes secondaires, ARIA, RTL et agrandissement du texte. Palette du logo et typographie conservées. -->
