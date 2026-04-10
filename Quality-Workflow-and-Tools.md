# Quality Workflow and Tools

Cette page reprend les outils qu'on utilise réellement dans le projet pour garder une qualité correcte du code.

## Intégration continue

- **GitHub Actions** lance automatiquement les workflows sur `master` et `dev`.
- Dans ces workflows, on fait le build, les tests, puis les checks qualité.

## Tests

- **JUnit 5** pour les tests unitaires.
- **Cucumber** pour les scénarios BDD.
- Commande principale:

```bash
mvn test
```

## Couverture

- **JaCoCo** génère le rapport de couverture.
- Rapport local:

```text
target/site/jacoco/
```

- Les badges de couverture sont aussi mis à jour via CI.

## Analyse statique

- **SonarCloud** (écosystème SonarQube) est utilisé pour suivre la qualité globale.
- On s'en sert surtout pour voir les problèmes de maintenabilité, fiabilité et dette technique.

## Vérification complète avant livraison

```bash
mvn clean install
```

Cette commande compile, lance les tests et exécute les plugins qualité configurés dans le projet.
