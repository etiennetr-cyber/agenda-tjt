# Agenda TJT

Agenda partagé familial **100 % autonome** : un seul fichier `index.html`, aucune installation, aucune dépendance externe, aucune donnée personnelle dans le code.

## Fonctionnalités

- **Vues** : Jour, 3 jours, Semaine, Mois (navigation ‹ › + Aujourd'hui)
- **Multi-utilisateurs** : verrou par **code à 4 chiffres** (modifiable dans ⚙️ Réglages, défaut `0000` pour chacun)
- **Agendas colorés paramétrables** (ajouter / renommer / changer la couleur) : 3 agendas personnels + `RDV immo` (gris) + `Famille` (jaune)
- **Événements** : titre, date, heure, durée, lieu, notes, icône (🏖 ✈️ 🎄 🎂 …), **rappel par notification dans l'appli**
- **Récurrences complètes** : chaque semaine, 1 semaine sur 2, chaque mois, **« le 1er mardi du mois »** (et les autres ordinaux), chaque année, quotidien
- **Visibilité** : tous voient tout par défaut ; option **🔒 privé** (invisible pour les autres utilisateurs)
- **Pense-bêtes** (tâches sans date, type notes) : cochables → barrées → **historique horodaté** conservé
- **Dictée vocale** (Web Speech API sur Chrome/Android ; sur iPhone, le micro du clavier Siri dicte dans les champs) avec grammaire simple, pré-remplissage du formulaire, confirmation obligatoire
- **Recherche globale** (événements + pense-bêtes)
- **Import / export .ics** dans ⚙️ Réglages : récurrences (RRULE) conservées, compatible Google Agenda, Outlook, calendrier iPhone/Android ; dédoublonnage par UID.
- **Import intelligent du passé** : par défaut, l'import **ignore les événements passés** (l'export Google contient tout l'historique depuis la création de l'agenda) ; les **séries récurrentes démarrées dans le passé sont conservées**. Une case permet de décocher ce filtre pour tout importer.
- **Nettoyage** : bouton 🧹 *Supprimer les événements passés* dans ⚙️ Réglages → Divers (supprime les événements ponctuels passés ET les séries récurrentes terminées ; les séries encore actives sont conservées).
- **Fins de série respectées (UNTIL / COUNT)** : une récurrence importée s'affiche seulement entre sa date de début et sa date de fin — une série hebdomadaire arrêtée en 2019 n'apparaît plus en 2026, une série annuelle sans fin de série continue d'apparaître chaque année. Export .ics : UNTIL et COUNT restitués.
- **Import multi-agendas** : accepte le **zip d'export Google Agenda** (un .ics par agenda), plusieurs .ics à la fois, ou un .ics reçu de l'extérieur ; chaque agenda contenu est détecté (nom du calendrier) et vous choisissez sa destination, y compris **créer automatiquement un nouvel agenda** au nom du calendrier importé (couleur attribuée automatiquement)
- **Jours fériés français** calculés automatiquement (fêtes fixes + algorithmes de Pâques/Ascension/Pentecôte) ; **périodes de vacances scolaires** renseignables dans les Réglages
- **Historique des modifications** (200 dernières entrées, qui + quoi + horodatage)
- **Base exportable/importable en JSON** (sauvegarde, transfert entre appareils)

## Déploiement sur GitHub Pages

1. Créer un dépôt **public** (ex. `agenda-tjt`).
2. Y déposer **tous les fichiers de ce dossier** (`index.html`, `manifest.json`, `sw.js`, les 3 icônes PNG, `.nojekyll`, ce README).
3. Dépôt → **Settings → Pages** → Branch `main`, dossier `/ (root)` → **Save**.
4. L'appli est servie sur `https://<compte>.github.io/agenda-tjt/` en HTTPS (nécessaire pour l'installation PWA et les notifications).
5. Sur téléphone/PC : ouvrir l'adresse → menu du navigateur → **Ajouter à l'écran d'accueil** → l'appli s'ouvre plein écran avec son icône, et fonctionne **hors ligne** (service worker).

## Règles de confidentialité

- Le code publié ne contient **aucune donnée personnelle** : les noms d'utilisateurs et agendas sont génériques à l'installation et se personnalisent dans ⚙️ Réglages (stockés dans le `localStorage` de l'appareil, jamais dans le code).
- Les données restent **dans le navigateur de l'appareil** ; les échanges se font par fichiers (export/import JSON ou .ics), par exemple via un dossier partagé de votre choix (kDrive ou autre).

## Développement

- `index.html` : application complète (HTML + CSS + JS inline, ~600 lignes de code). Aucun build, aucun CDN.
- Pour modifier : éditer le fichier, pousser, recharger avec Ctrl+F5 (le service worker met à jour le cache à la prochaine visite en ligne).
- Vérifier la syntaxe du script après chaque édition : extraire le contenu de `<script>` et passer `node --check`.

## Licence

MIT.
