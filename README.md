# Carnet de comptes

Application web de gestion de comptes bancaires en dinars tunisiens (DT), pensée pour tablette Android. En français, sans serveur ni dépendance.

## Fonctions
- Comptes multiples, virements, ajustement de solde
- Opérations avec recherche et filtres
- Statistiques : revenus et dépenses, catégories, évolution du solde, comparaison annuelle, calendrier
- Budgets, échéances récurrentes, objectifs d'épargne, dettes et prêts
- Import et export JSON, export CSV
- Thème clair ou sombre, masquage des montants
- Installable et utilisable hors ligne

## Mise en ligne avec GitHub Pages
1. Créez un dépôt et envoyez-y tous les fichiers de ce dossier.
2. Ouvrez **Settings → Pages**, choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. Ouvrez l'adresse indiquée sur la tablette avec Chrome, puis menu ⋮ → **Ajouter à l'écran d'accueil**.

## Vos données
Elles restent dans le navigateur de l'appareil (`localStorage`). Rien n'est envoyé à un serveur, et deux appareils ne se synchronisent pas.
Effacer les données de Chrome les supprime : exportez régulièrement une sauvegarde (**Réglages → Exporter JSON**).

Pour reprendre vos données : **Réglages → Importer un JSON**.

> Ne déposez jamais vos sauvegardes dans le dépôt.
