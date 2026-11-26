---
lang: fr
---

# DsfrAngular

Ce projet a été généré avec [Angular CLI](https://github.com/angular/angular-cli) version 21.0.0.

## Pourquoi une énième implémentation du DSFR ?

- les alternatives ne me convenaient pas sur un projet Angular public.
  - `vue-dsfr` obligeait à changer de framework, on ne change pas de framework.
  - `@edugouv/ngx-dsfr` est trop lourd, non-modulaire, et avec une grosse dette technique non-résorbée.
  - `@gouvfr/dsfr` doit rester la source unique de vérité des composants.

## Architecture

Le projet sera constitué des modules suivants :

| module                  | description                                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------- |
| dsfr-angular-components | implémentation fine en angular du DSFR, utilise directement les CSS du DSFR, encapsule le html                        |
| dsfr-angular-molecules  | composants plus riches, utilisant et agrégant les composants de base, tout ce qui n'est pas fournit par le DSFR, source des API : proche d'angular/material |
| dsfr-angular-templates  | pages complètes (erreur, 404, login, création de compte), composants "métier" (adresse, nom, etc...)                  |
| dsfr-angular-charts     | librairie de tableaux/graphiques, encapsulation de [dsfr-chart](https://github.com/GouvernementFR/dsfr-chart).        |

Cette approche permettra de livrer indéependamment chaque librairie, typiquement seul le shell aura besoin de -templates.
Et à optimiser les livraisons / build. (Une mise à jour du DSFR n'impacte que `dsfr-angular-components`
La librairie `@gouvr/dsfr` sera en peerDepencies, les utlisateurs devront accepter la license.

## Règles de développement

- Angular moderne (21+), [signals](https://angular.dev/essentials/signals), `ChangeDetectionStrategy.OnPush` partout, pas de `NgModules`, pas de vieux `@Input()`/`@Output()`, compatibilité [Signal Forms](https://angular.dev/essentials/signal-forms)
- Utilise les points d'entrée secondaires d'[`ng-packagr`](https://github.com/ng-packagr/ng-packagr/blob/main/docs/secondary-entrypoints.md) pour une approche performante et modulaire (si un composant n'est pas utilisé, son code JS et CSS ne doit pas être chargé)
- Schematics obligatoire pour tout changement cassant, schematics d'ajout pour initier un nouveau projet utilisant angular et le DSFR en une commande.
- Utiliser au maximum la transclusion pour permettre aux utilisateurs de fournir des éléments riches par composition par exemple, composants `<dsfr-card>`, `<dsfr-card-header>`, `<dsfr-card-body>`, `<dsfr-card-footer>` plutôt qu'une accumulation d'input / outputs.
- Autant que possible, déléguer aux utilisateurs la sémantique HTML à l'aide, soit de sélecteur de composant par attribut, soit par des directives dans les cas d'éléments simples.
- Encapsuler un maximum le CSS, les utilisateurs devraient uniquement utiliser les composants angular, sans être obligé de rajouter des classes `.fr-*` partout. (Exception faite des classes d'[espacement](https://www.systeme-de-design.gouv.fr/version-courante/fr/fondamentaux/grille-et-points-de-rupture) pour les [dispositions en grille](https://www.systeme-de-design.gouv.fr/version-courante/fr/fondamentaux/grille-et-points-de-rupture)).
- Application de démo permettant de tester les composants.
- Storybook pour reproduire visuellement les cas d'usage officiel.
- Ne documenter que l'API des composants, chaque doc de composant doit avoir un lien officiel vers le [site officiel](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants)
- Rester accessible (RGAA 4.1), légèr et moderne, tout ce qui peut être délégué à [`@angular/cdk`](https://material.angular.dev/cdk/categories) et [`@angular/aria`](https://angular.dev/guide/aria/overview) doit l'être. Ne réinventons pas la roue.

## Décisions d'Architecture

voir dans [./docs/adr](docs/adr)

## Outils

### Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

### Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

### Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

### Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

### Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
