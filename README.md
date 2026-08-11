# PointPilot Catalog

Catalogue public et versionné des cartes de crédit canadiennes utilisées par l’application privée PointPilot.

## Fichiers

- `catalog.json` : catalogue courant consommé par l’application Android.
- `schema.json` : schéma JSON minimal permettant de valider le catalogue.

## Gouvernance des données

- Les offres sont datées et accompagnées d’une URL source.
- Une promotion expirée reste identifiable par `offerEndDate`.
- PointPilot valide entièrement le document avant de remplacer son cache local.
- Le catalogue intégré à l’APK demeure disponible si le téléchargement échoue.
- Aucune donnée personnelle ni donnée de carte de crédit n’est stockée ici.

Les renseignements sont fournis à titre indicatif. Les modalités officielles de l’émetteur prévalent toujours.
