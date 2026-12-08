# Legendre Charge ⚡

Application de réservation des **3 bornes de recharge électrique** du site Legendre de **Chambéry / Bassens**.

## Objectif

Permettre aux collaborateurs de consulter les disponibilités et de réserver rapidement un créneau depuis leur téléphone ou leur ordinateur, idéalement via Microsoft Teams.

## Fonctionnalités visées

- Affichage des trois bornes et de leurs disponibilités.
- Réservation et consultation des créneaux.
- Identification des collaborateurs avec leur compte professionnel Microsoft 365.
- Mise à jour partagée des réservations pour éviter les conflits.
- Utilisation sur mobile et dans Teams.

> **État du projet :** projet en cours de conception. La présence de ce dépôt ne signifie pas qu'une application fonctionnelle ou un service de réservation partagé est déjà déployé.

## Architecture et hébergement

Deux options sont à distinguer :

| Option | Usage | Publication |
| --- | --- | --- |
| Site web HTML/CSS/JavaScript ou React | Maquette et interface web | GitHub Pages si site statique |
| Power Apps + SharePoint / Microsoft 365 | Application interne avec utilisateurs et données partagées | Publication dans Power Apps, puis intégration possible à Teams |

**Attention :** GitHub héberge le code et la documentation, mais GitHub Pages ne fournit pas à lui seul l'authentification Microsoft 365 ni une base de réservations partagée. Ne jamais publier de mots de passe, jetons ou secrets dans le dépôt.

## Mettre une maquette web en ligne avec GitHub Pages

### Site HTML statique

1. Ajouter les fichiers du site au dépôt, avec un fichier `index.html` à la racine.
2. Ouvrir **Settings > Pages** dans GitHub.
3. Dans **Build and deployment**, sélectionner **Deploy from a branch**.
4. Choisir la branche `main`, puis le dossier `/ (root)` et enregistrer.
5. Consulter l'adresse du site indiquée dans **Settings > Pages**.

### Projet React / Vite

Si le projet utilise Vite, vérifier que le fichier `package.json` contient les scripts nécessaires, puis lancer :

```bash
npm install
npm run build
npm run preview
```

Dans `vite.config.js`, configurer le chemin de base pour un dépôt de projet GitHub Pages :

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  base: '/NOM_DU_DEPOT/',
});
```

Pour automatiser le déploiement du dossier `dist`, configurer un workflow GitHub Actions adapté au projet et sélectionner **Settings > Pages > Source: GitHub Actions**.

## Pour une application réellement partagée dans Teams

1. Créer une source de données partagée, par exemple des listes SharePoint pour les bornes et les réservations.
2. Créer l'application Canvas dans Power Apps.
3. Connecter l'application aux données et configurer les autorisations.
4. Mettre en place des contrôles empêchant les réservations simultanées d'une même borne.
5. Publier et partager l'application avec les collaborateurs autorisés.
6. Ajouter l'application à Microsoft Teams et tester les parcours sur mobile.

Cette solution nécessite les droits et licences appropriés dans l'environnement Microsoft 365 de l'organisation.

## Dépannage

| Problème | Points à vérifier |
| --- | --- |
| Erreur 404 | Chemin du site, branche et dossier publiés, présence de `index.html`. |
| Page blanche | Chemins des ressources, paramètre `base` de Vite et console du navigateur. |
| `npm ci` échoue | Présence et cohérence de `package-lock.json`. |
| Échec de compilation | Scripts de `package.json` et journaux GitHub Actions. |
| `Bad Gateway` ou erreur de port 8080 | Vérifier le mode d'hébergement, le port attendu par l'hébergeur et l'écoute du serveur sur `0.0.0.0`. GitHub Pages ne lance pas de serveur Node ou Docker. |
| Réservations non partagées | Vérifier qu'une véritable source de données commune est utilisée, et non le stockage local du navigateur. |

## Informations utiles en cas d'erreur

Pour diagnostiquer un problème, fournir :

- Le message d'erreur exact et l'étape concernée.
- Le type de projet (HTML, Vite, Next.js, Power Apps, etc.).
- Les fichiers de configuration pertinents (`package.json`, `vite.config.js`, workflow), sans secrets.
- Les journaux de déploiement ou une capture de la console du navigateur.

---

**Projet :** Legendre Charge  
**Site :** Chambéry / Bassens  
**Usage :** réservation interne des bornes de recharge électrique.
