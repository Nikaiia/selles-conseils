# Conseils carrosserie · Carrosserie Selles

Ce dossier contient les articles de la rubrique **« Conseils carrosserie »** du site
[sellescarrosserie-nice.com](https://sellescarrosserie-nice.com/conseils).

## Écrire ou modifier un article

1. Allez sur **https://sellescarrosserie-nice.com/admin**
2. Cliquez sur **« Se connecter avec GitHub »**
3. **Nouvel article** : bouton « Nouveau ». **Modifier** : cliquez sur l'article.
4. Cliquez sur **« Enregistrer »** : l'article est en ligne **3 à 5 minutes plus tard**.

Conseils :
- Cochez **« Brouillon »** pour enregistrer sans publier. Décochez-le quand l'article est prêt.
- Le bouton **« Demander un devis sur photo »** est ajouté automatiquement en bas de chaque article.
- Les photos sont allégées automatiquement à l'envoi.

Besoin d'aide : NextGen.

---

*Technique : un enregistrement = un commit sur `main` → webhook → déploiement automatique du site
(workflow `deploy-selles` du dépôt nextgen-workspace). Format : `articles/<adresse>.md`
(frontmatter `title`, `description`, `date`, `updated?`, `image?`, `image_alt?`, `draft`), images dans `images/`.*
