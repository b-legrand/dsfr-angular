---
lang: fr
---

# DsfrAngular

Ce projet a été généré avec [Angular CLI](https://github.com/angular/angular-cli) version 21.0.0.

## Pourquoi une énième implémentation du DSFR ?

Les alternatives ne nous convenaient pas sur un projet Angular existant.

- `vue-dsfr` obligeait à changer de framework, et donc tout réécrire.
- `@edugouv/ngx-dsfr` n'est pas modulaire, beaucoup d'apis dépréciées, et avec une approche "inputs de configuration" plutôt que par composition.
- `@gouvfr/dsfr` doit rester la source unique de vérité du html / CSS des composants de base.

L'objectif de cette implémentation est de :

- fournir des composants Angular modernes et modulaires.
- S'abstraire des composants du DSFR, tout en gardant un maximum de leur vocabulaire pour faciliter documentation et maintenance
- Être autonomes sur la maintenance de la librairie selon nos besoins applicatifs.

## Architecture

Le projet sera constitué des modules suivants :

| module                  | description                                                                                                                                                      |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| dsfr-angular-composants | implémentation fine en angular du DSFR, utilise directement les CSS du DSFR, encapsule le HTML dans des composants réutilisables                                 |
| dsfr-angular-organismes | composants plus riches, utilisant et agrégeant les composants de base, tout ce qui n'est pas fourni par le DSFR, inspiration des API : proche d'angular/material |
| dsfr-angular-templates  | pages complètes (erreur, 404, login, création de compte), composants "métier" (adresse, nom, etc...)                                                             |
| dsfr-angular-graphiques | librairie de tableaux/graphiques, encapsulation de [dsfr-chart](https://github.com/GouvernementFR/dsfr-chart).                                                   |

Cette approche permettra de livrer indépendamment chaque librairie, typiquement, dans une application micro-frontend, seul le shell aura besoin de `-templates`.
Et à optimiser les livraisons / build. (Une mise à jour mineure du DSFR n'impacte que `dsfr-angular-components`, pas besoin de relivrer les autres librairies)
La librairie `@gouvfr/dsfr` sera en peerDependencies, les utilisateurs devront accepter la license.

## Règles de développement

- Angular moderne (21+), [signals](https://angular.dev/essentials/signals), `ChangeDetectionStrategy.OnPush` partout, pas de `NgModules`, pas de vieux `@Input()`/`@Output()`, compatibilité [Signal Forms](https://angular.dev/essentials/signal-forms) dès la 22.
- Utilise les points d'entrée secondaires d'[`ng-packagr`](https://github.com/ng-packagr/ng-packagr/blob/main/docs/secondary-entrypoints.md) pour une approche performante et modulaire (si un composant n'est pas utilisé, son code JS et CSS ne doit pas être chargé)
- Schematics de migration à mettre en place au maximum pour les changement cassant, schematics d'ajout pour initier un nouveau projet utilisant Angular et le DSFR en une commande.
- Utiliser au maximum la transclusion pour permettre aux utilisateurs de fournir des éléments riches par composition par exemple, composants `<dsfr-card>`, `<dsfr-card-header>`, `<dsfr-card-body>`, `<dsfr-card-footer>` plutôt qu'une accumulation d'input / outputs.
- Pour les organismes / composant riches, se baser en priorités sur les API's d'`@angular/material`, c'est la librairie utilisée actuellement sur les projets, cela facilitera les migrations.
- Autant que possible, déléguer aux utilisateurs la sémantique HTML, soit à l'aide de sélecteur de composant par attribut, soit par des directives dans les cas d'éléments simples.
- Encapsuler un maximum le CSS, les utilisateurs devraient uniquement utiliser les composants Angular, sans être obligé de rajouter des classes `.fr-*` partout. (Exception faite des classes d'[espacement](https://www.systeme-de-design.gouv.fr/version-courante/fr/fondamentaux/grille-et-points-de-rupture) pour les [dispositions en grille](https://www.systeme-de-design.gouv.fr/version-courante/fr/fondamentaux/grille-et-points-de-rupture)).
- Application de démo permettant de tester les composants et les migrations.
- [StoryBook](https://storybook.js.org/) pour le site de documentation, et les tests.
- Ne documenter que l'API Angular des composants, chaque doc de composant doit avoir un lien officiel vers le [site officiel](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants)
- Rester accessible (RGAA 4.1), léger et moderne, tout ce qui peut être délégué à [`@angular/cdk`](https://material.angular.dev/cdk/categories) et [`@angular/aria`](https://angular.dev/guide/aria/overview) doit l'être. Ne réinventons pas la roue.

## Inventaire

### Composants (Atoms/Molecule)

Source : [composants du DSFR](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants).

| Nom (FR / EN)                                    | Description / commentaire                                                                                | Lien                                                                                                                                                    |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Accordéon (Accordion)                            | Masquer ou révéler du contenu textuel                                                                    | [accordeon](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/accordeon)                                                             |
| Ajout de fichier (Upload)                        | Sélection et envoi de fichiers                                                                           | [ajout-de-fichier](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/ajout-de-fichier)                                               |
| Alerte (Alert)                                   | Relayer une information importante                                                                       | [alerte](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/alerte)                                                                   |
| Badge (Badge)                                    | Affichage d’un statut informatif                                                                         | [badge](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/badge)                                                                     |
| Bandeau d'information importante (Notice)        | Afficher une alerte temporaire prioritaire                                                               | [bandeau-d-information-importante](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/bandeau-d-information-importante)               |
| Barre de recherche (Search)                      | Accès rapide à un contenu par mot clé                                                                    | [barre-de-recherche](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/barre-de-recherche)                                           |
| Bloc marque (Logo)                               | Élément de la charte graphique de l'État français utilisé pour représenter l'identité visuelle de l'État | [bloc-marque](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/bloc-marque)                                                         |
| Bouton (Button)                                  | Déclenchement d’une action dans l’interface                                                              | [bouton](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/bouton)                                                                   |
| Bouton radio (Radio)                             | Sélection d’une option unique                                                                            | [bouton-radio](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/bouton-radio)                                                       |
| Boutons FranceConnect et ProConnect (Connect)    | Authentification avec FranceConnect et/ou ProConnect                                                     | [boutons-franceconnect-et-proconnect](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/boutons-franceconnect-et-proconnect)         |
| Carte (Card)                                     | Carte cliquable redirigeant vers une page éditoriale avec aperçu                                         | [carte](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/carte)                                                                     |
| Case à cocher (Checkbox)                         | Sélection multiple dans une liste                                                                        | [case-a-cocher](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/case-a-cocher)                                                     |
| Champ de saisie (Input)                          | Saisie de données dans une interface                                                                     | [champ-de-saisie](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/champ-de-saisie)                                                 |
| Citation (Quote)                                 | Citer un texte dans un contenu éditorial                                                                 | [citation](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/citation)                                                               |
| Contenu médias (Content)                         | Structurer visuellement une page avec des contenus média                                                 | [contenu-medias](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/contenu-medias)                                                   |
| Contrôle segmenté (Segmented)                    | Sélection de vues avec un contrôle segmenté                                                              | [controle-segmente](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/controle-segmente)                                             |
| Curseur (Range)                                  | Sélection d’une valeur sur une échelle                                                                   | [curseur](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/curseur)                                                                 |
| En-tête (Header)                                 | Identification du site et accès rapides                                                                  | [en-tete](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/en-tete)                                                                 |
| Fil d'Ariane (Breadcrumb)                        | Se repérer dans l’arborescence avec le fil d’Ariane                                                      | [fil-d-ariane](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/fil-d-ariane)                                                       |
| Formulaire (Form)                                | Gestion de l'agencement des éléments de formulaire                                                       | [formulaire](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/formulaire)                                                           |
| Gestionnaire de consentement (Consent)           | Gérer le consentement des usagers sur les cookies et données personnelles                                | [gestionnaire-de-consentement](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/gestionnaire-de-consentement)                       |
| Indicateur d’étapes (Stepper)                    | Suivi d’un parcours en plusieurs étapes                                                                  | [indicateur-d-etapes](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/indicateur-d-etapes)                                         |
| Infobulle (Tooltip)                              | Afficher une aide contextuelle discrète                                                                  | [infobulle](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/infobulle)                                                             |
| Interrupteur (Toggle)                            | Basculer entre deux états opposés                                                                        | [interrupteur](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/interrupteur)                                                       |
| Lettre d'information et réseaux sociaux (Follow) | Inscription à une lettre d’info et accès aux réseaux sociaux                                             | [lettre-d-information-et-reseaux-sociaux](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/lettre-d-information-et-reseaux-sociaux) |
| Lien (Link)                                      | Navigation secondaire vers d’autres contenus                                                             | [lien](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/lien)                                                                       |
| Liens d'évitement (Skiplink)                     | Accéder rapidement au contenu avec le clavier                                                            | [liens-d-evitement](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/liens-d-evitement)                                             |
| Liste déroulante (Select)                        | Sélectionner une option dans une liste                                                                   | [liste-deroulante](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/liste-deroulante)                                               |
| Menu latéral (Sidemenu)                          | Naviguer entre pages liées avec un menu latéral                                                          | [menu-lateral](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/menu-lateral)                                                       |
| Mise en avant (Callout)                          | Mettre en valeur une information secondaire                                                              | [mise-en-avant](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/mise-en-avant)                                                     |
| Mise en exergue (Highlight)                      | Mettre en évidence une information essentielle                                                           | [mise-en-exergue](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/mise-en-exergue)                                                 |
| Modale (Modal)                                   | Affichage focalisé d’un contenu secondaire                                                               | [modale](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/modale)                                                                   |
| Mot de passe (Password)                          | Saisie ou création de mot de passe, avec affichage masqué et recommandations de sécurité                 | [mot-de-passe](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/mot-de-passe)                                                       |
| Navigation principale (Navigation)               | Orienter l’usager dans les sections du site                                                              | [navigation-principale](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/navigation-principale)                                     |
| Onglet (Tab)                                     | Structuration de contenu avec des onglets                                                                | [onglet](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/onglet)                                                                   |
| Pagination (Pagination)                          | Navigation entre plusieurs pages d’une liste                                                             | [pagination](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/pagination)                                                           |
| Paramètres d'affichage (Display)                 | Choisir le thème clair ou sombre d’un site                                                               | [parametres-d-affichage](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/parametres-d-affichage)                                   |
| Partage (Share)                                  | Partager un contenu via différents canaux                                                                | [partage](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/partage)                                                                 |
| Pied de page (Footer)                            | Informations complémentaires en bas de page                                                              | [pied-de-page](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/pied-de-page)                                                       |
| Sélecteur de langues (Translate)                 | Choisir la langue d’affichage du site                                                                    | [selecteur-de-langues](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/selecteur-de-langues)                                       |
| Sommaire (Summary)                               | Navigation entre les sections d’une page                                                                 | [sommaire](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/sommaire)                                                               |
| Tableau (Table)                                  | Organiser et comparer des données                                                                        | [tableau](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/tableau)                                                                 |
| Tag (Tag)                                        | Classer ou filtrer les contenus                                                                          | [tag](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/tag)                                                                         |
| Téléchargement de fichier (Download)             | **Obsolète** : remplacé par les variations des composants carte, lien et tuile, ne pas implémenter       | [telechargement-de-fichier](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/telechargement-de-fichier)                             |
| Transcription (Transcription)                    | Affichage de texte lié à un contenu média                                                                | [transcription](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/transcription)                                                     |
| Tuile (Tile)                                     | Rediriger l’usager vers du contenu via des tuiles                                                        | [tuile](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/tuile)                                                                     |

### Organismes

Composants en version bêta dans le DSFR (API et rendu susceptibles de changer).

| Nom (FR / EN)                            | Description / commentaire                                                     | Lien                                                                                                                          |
| ---------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| En-tête connectée (User)                 | Variante de l’En-tête dédiée aux usagers connectés                            | [en-tete-connectee](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/en-tete-connectee)                   |
| Liste déroulante riche (Combobox)        | Composant de sélection multiple enrichi avec fonctions de recherche           | [liste-deroulante-riche](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/liste-deroulante-riche)         |
| Menu déroulant (Dropdown)                | Afficher des actions contextuelles sans encombrer l’interface                 | [menu-deroulant](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/menu-deroulant)                         |
| Navigation tertiaire (Tabnav)            | Composant de navigation de 3e niveau en complément du menu latéral            | [navigation-tertiaire](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/navigation-tertiaire)             |
| Zone d’expression visuelle (Composition) | Une section riche et impactante pour mettre en avant un message ou une action | [zone-d-expression-visuelle](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/zone-d-expression-visuelle) |

#### Besoins spécifiques (applications de gestion / formulaires)

Composants et services d'[Angular Material](https://material.angular.dev/components/categories) sans équivalent (ou avec un équivalent partiel) dans le DSFR. Objectif : une API proche d'Angular Material, un rendu DSFR, et un comportement délégué à `@angular/cdk` / `@angular/aria`.

| Nom (FR / EN)                                              | Description / commentaire                                                                                                                                                                                                                                                                                                   | Lien                                                                                                                                               |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Boîte de dialogue (Dialog)                                 | Service `open()`, `DialogRef`, injection de données, résultat à la fermeture. Rendu avec la [modale](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/modale) DSFR, qui n'existe qu'en déclaratif. Sur `@angular/cdk/dialog` (piège du focus, retour du focus, touche Échap)                            | [dialog](https://material.angular.dev/components/dialog)                                                                                           |
| Notification éphémère (Snackbar)                           | Service, pas d'équivalent DSFR. Rendu avec les styles de l'[alerte](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/alerte) DSFR, annonce via `LiveAnnouncer`. RGAA : attention à la disparition automatique (limites de temps)                                                                        | [snack-bar](https://material.angular.dev/components/snack-bar)                                                                                     |
| Puces (Chips)                                              | Rendu avec les [tags](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/tag) DSFR (sélectionnables, supprimables). À ajouter : saisie libre de valeurs (`matChipInput`), navigation clavier, intégration aux formulaires                                                                                 | [chips](https://material.angular.dev/components/chips)                                                                                             |
| Sélecteur de date (Datepicker)                             | Le DSFR ne fournit pas de calendrier (champ natif et bloc [Date unique](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/blocs-fonctionnels/date-unique)). À construire : calendrier en overlay CDK, plages de dates, `DateAdapter`. Garder le bloc Date unique pour les dates connues (date de naissance) | [datepicker](https://material.angular.dev/components/datepicker)                                                                                   |
| Sélecteur d'heure (Timepicker)                             | Pas d'équivalent DSFR. Liste d'horaires en overlay sur un champ de saisie, même `DateAdapter` que le datepicker                                                                                                                                                                                                             | [timepicker](https://material.angular.dev/components/timepicker)                                                                                   |
| Tableau de données (DataTable)                             | Le [tableau](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/tableau) DSFR ne fournit que le rendu. À construire sur `@angular/cdk/table` : `DataSource`, colonnes déclaratives, sélection de lignes                                                                                                   | [table](https://material.angular.dev/components/table)                                                                                             |
| Tri de colonnes (Sort Header)                              | Tri des colonnes du tableau, avec `aria-sort`. Vérifier les options de tri du tableau selon la version du DSFR                                                                                                                                                                                                              | [sort](https://material.angular.dev/components/sort)                                                                                               |
| Pagination de données (Paginator)                          | Rendu avec la [pagination](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/pagination) DSFR. À ajouter : `PageEvent`, choix de la taille de page, lien avec le `DataSource` du tableau                                                                                                                 | [paginator](https://material.angular.dev/components/paginator)                                                                                     |
| Champ de formulaire (Form Field)                           | Le DSFR fournit la structure (label, aide, message d'erreur). À ajouter : affichage automatique des erreurs de validation (Reactive Forms / Signal Forms) et `aria-describedby`. Peut aller dans `dsfr-angular-components`                                                                                                  | [form-field](https://material.angular.dev/components/form-field)                                                                                   |
| Saisie avec suggestions (Autocomplete)                     | Le DSFR propose la [liste déroulante riche](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/liste-deroulante-riche) (bêta), orientée sélection. Autocomplete : texte libre avec suggestions. Sur le combobox de `@angular/aria`                                                                        | [autocomplete](https://material.angular.dev/components/autocomplete)                                                                               |
| Menu (Menu)                                                | Le DSFR propose le [menu déroulant](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/menu-deroulant) (bêta). À ajouter : sous-menus, déclencheur `matMenuTriggerFor`. Sur `@angular/aria` ou `@angular/cdk/menu`                                                                                        | [menu](https://material.angular.dev/components/menu)                                                                                               |
| Assistant par étapes (Stepper)                             | L'[indicateur d'étapes](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/indicateur-d-etapes) DSFR n'est qu'un affichage. À ajouter : contenu des étapes, navigation, validation linéaire. Sur `@angular/cdk/stepper`                                                                                   | [stepper](https://material.angular.dev/components/stepper)                                                                                         |
| Indicateur de chargement (Progress Bar / Progress Spinner) | Pas de composant de chargement dans le DSFR. `role="progressbar"`, annonce aux lecteurs d'écran                                                                                                                                                                                                                             | [progress-bar](https://material.angular.dev/components/progress-bar), [progress-spinner](https://material.angular.dev/components/progress-spinner) |
| Arborescence (Tree)                                        | Pas d'équivalent DSFR. Données hiérarchiques, sur `@angular/cdk/tree` ou le tree de `@angular/aria`                                                                                                                                                                                                                         | [tree](https://material.angular.dev/components/tree)                                                                                               |
| Adaptateur de dates (Core / DateAdapter)                   | Service : abstraction du type de date (natif, date-fns, Luxon), locale `fr-FR`. Nécessaire pour le datepicker et le timepicker                                                                                                                                                                                              | [datepicker](https://material.angular.dev/components/datepicker)                                                                                   |
| Liste de sélection (List / Selection List)                 | Pas d'équivalent DSFR (cases à cocher seulement). Priorité basse                                                                                                                                                                                                                                                            | [list](https://material.angular.dev/components/list)                                                                                               |
| Panneau latéral (Sidenav)                                  | Le [menu latéral](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/menu-lateral) DSFR est une navigation, pas un panneau de mise en page. Priorité basse                                                                                                                                                | [sidenav](https://material.angular.dev/components/sidenav)                                                                                         |
| Compteur superposé (Badge)                                 | Le [badge](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/badge) DSFR est un libellé de statut, pas un compteur sur une icône. Priorité basse                                                                                                                                                         | [badge](https://material.angular.dev/components/badge)                                                                                             |
| Panneau inférieur (Bottom Sheet)                           | Pas d'équivalent DSFR, usage mobile. Priorité basse, la boîte de dialogue peut suffire                                                                                                                                                                                                                                      | [bottom-sheet](https://material.angular.dev/components/bottom-sheet)                                                                               |

Composants Material déjà couverts par le DSFR (pas de besoin spécifique) : Button, Button Toggle (contrôle segmenté), Card (carte), Checkbox, Radio Button, Input, Select (liste déroulante), Slide Toggle (interrupteur), Slider (curseur), Tabs (onglet), Tooltip (infobulle), Expansion Panel (accordéon), Icon (icônes DSFR), Divider, Grid List (grille DSFR), Toolbar (en-tête). Ripples : non pertinent.

#### Composants spécifiques des DSM existants (dsm-tosca, dsm-ensap)

Composants maison sans équivalent dans le DSFR ni dans Angular Material, relevés dans l'[étude comparative](../ds-comparative-study.fr.md) (section 2.2) et dans les sources des DSM.

| Nom (FR / EN)                                          | Description / commentaire                                                                                                                                                                                                                                                                                                                                                                                                           | Lien                                                                                                                                                             |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Curseur rotatif (Rotary slider)                        | ENSAP, story « Simulator » (`ensap-simulator`) : curseur circulaire en SVG au-dessus d'un `input[type=range]` natif masqué, valeur affichée dans un `<output>`, valeurs par pas. Le DSFR ne propose qu'un [curseur](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/curseur) linéaire. À construire en composant avec `ControlValueAccessor`, en gardant l'input natif pour le clavier et les lecteurs d'écran | [simulator](../dsm-ensap/stories/simulator/simulator.stories.js)                                                                                                 |
| Frise de suivi (Timeline)                              | ENSAP, CSS `ensap-suivi` / `ensap-jalon` : liste ordonnée de jalons (jalon actuel, annulation) pour suivre une demande. Pas d'équivalent DSFR                                                                                                                                                                                                                                                                                       | [timeline](../dsm-ensap/stories/timeline/timeline.stories.js)                                                                                                    |
| Liste à statuts (Status list)                          | TOSCA `sre-liste`, ENSAP « Lists » : suite d'éléments catégorisés, avec un statut par élément. Pas d'équivalent DSFR                                                                                                                                                                                                                                                                                                                | [liste](../dsm-tosca/projects/design-system-lib/src/stories/liste), [lists](../dsm-ensap/stories/lists/lists.stories.js)                                         |
| Titre de page (Page title)                             | TOSCA `titre-de-page`, ENSAP « Title » : `h1` unique avec sous-titre et date de mise à jour. Simple composant de structure                                                                                                                                                                                                                                                                                                          | [titre-de-page](../dsm-tosca/projects/design-system-lib/src/stories/titre-de-page), [title](../dsm-ensap/stories/title/title.stories.js)                         |
| Multi-champs (Field group)                             | TOSCA : plusieurs champs qui forment un objet métier. Proche du groupe de champs (fieldset) DSFR, à couvrir avec le champ de formulaire (Form Field)                                                                                                                                                                                                                                                                                | [multi-champs](../dsm-tosca/projects/design-system-lib/src/stories/multi-champs)                                                                                 |
| Filtre de tableau (Table filter)                       | TOSCA `tableau-filtre` : champs de filtre au-dessus du tableau. Complète le tableau de données (Table) : lien avec le `DataSource`                                                                                                                                                                                                                                                                                                  | [tableau-filtre](../dsm-tosca/projects/design-system-lib/src/stories/tableau-filtre)                                                                             |
| Filtres (Filters)                                      | ENSAP « Filters » : liste de filtres avec un élément actif. Probablement couvert par les tags sélectionnables ou le contrôle segmenté du DSFR, à vérifier                                                                                                                                                                                                                                                                           | [filters](../dsm-ensap/stories/filters/filters.stories.js)                                                                                                       |
| Pipes fichiers (`formaterPoids`, `extension`)          | TOSCA : poids et extension d'un fichier, utilisés avec l'ajout et le téléchargement de fichiers. À reprendre tels quels                                                                                                                                                                                                                                                                                                             | [formater-poids](../dsm-tosca/projects/design-system-lib/src/stories/formater-poids), [extension](../dsm-tosca/projects/design-system-lib/src/stories/extension) |
| Directives d'accessibilité (`sreInvalide`, `sreInert`) | TOSCA : `aria-invalid` déduit d'une classe CSS, et désactivation d'un bouton pendant un chargement (via `MutationObserver`). Ne pas reprendre : `aria-invalid` doit venir de l'état réel du contrôle (Form Field), et l'état de chargement doit être porté par le bouton                                                                                                                                                            | [invalid](../dsm-tosca/projects/design-system-lib/src/stories/invalid), [inert](../dsm-tosca/projects/design-system-lib/src/stories/inert)                       |

Ces composants pourront être mis dans les organismes, mais devraient plutôt soit être dans une librairie partagée spécifique à TOSCA, soit directement dans le monolithe ENSAP

### Templates

Source : [modèles du DSFR](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles). Deux familles : les [blocs fonctionnels](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/blocs-fonctionnels) (blocs réutilisables pour structurer les données des usagers) et les [pages types](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/pages-types) (gabarits de pages standards pour les sites de l’État).
Les noms anglais et les descriptions ne viennent pas du DSFR (la page ne les fournit pas).

| Nom (FR / EN)                                      | Description / commentaire                                 | Lien                                                                                                                                   |
| -------------------------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Adresse électronique (Email address)               | Bloc fonctionnel : saisie d'une adresse électronique      | [adresse-electronique](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/blocs-fonctionnels/adresse-electronique)      |
| Civilité (Title / Civility)                        | Bloc fonctionnel : saisie de la civilité                  | [civilite](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/blocs-fonctionnels/civilite)                              |
| Date unique (Single date)                          | Bloc fonctionnel : saisie d'une date                      | [date-unique](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/blocs-fonctionnels/date-unique)                        |
| Formulaires (Forms)                                | Bloc fonctionnel : règles de construction des formulaires | [formulaires](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/blocs-fonctionnels/formulaires)                        |
| Nom et prénom (First and last name)                | Bloc fonctionnel : saisie du nom et du prénom             | [nom-et-prenom](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/blocs-fonctionnels/nom-et-prenom)                    |
| Numéro de téléphone (Phone number)                 | Bloc fonctionnel : saisie d'un numéro de téléphone        | [numero-de-telephone](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/blocs-fonctionnels/numero-de-telephone)        |
| Société (Company)                                  | Bloc fonctionnel : saisie des informations d'une société  | [societe](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/blocs-fonctionnels/societe)                                |
| Page d’erreurs (Error pages)                       | Page type : pages d'erreur (404, 500, etc.)               | [page-d-erreurs](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/pages-types/page-d-erreurs)                         |
| Page de connexion (Login page)                     | Page type : connexion d'un usager                         | [page-de-connexion](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/pages-types/page-de-connexion)                   |
| Page de création de compte (Account creation page) | Page type : création de compte d'un usager                | [page-de-creation-de-compte](https://www.systeme-de-design.gouv.fr/version-courante/fr/modeles/pages-types/page-de-creation-de-compte) |

### Graphiques (optionnel)

Source : [DSFR Chart](https://gouvernementfr.github.io/dsfr-chart/). Les graphiques sont des web components, disponibles en thème clair et sombre.
La librairie documente des [non-conformités d'accessibilité](https://gouvernementfr.github.io/dsfr-chart/#Accessibilité) et propose des alternatives (tableau, liste, texte structuré).

| Nom (FR / EN)                                                                | Description / commentaire                                                                                                                                     | Lien                                                                                                      |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Graphique en ligne (Line chart) `<line-chart>`                               | Valeurs affichées sous forme de points sur une ligne, une ou plusieurs lignes pour comparer                                                                   | [line-chart](https://gouvernementfr.github.io/dsfr-chart/#Graphique-en-ligne)                             |
| Diagramme en barres (Bar chart) `<bar-chart>`                                | Dénombrements de valeurs d'une variable catégorielle, séquentielle ou neutre. Barres verticales, horizontales ou empilées                                     | [bar-chart](https://gouvernementfr.github.io/dsfr-chart/#Diagramme-en-barres)                             |
| Graphique en ligne / Diagramme en barres (Bar line chart) `<bar-line-chart>` | Combinaison d'un graphique en ligne et d'un diagramme en barres, pour comparer des données présentées différemment                                            | [bar-line-chart](https://gouvernementfr.github.io/dsfr-chart/#Graphique-en-ligne-%2F-Diagramme-en-barres) |
| Diagramme circulaire (Pie chart) `<pie-chart>`                               | Petit nombre de valeurs représentées par des parts proportionnelles. Plein ou creux (donut)                                                                   | [pie-chart](https://gouvernementfr.github.io/dsfr-chart/#Diagramme-circulaire)                            |
| Cartes (Map chart) `<map-chart>`, `<map-chart-reg>`                          | Données réparties géographiquement : niveaux départemental, régional, académique et mondial. `<map-chart-reg>` isole les départements d'une région            | [map-chart](https://gouvernementfr.github.io/dsfr-chart/#Cartes)                                          |
| Nuage de points (Scatter chart) `<scatter-chart>`                            | Plusieurs séries de données où Y dépend de X. Points simples ou reliés                                                                                        | [scatter-chart](https://gouvernementfr.github.io/dsfr-chart/#Nuage-de-points)                             |
| Diagramme en étoile (Radar chart) `<radar-chart>`                            | Une ou plusieurs séries de valeurs sur plusieurs variables quantitatives                                                                                      | [radar-chart](https://gouvernementfr.github.io/dsfr-chart/#Diagramme-en-%C3%A9toile)                      |
| Jauge (Gauge chart) `<gauge-chart>`                                          | Valeur numérique dans une plage, par exemple l'avancement vers un objectif                                                                                    | [gauge-chart](https://gouvernementfr.github.io/dsfr-chart/#Jauge)                                         |
| Drilldown (Drilldown)                                                        | Option, pas un composant : exploration des données au clic, disponible sur le diagramme en barres et le diagramme circulaire                                  | [drilldown](https://gouvernementfr.github.io/dsfr-chart/#Drilldown)                                       |
| Databox (Data box) `<data-box>`                                              | Cadre normé pour afficher des données (graphique, chiffre clé, tableau) dans un tableau de bord. Sélecteur de source, vue graphique / tableau, menu d'actions | [data-box](https://gouvernementfr.github.io/dsfr-chart/#Databox)                                          |
| Tableau (Table chart) `<table-chart>`                                        | Affichage des données en tableau, utilisé dans la databox (vue tableau)                                                                                       | [table-chart](https://gouvernementfr.github.io/dsfr-chart/#Databox)                                       |

## Décisions d'Architecture

voir dans [./docs/adr](docs/adr)

## Outils

### Créer une nouvelle librairie

Le workspace ne contient pas d'application, seulement des librairies dans `projects/`. Pour créer une librairie :

```bash
ng generate library dsfr-angular-composants --prefix=dsfr
```

Cette commande :

- crée le projet dans `projects/dsfr-angular-composants/` (`ng-package.json`, `package.json`, `src/public-api.ts`, `tsconfig.lib.json`, etc.) ;
- ajoute le projet dans `angular.json`, avec le builder `@angular/build:ng-packagr` ;
- ajoute `ng-packagr` dans les `devDependencies` s'il n'est pas déjà présent ;
- ajoute un alias dans `tsconfig.json` (`paths`) vers `dist/dsfr-angular-composants`, pour utiliser la librairie dans le workspace après un build.

Le `--prefix` définit le préfixe des sélecteurs des composants générés (`dsfr-bouton`, etc.).

### Ajouter un point d'entrée secondaire

Chaque composant est publié dans son propre [point d'entrée secondaire](https://github.com/ng-packagr/ng-packagr/blob/main/docs/secondary-entrypoints.md), par exemple `dsfr-angular-composants/bouton`. ng-packagr détecte automatiquement tous les dossiers qui contiennent un fichier `ng-package.json`.

1. Créer le dossier du point d'entrée à la racine de la librairie (à côté de `src/`) :

   ```text
   projects/dsfr-angular-composants/
   ├── ng-package.json          # point d'entrée principal
   ├── package.json
   ├── src/
   │   └── public-api.ts
   └── bouton/                  # point d'entrée secondaire
       ├── ng-package.json
       └── src/
           ├── public-api.ts
           └── bouton.ts
   ```

2. Créer `bouton/ng-package.json` (la configuration minimale suffit) :

   ```json
   {
     "lib": {
       "entryFile": "src/public-api.ts"
     }
   }
   ```

3. Générer le composant dans le point d'entrée :

   ```bash
   ng generate component bouton --project=dsfr-angular-composants --path=projects/dsfr-angular-composants/bouton/src --flat
   ```

4. Exporter l'API publique dans `bouton/src/public-api.ts` :

   ```ts
   export * from './bouton';
   ```

5. Construire la librairie :

   ```bash
   ng build dsfr-angular-composants
   ```

   Le point d'entrée est ajouté au champ `exports` du `package.json` généré dans `dist/`. Les utilisateurs l'importent avec :

   ```ts
   import { Bouton } from 'dsfr-angular-composants/bouton';
   ```

Règles :

- Ne pas ajouter de `package.json` dans le dossier du point d'entrée secondaire, `ng-package.json` suffit.
- Entre deux points d'entrée, importer avec le nom du package (`import { ... } from 'dsfr-angular-composants/icone'`), jamais avec un chemin relatif (`../icone`). ng-packagr calcule l'ordre de build à partir de ces imports.
- Le point d'entrée principal ne doit pas ré-exporter les points d'entrée secondaires, sinon tout le code est chargé et l'intérêt est perdu.

### Serveur de développement

Pour lancer un serveur de développement local :

```bash
ng serve
```

Une fois le serveur lancé, ouvrir le navigateur sur `http://localhost:4200/`. L'application se recharge automatiquement à chaque modification des fichiers sources.

### Génération de code

Angular CLI fournit des outils de génération de code. Pour générer un nouveau composant :

```bash
ng generate component component-name
```

Pour la liste complète des schematics disponibles (`components`, `directives`, `pipes`, etc.) :

```bash
ng generate --help
```

### Build

Pour construire le projet :

```bash
ng build
```

Les fichiers compilés sont placés dans le dossier `dist/`. Par défaut, le build de production optimise le projet pour la performance et la rapidité.

### Tests unitaires

Pour lancer les tests unitaires avec [Vitest](https://vitest.dev/) :

```bash
ng test
```

### Tests de bout en bout

Pour les tests de bout en bout (e2e) :

```bash
ng e2e
```

Angular CLI ne fournit pas de framework de tests e2e par défaut. À choisir selon les besoins.

## Ressources

Pour plus d'informations sur Angular CLI, et la référence complète des commandes, voir la page [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli).
