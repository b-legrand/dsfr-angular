# ADR 0001 : Version d'Angular cible des bibliothèques

- **Statut** : Accepté
- **Date** : 2026-11-26

## Contexte

Le workspace contient des bibliothèques Angular publiées avec ng-packagr. Nous voulons qu'elles soient utilisables par des applications sur plusieurs versions majeures d'Angular.

Deux options ont été étudiées :

1. Développer avec la dernière version (Angular 22) et déclarer un support des versions plus anciennes.
2. Développer avec la plus ancienne version supportée et déclarer un support des versions plus récentes.

### Compilation partielle et compatibilité

ng-packagr compile les bibliothèques en mode partiel (`compilationMode: "partial"`). Le code produit est ensuite traité par le linker Angular de l'application consommatrice. Ce format est compatible **vers l'avant uniquement** : une application peut consommer une bibliothèque compilée avec la même version d'Angular ou une version plus ancienne, mais pas plus récente.

Une bibliothèque compilée avec Angular 22 peut donc casser dans une application Angular 20 ou 21 :

- le code généré peut appeler des instructions runtime absentes des anciennes versions de `@angular/core` ;
- les fichiers `.d.ts` référencent des types d'Angular 22 et peuvent être générés par TypeScript 6, que les applications plus anciennes (TypeScript 5.8 / 5.9) ne savent pas toujours lire ;
- rien n'empêche d'utiliser des API propres à la v22 (`@Service`, Signal Forms stables, etc.). Une plage de `peerDependencies` élargie ne fait que masquer le problème jusqu'à ce qu'un consommateur casse.

### Cycle de support d'Angular

Chaque version majeure est supportée environ 18 mois (6 mois actifs, puis 12 mois de LTS) :

- Angular 20 (mai 2025) : fin de LTS vers novembre 2026, donc en fin de vie ;
- Angular 21 (novembre 2025) : LTS jusqu'à mai 2027 environ ;
- Angular 22 (mai 2026) : version actuelle.

Les dates exactes sont sur https://angular.dev/reference/releases.

## Décision

- Le workspace est développé et compilé avec **Angular 21**, la plus ancienne version majeure encore supportée.
- Les bibliothèques déclarent une plage de `peerDependencies` large :

  ```json
  "peerDependencies": {
    "@angular/core": ">=21.0.0 <23.0.0",
    "@angular/common": ">=21.0.0 <23.0.0"
  }
  ```

- La CI exécute les tests sur chaque version majeure supportée (21 et 22) : installation de la version, tests unitaires et build d'une application d'exemple.
- La version minimale est relevée quand la plus ancienne version sort du support Angular. Ce changement correspond à une version majeure de nos bibliothèques.

## Conséquences

### Positives

- Les bibliothèques fonctionnent avec Angular 21 et 22.
- Les API utilisées sont garanties disponibles sur toute la plage supportée.
- La matrice CI détecte les régressions et les dépréciations sur les versions plus récentes.

### Négatives

- Les fonctionnalités propres à Angular 22 ne sont pas utilisables. Conventions de code à respecter :
  - déclarer `changeDetection: ChangeDetectionStrategy.OnPush` explicitement (ce n'est pas le comportement par défaut avant la v22, et c'est sans effet en v22) ;
  - utiliser `@Injectable({ providedIn: 'root' })` à la place de `@Service` ;
  - ne pas exposer de Signal Forms dans les API publiques (expérimental en v21).
- Le fichier `AGENTS.md`, rédigé pour Angular 22, a été mis à jour avec ces conventions.
- Le workspace, initialisé en Angular 22, a été rétrogradé en Angular 21 :
  - `@angular/*` en `^21.2.0`, `@angular/cli` en `^21.2.33` ;
  - TypeScript en `~5.9.2` (Angular 21.0 et 21.1 n'acceptent pas TypeScript 6) ;
  - `strict` et `strictTemplates` déclarés explicitement dans `tsconfig.json` (activés par défaut avec TypeScript 6 / Angular 22, mais pas avec TypeScript 5.9 / Angular 21) ;
  - Node.js 26 n'est pas supporté par Angular 21 : utiliser une version LTS supportée (22 ou 24). Le champ `engines` de `package.json` reprend les versions de Node.js supportées, listées sur https://angular.dev/reference/versions.
- La matrice CI rallonge le temps d'exécution des pipelines.

## Alternative écartée

**Développer avec la dernière version et suivre les majeures d'Angular** (une version majeure de la bibliothèque par version majeure d'Angular, `peerDependencies` en `^22.0.0`). C'est l'approche d'Angular Material et de la plupart des bibliothèques. Elle est plus simple, mais elle impose aux consommateurs de suivre les mises à jour d'Angular dans les 6 mois, ce qui n'est pas garanti pour nos utilisateurs.
