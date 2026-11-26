# ADR 0002 : Documentation avec une instance Storybook unique

- **Statut** : Accepté
- **Date** : 2026-11-26

## Contexte

Le workspace contient plusieurs bibliothèques Angular, sans application. Nous avons besoin :

- d'un environnement de développement pour les composants (playground) ;
- d'un site de documentation pour les consommateurs, basé sur des pages MDX avec des exemples interactifs, sans exposer le playground complet.

Storybook pour Angular fonctionne comme une cible (builder) de l'Angular CLI. Cette cible n'est pas obligatoirement liée à la bibliothèque qu'elle documente.

## Décision

### Une instance unique à la racine du workspace

- La configuration Storybook est dans `.storybook/` à la racine du workspace.
- Une seule cible Storybook couvre toutes les bibliothèques, via un glob sur `projects/` :

  ```ts
  // .storybook/main.ts
  import type { StorybookConfig } from '@storybook/angular';

  const config: StorybookConfig = {
    stories: ['../projects/**/*.mdx', '../projects/**/*.stories.ts'],
    addons: ['@storybook/addon-docs'],
    framework: { name: '@storybook/angular', options: {} },
  };
  export default config;
  ```

- Un `tsconfig` dédié inclut les sources de toutes les bibliothèques :

  ```json
  // .storybook/tsconfig.json
  {
    "extends": "../tsconfig.json",
    "compilerOptions": { "types": ["node"] },
    "include": ["../projects/**/*.ts", "./*.ts"],
    "exclude": ["../projects/**/*.spec.ts"]
  }
  ```

- Les styles et assets globaux (CSS DSFR, polices, icônes) sont déclarés une seule fois dans les options `styles` et `assets` du builder.
- Compodoc est exécuté une seule fois sur ce `tsconfig`, ce qui couvre toutes les bibliothèques.
- Les `paths` du `tsconfig.json` racine pointent vers les sources des bibliothèques (`projects/<lib>/src/public-api.ts`) et non vers `dist/`. Il n'est donc pas nécessaire de compiler les bibliothèques avant de lancer Storybook.

### Deux cibles : playground et documentation

- `storybook` : Storybook complet pour le développement (canvas, contrôles, addons).
- `build-docs` : build en **mode docs**, qui masque le canvas, le panneau des addons et la barre d'outils. La barre latérale ne liste que les pages de documentation.

```json
"storybook": {
  "builder": "@storybook/angular:start-storybook",
  "options": {
    "configDir": ".storybook",
    "tsConfig": ".storybook/tsconfig.json",
    "port": 6006
  }
},
"build-docs": {
  "builder": "@storybook/angular:build-storybook",
  "options": {
    "configDir": ".storybook",
    "tsConfig": ".storybook/tsconfig.json",
    "outputDir": "dist/docs",
    "docsMode": true
  }
}
```

Ces cibles sont rattachées à un projet hôte dédié dans `angular.json` (par exemple `storybook-host`, avec `root: ""`). Elles ne dépendent ainsi d'aucune bibliothèque en particulier.

### Pages MDX uniquement

- Les stories ne sont pas affichées dans la barre latérale (tag global `!dev`), mais restent utilisables dans les pages MDX :

  ```ts
  // .storybook/preview.ts
  const preview: Preview = { tags: ['!dev'] };
  ```

- Pas de tag `autodocs` : la documentation de chaque composant est rédigée à la main en MDX.
- Les pages MDX intègrent les exemples avec les blocs `Canvas` et `Controls` :

  ```mdx
  import { Meta, Canvas, Controls } from '@storybook/addon-docs/blocks';
  import * as ButtonStories from './button.stories';

  <Meta of={ButtonStories} />

  # Bouton

  <Canvas of={ButtonStories.Primary} />
  <Controls of={ButtonStories.Primary} />
  ```

- L'interface peut être allégée et personnalisée (thème DSFR) dans `.storybook/manager.ts` :

  ```ts
  import { addons } from 'storybook/manager-api';
  addons.setConfig({ showToolbar: false, showPanel: false, enableShortcuts: false });
  ```

## Conséquences

### Positives

- Une seule configuration à maintenir pour toutes les bibliothèques.
- Une seule commande pour lancer ou construire la documentation.
- Le même code (stories) sert au développement et à la documentation.
- Les consommateurs voient une documentation rédigée avec des exemples interactifs, sans le playground.

### Négatives

- Le site garde l'apparence de Storybook (barre latérale, recherche, mise en page). La personnalisation est limitée au thème.
- Chaque composant documenté demande une page MDX écrite à la main.
- Vérifier la compatibilité de `@storybook/angular` avec la version d'Angular utilisée (voir ADR 0001), ainsi que la présence de l'option `docsMode` dans la version de Storybook installée.

## Alternatives écartées

- **Une instance Storybook par bibliothèque, regroupées par composition (`refs`)** : utile seulement si les bibliothèques sont versionnées ou déployées séparément. Ce n'est pas notre cas, et cette approche multiplie les configurations et les builds.
- **Site de documentation dédié** (Astro Starlight, Docusaurus ou application Angular) avec des stories intégrées par iframe : navigation et apparence entièrement libres, mais un coût de mise en place et de maintenance trop élevé pour le besoin actuel.
