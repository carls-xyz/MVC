# MVC — base du projet « Parc d'activités »

Version de travail du projet MVC en PHP orienté objet réalisé à l'IIM (décembre 2025), conservée pour l'historique.

Son principal intérêt est le fichier **`parc_activite.sql`**, le schéma de base de données utilisé par toutes les versions du projet : tables `users`, `activities`, `type_activite` et `reservations`.

La version finale du projet, documentée et fonctionnelle, se trouve dans [IIM_A2CDI_PHPOO](https://github.com/carls-xyz/IIM_A2CDI_PHPOO).

## Importer le schéma

```bash
mysql -u root -p parc_activite < parc_activite.sql
```
