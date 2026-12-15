# Portfolio : cadrage et direction artistique

Statut : **brouillon de cadrage, à valider**. Aucun code produit n'a été écrit. Prochaine étape : plan d'implémentation.
Date : 2026-12-15.

## Intention

Un portfolio professionnel, lu surtout par des **recruteurs et des entreprises**, qui met au premier plan les
**compétences et l'expérience**, et laisse transparaître les passions (espace, volleyball, jeux vidéo) **en fond**, sans
jamais gêner la lecture. Il montre aussi, preuves à l'appui, une maîtrise de l'orchestration de modèles d'IA avancés
(Claude) en plus d'une formation en master avec des bases en IA et deep learning.

Le dépôt a été remis à zéro (un seul commit, sans ancien historique). Aucun contenu de l'ancien site n'est conservé :
ni photo, ni CV. Le CV sera mis à jour par Hugo une fois le site terminé.

## Objectifs, non-objectifs, anti-objectifs

- Objectifs : lisible en quelques secondes, crédible, mémorable, accessible, rapide, bilingue.
- Non-objectifs : blog, back-office, comptes utilisateurs, langues autres que le français et l'anglais.
- Anti-objectifs : aspect « template » ou « généré par IA » (cartes identiques, dégradés violets, polices par défaut) ;
  fond sombre imposé ; décor qui gêne la lecture ; vantardise non prouvée.

## Décisions prises

**Langues** : français et anglais uniquement, français par défaut. Textes dans deux fichiers (`fr.json`, `en.json`).

**Thèmes** : un thème clair et un thème sombre. Le site suit le réglage de l'appareil, avec une bascule manuelle
mémorisée.

**Accessibilité** : contraste du texte courant ≥ 4,5:1 (mesuré : 7,7:1 en clair, 9,6:1 en sombre). Aucun rouge ni vert :
palette bleu et or, distinguée par la luminosité, donc lisible pour les daltoniens. L'information ne repose jamais sur la
couleur seule (ex. étiquette « Actuel » en plus de la pastille). Animations coupées si l'appareil demande moins de
mouvement. Le thème sombre est un bleu nuit profond (pas noir), avec des cartes plus claires que le fond.

**Direction artistique « G · Orbite »** :
- Fond clair papier (`#F6F4EE`) ou bleu nuit (`#0E1426`) ; texte `#131A2B` / `#EEF1F8` ; accents bleu (`#26346A` /
  `#9DBBFF`) et or (`#7C5A0E` pour le texte, `#C99A2E` / `#F2C14E` pour le décor).
- Polices : Instrument Serif (titres), Manrope (texte), DM Mono (étiquettes).
- Décor discret : orbites et constellations dans les marges (jamais sous le texte), trajectoire de volley en pointillés,
  anneau doré (clin d'œil à Elden Ring), chaîne de montagnes avec un petit drapeau (Celeste) en bas de page. Hollow
  Knight : motif abstrait à trouver.
- Les sections : Parcours (chronologie), Compétences, Projets, Hors du code (volley, espace, jeux vidéo), Contact.

**Projets : une scène par projet, pas de cartes génériques.** Chaque projet a une grande illustration dessinée pour lui
(vectorielle, aux couleurs du thème) qui dit visuellement son sujet, à côté d'un texte sobre (contexte, rôle, résultat,
technologies, liens). Les vraies captures s'ouvrent au survol ou au clic. Chaque nouveau projet demande donc une
illustration à créer.

**Pandora : idée « Trajectoire » retenue** (l'idée « Orbites » est gardée en réserve) :
- Un satellite traverse une série d'astres, un par étape de la feuille de route (E1.1 à E10), sur une trajectoire dont la
  partie parcourue est pleine et dorée, la suite en pointillé. Le satellite marque la position actuelle (E1.2).
- Chaque étape porte un ou deux mots : Système solaire, Lunes et éclipses, Planètes et étoiles, Galaxie, Surfaces,
  Habitabilité, Évolution, Civilisations, Géopolitique, Expansion, Spéculatif.
- Compteur « Mission démarrée il y a N jours » / « Mission started N days ago », calculé automatiquement à partir d'une
  date de début constante. Barre et règle de progression symboliques (« étape 1,2 sur 10 »).
- Bloc « Un développeur, une équipe d'agents Claude Code » : montre la chaîne d'orchestration (Hugo, orchestrateur,
  spécialistes, reviewer indépendant, batterie de tests). On prouve par les faits (décisions tracées, relecture
  indépendante, mesures) plutôt que d'affirmer « mieux que les autres ». Le rôle d'IA est présenté franchement, comme
  dans le README de Pandora.
- Les textes sous le schéma et dans les cadres (mesures, tests) sont **provisoires** et seront réécrits.

**Contact** : formulaire qui écrit à l'e-mail de Hugo, plus un lien vers GitHub (et LinkedIn).
GitHub Pages ne peut pas envoyer d'e-mail seul : il faut un service tiers gratuit (Formspree ou Web3Forms), à choisir.

**Technique** : Vite, React et TypeScript ; `react-i18next` ; Framer Motion pour les animations légères ; site statique
hébergé sur GitHub Pages à `hugo-bdnl.github.io`.

**Plus tard (optionnel, désactivé par défaut)** : un petit personnage inspiré de Celeste qui « dash » d'un endroit à
l'autre du site. Le personnage du jeu est protégé par un droit d'auteur : prévoir une silhouette inspirée plutôt qu'une
copie. À couper si l'appareil demande moins de mouvement.

## Approches envisagées (pour la présentation des projets)

1. **Scène dessinée par projet** (retenue) : unique et parlante ; coût : une illustration par projet.
2. Modèle unique avec une bibliothèque d'illustrations à choisir : plus rapide, moins unique.
3. Captures d'écran dans des cadres thématiques : prouve que le projet existe, mais dit moins le sujet.

## À décider ou à fournir

- Date de début réelle de Pandora (pour le compteur) et date cible d'arrivée.
- Autres projets à présenter. L'ancien CV cite : site vitrine EMCA, plateforme e-commerce, appli bancaire Java/SQL, appli du
  stage chez Sopra Steria. Un projet d'architecture a été évoqué comme exemple : existe-t-il ?
- Poste ou alternance recherché, pour la phrase d'accroche ; intitulé exact du master (mentionné « TRIED »).
- Motif discret pour Hollow Knight.
- Service du formulaire de contact ; nom de domaine éventuel.
- Textes du parcours, des compétences et de « Hors du code » (placeholders pour l'instant).

## Références

- Maquettes HTML : `docs/design/mockups/`.
- Maquette Figma retenue (Pandora, Trajectoire, clair et sombre) : https://www.figma.com/design/wNqmO5ql6vINmN755hjIzC
- Outils de design installés : `ui-ux-pro-max` (complet), `impeccable` (copie du skill sans les hooks de démarrage, car l'installeur
  officiel télécharge sur un hôte bloqué dans l'environnement cloud).
