# Dorsaz Apiculture

Page d'attente « Bientôt en ligne » : fond noir, logo doré avec reflet animé, signature blanche.

## Contenu

- `public/` : le site tel qu'il est envoyé sur l'hébergement (HTML autonome, aucune dépendance).
- `.github/workflows/deploy.yml` : à chaque push sur `main`, le dossier `public/` est envoyé sur l'hébergement Infomaniak en FTPS. Le déploiement peut aussi être lancé à la main depuis l'onglet Actions.

## Configuration du déploiement

Dans GitHub, *Settings › Secrets and variables › Actions*, ajouter ces secrets (le compte FTP doit s’ouvrir directement dans le dossier du site, les fichiers sont envoyés à sa racine) (jamais dans le code, le dépôt est public) :

| Secret | Exemple | Où le trouver |
| --- | --- | --- |
| `FTP_SERVER` | `xxxx.ftp.infomaniak.com` | Manager Infomaniak › Hébergement › FTP / SSH |
| `FTP_USERNAME` | compte FTP | idem |
| `FTP_PASSWORD` | mot de passe du compte FTP | idem |


Conseil : créer un compte FTP dédié, limité au dossier du site.
