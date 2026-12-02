# LITHA — Pilotage REP

Application web statique issue du simulateur V8. Cinq onglets : tableau de bord, REP ménagère, REP PRO, scénarios, référentiel et tarifs. Pas de compilation, pas de serveur de calcul, pas de dépendance externe.

## Mettre en ligne avec GitHub Pages

1. Créer un dépôt GitHub nommé `litha-rep`.
2. Décompresser l'archive et déposer les fichiers de ce dossier **à la racine** du dépôt, sur la branche `main` (`index.html`, `styles.css`, `app.js`, `.nojekyll`, `.gitignore`, `README.md`).
3. Dans **Settings > Pages**, sélectionner **Deploy from a branch**, puis `main` et `/(root)`, et enregistrer.
4. Utiliser l'adresse affichée par GitHub Pages (généralement `https://<compte>.github.io/litha-rep/`).

Documentation : https://docs.github.com/fr/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Première utilisation

Sur le site, cliquer sur **Charger le fichier privé** et sélectionner le fichier `Litha_Donnees_initiales_PRIVEES.json` livré séparément. Cliquer sur **Importer et recalculer** et accepter la restauration. Le fichier contient le référentiel, les données 2025 et les barèmes 2027 de la V8. Le contrôle historique conserve les montants de référence du classeur, sans les publier dans le dépôt.

**Ne jamais déposer ce JSON, les fichiers de ventes ou les sauvegardes Litha dans un dépôt publié.** Une page GitHub Pages peut être publique même si son dépôt est privé. L'application n'intègre pas d'authentification ; le code, la marque et les hypothèses génériques restent visibles sur le site. Vérifier également l'autorisation interne de publier le code sous la marque Litha. Utiliser un hébergement à accès restreint si le site lui-même doit rester privé.

## Import annuel en deux colonnes

Cliquer sur **Importer les ventes**, choisir l'année réelle et le périmètre (tous canaux ou BtoB, BtoC, CHR), puis déposer un fichier `.xlsx` / `.csv` ou coller deux colonnes d'Excel.

```csv
Référence produit;Quantité
EXEMPLE-001;1200
EXEMPLE-002;450
```

Les codes d'exemple ne sont pas des références réelles. Le bouton **Modèle Excel (2 colonnes)** génère le modèle avec les codes connus pour le périmètre choisi. Pour les anciennes lignes sans code, le libellé exact peut servir de référence de rapprochement. Saisir les ventes annuelles réelles en unités de vente, nettes des retours ; utiliser des quantités entières non négatives. Une colonne facultative `Canal` est acceptée. Ne pas mélanger un total consolidé et des quantités ventilées par canal.

Cliquer sur **Vérifier le fichier**, contrôler les correspondances et les éventuelles ambiguïtés, puis **Confirmer et recalculer**. Les lignes répétées sont additionnées. Les ventes importées remplacent celles du périmètre choisi ; elles ne s'ajoutent pas au précédent import. Les références inconnues ou ambiguës non résolues restent « À qualifier » et sont exclues des calculs de contribution jusqu'à leur affectation. Les données de référence restent modifiables dans Référentiel & tarifs.

Au changement de millésime, les autres ventes et quantités d'expédition sont remises à zéro. Importer aussi les autres canaux ou confirmer leur absence de ventes, puis renseigner les cartons. Un import global remplace l'ensemble des ventes. Les quantités d'expédition ne se déduisent pas automatiquement des unités de vente. Les corrections directes sont annulées lors d'un import simple ; les saisies manuelles de service sont réinitialisées lors d'un nouvel exercice, d'un import global ou de l'import d'une référence de service. Contrôler ensuite les responsabilités REP et les masses des emballages de service.

Le calcul est dynamique après import, contrairement au mode historique de recensement Excel. Les contrôles et les liens vers les données manquantes restent actifs. Les contributions complémentaires à l'emballage restent indicatives et les exports servent à préparer la déclaration, pas à déposer un format homologué.

## Conservation des données

Le navigateur utilise `localStorage` lorsque disponible. Les données ne sont pas envoyées au serveur par le code de l'application. Pas de synchronisation entre utilisateurs ni de base partagée. Chaque navigateur initialise son projet une fois ; utiliser **Sauvegarder le projet** pour transférer les données à un autre collaborateur. Conserver la sauvegarde dans un espace interne approuvé. Effacer les données du navigateur peut supprimer le projet local.

## Tester localement

Ouvrir `index.html` dans un navigateur moderne, ou servir le dossier avec `python -m http.server 8000` et ouvrir `http://localhost:8000`. Préférer un hébergement HTTPS pour les usages réguliers. Aucun envoi de données par le site ; les liens vers les guides officiels peuvent ouvrir les sites externes à la demande.
