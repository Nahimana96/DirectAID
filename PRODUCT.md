# Direct Aid Burundi

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- Les donateurs choisissent une action au Burundi, contribuent et consultent le suivi de leurs dons.
- L’équipe de l’association administre les contenus, les projets, les contributions et les communications avec les donateurs.
- Les enfants et les familles au Burundi sont les bénéficiaires des actions présentées. Ne pas les confondre avec les utilisateurs de l’administration.

Le public géographique prioritaire des donateurs reste à préciser ; ne pas supposer qu’il se limite à un pays ou à la diaspora.

## Product Purpose

Présenter les actions de Direct Aid Burundi, faciliter les dons et montrer les actions réalisées. Le parcours doit aider à comprendre ce qui est soutenu, choisir sa contribution et recevoir des nouvelles.

## Operating Context

- Site public multilingue : français, anglais et arabe, avec lecture de droite à gauche en arabe.
- Actions : soutien aux orphelins, projets de puits, aide alimentaire et matérielle, Qurban (sacrifice).
- L’aide alimentaire et matérielle comprend les distributions de nourriture, vêtements, chaussures et uniformes. Le colis alimentaire reste une offre tarifée spécifique dans cette catégorie.
- Les campagnes présentent une collecte ; les réalisations présentent une action terminée, datée et localisée, avec un bilan et des photos.
- Les projets de puits se créent dans leur onglet d’administration. Un puits peut aussi être mis en avant parmi les campagnes.
- Le site doit être utilisable sur téléphone, tablette et ordinateur, y compris pour l’administration.

## Capabilities and Constraints

- Dons ponctuels et soutien mensuel pour les actions compatibles ; paiement par carte via Stripe et promesses de virement.
- Une promesse ne constitue pas un paiement confirmé. Les collectes affichées reposent sur les paiements confirmés.
- Qurban : choix du sacrifice, quantité, noms des personnes concernées et date souhaitée. La date doit être confirmée par l’équipe. Sept parts de vache maximum par commande.
- Suivi privé des contributions et espace donateur accessible après vérification par e-mail.
- L’équipe peut envoyer des photos de suivi par e-mail via Resend. Ne pas promettre un délai universel de réalisation ou d’envoi.
- Avis des donateurs soumis au consentement et à la modération avant publication.
- Brouillons et photos privées de suivi ne doivent pas devenir publics implicitement.
- Les photos des réalisations sont ordonnables dans l’éditeur ; la première sert de couverture.
- Ne pas modifier les tarifs, les règles de paiement, les droits d’accès ou les données en production à l’occasion d’une simple modification visuelle.
- Application Next.js/React avec base libSQL et intégrations serveur. Le dépôt et README.md décrivent l’exploitation sur Vercel ; ne pas présumer qu’une migration vers Hostinger a été effectuée.
- Domaine public : https://www.directaidburundi.org. Le serveur local habituellement utilisé dans ce chat est http://127.0.0.1:5174 ; vérifier sa disponibilité avant de le présenter comme actif.

## Brand Commitments

- Conserver le nom Direct Aid Burundi et les logos fournis par l’association.
- Préserver l’identité visuelle établie, dont les couleurs du site et la typographie rétablie à la demande du responsable. Une refonte d’identité nécessite une demande explicite.
- Le responsable a demandé des champs, boutons et options de choix très arrondis, dans le public et l’administration.
- Employer une voix simple, chaleureuse et concrète. Expliquer les actions sans ajouter de garanties ou de résultats non confirmés.
- Employer « Qurban (sacrifice) » en français et en anglais, avec la terminologie arabe correspondante.

## Evidence on Hand

- Photographies fournies par le responsable : distributions de chaussures et uniformes en 2022, vêtements de l’Aïd al-Fitr en 2023 et 2024, Qurban et distributions alimentaires en 2026.
- Certaines copies ont été retouchées par IA et compressées dans ce chat. Ne pas les décrire comme des originaux non retouchés ni inférer des quantités de bénéficiaires à partir d’elles.
- Les fichiers `public/aid-*.webp` et `public/qurban-*.webp` alimentent les carrousels d’actions. Les illustrations `public/action-*.webp` ne constituent pas une preuve documentaire d’une réalisation.
- Les contenus de l’association, campagnes, réalisations et témoignages sont gérés dans l’administration. Ne pas inventer d’avis, de statistiques, d’agrément, de partenariat ou de promesse d’impact.
- Les coordonnées, tarifs et informations légales doivent provenir des réglages et des renseignements validés par l’association.

## Product Principles

1. Rendre le don et la gestion quotidienne simples et compréhensibles.
2. Distinguer clairement intention de don, paiement confirmé et action réalisée.
3. Étayer la confiance par des informations et des contenus réels, autorisés et datés.
4. Préserver la confidentialité des donateurs et des preuves privées.
5. Maintenir une expérience cohérente dans les trois langues et sur tous les formats d’écran.

## Open Decisions

- Public géographique prioritaire des donateurs.
- Pour les futures nouvelles pages de présentation : démarrer par une maquette en image ou construire directement. Aucun choix de méthode n’a encore été confirmé.

## Confirmation

Le responsable a confirmé le résumé du produit et ses priorités dans ce chat le 1er décembre 2026. Les contraintes fonctionnelles et les engagements ci-dessus reprennent les demandes explicites de la conversation et l’implémentation existante ; ils ne constituent pas une vérification de l’état actuel des services en production.
