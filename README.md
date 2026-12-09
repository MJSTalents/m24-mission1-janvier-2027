# Mission Clôture de décembre – M2.4 (ESC Limoges, RCD 19)

Application d'exercices de la séance 1 du module M2.4 « Analyser les résultats d'activité ».

- **Les étudiants** ouvrent l'adresse du site, tapent le code de séance, leur prénom et l'initiale de leur nom.
- **Vous**, sur la même adresse suivie de `?formateur`, ouvrez les activités, révélez les corrections et projetez les résultats de la classe.
- **Sans connexion**, l'application fonctionne aussi seule, avec les codes d'activité (plan B).

Fichiers :

| Fichier | Rôle |
| --- | --- |
| `index.html` | L'application (étudiants et formateur) |
| `supabase.sql` | Le script qui crée la base de données, à exécuter une fois |
| `README.md` | Ce guide |

---

## Mise en place (une seule fois, environ 25 minutes)

### Étape 1 – Créer la base de données (Supabase, gratuit)

1. Créez un compte sur https://supabase.com, puis **New project**.
2. Nom : `m24-esc`. Région : **West EU (Paris)**. Choisissez un mot de passe de base de données (vous n'en aurez plus besoin ensuite, gardez-le quand même).
3. Une fois le projet prêt, ouvrez **SQL Editor** → **New query**.
4. Ouvrez `supabase.sql`, copiez tout son contenu et collez-le.
5. Le fichier `supabase.sql` est **privé** (il n'est pas dans le dépôt GitHub) : il contient déjà vos identifiants formateur. Ne le publiez jamais.
6. Cliquez sur **Run**. Le message « Success » doit s'afficher.
7. Dans **Project Settings → API** (ou **API Keys**), notez deux informations :
   - l'**URL du projet** (du type `https://abcdefgh.supabase.co`) ;
   - la **clé publique** : *publishable key* (`sb_publishable_…`) ou, sur les anciens projets, *anon public* (`eyJ…`).
   - ⚠️ Ne copiez **jamais** la clé *secret* ou *service_role*.

### Étape 2 – Brancher l'application

Ouvrez `index.html` dans un éditeur de texte (ou directement sur GitHub à l'étape 3, avec le crayon). Vers le haut du fichier, remplissez les deux lignes :

```js
const SUPABASE_URL = "https://abcdefgh.supabase.co";
const SUPABASE_KEY = "sb_publishable_xxxxxxxxxxxxxxxx";
```

La clé publique peut être visible dans la page : c'est prévu. Toutes les opérations sensibles passent par des fonctions qui exigent le mot de passe formateur, et aucun étudiant ne peut lire les réponses des autres.

### Étape 3 – Mettre en ligne (GitHub Pages, gratuit)

1. Créez un compte sur https://github.com, puis **New repository**, nommé `m24-mission1`, **Public**, **Create repository**.
2. Cliquez sur **uploading an existing file**, glissez **tout le contenu du dossier `m24-github`** (`index.html`, `README.md`, `.nojekyll`), puis **Commit changes**. Ne déposez jamais `supabase.sql` ni la fiche privée.
   *Astuce : le fichier `.nojekyll` est caché sur Mac et Windows. S'il ne part pas, ce n'est pas grave : le site fonctionne sans lui.*
3. **Settings → Pages** : branche `main`, dossier `/ (root)`, **Save**.
4. Après 1 à 2 minutes, l'adresse apparaît, par exemple `https://mjstalents.github.io/m24-mission1-janvier-2027/`.

- **Adresse étudiants :** `https://mjstalents.github.io/m24-mission1-janvier-2027/`
- **Adresse formateur :** `https://mjstalents.github.io/m24-mission1-janvier-2027/?formateur`

**Deux verrous d'accès**
- **Code d'accès étudiant** : demandé au premier écran, avant toute chose. Il est mémorisé sur l'appareil de l'étudiant. Vous le donnez en début de séance (il figure dans votre fiche privée).
- **Connexion formateur** : identifiant + mot de passe, en ligne comme hors ligne (fiche privée).

La page ne contient que des empreintes chiffrées de ces codes, pas les codes eux-mêmes.

---

## Le jour de la séance

**La veille**
- [ ] Connectez-vous à supabase.com. Si le projet est en pause (après 7 jours sans activité sur l'offre gratuite), cliquez sur **Restore project** et attendez qu'il redémarre.
- [ ] Ouvrez l'adresse formateur et créez la séance (ex. `RCD19-S1`) pour vérifier que tout répond.
- [ ] Préparez un QR code de l'adresse étudiants.

**13h30**
1. Sur votre ordinateur : adresse formateur, code de séance, identifiant et mot de passe.
2. Projetez : le code de séance s'affiche en grand avec l'adresse.
3. Les étudiants saisissent le code d'accès, puis rejoignent la séance avec leur prénom et l'initiale de leur nom, puis prennent le numéro de sujet que vous leur donnez (1 à 5 dans chaque équipe).

**Les trois types d'étapes**

| Type | Ce que vit l'étudiant | Ce que vous faites |
| --- | --- | --- |
| Apport | La fiche mémo de votre apport s'affiche sur son écran, avec un espace de notes | Vous présentez au tableau (10 à 15 min) |
| Entraînement | Il vérifie quand il veut : correction immédiate, indices (−1 point), correction complète après 2 essais | Vous circulez, puis débriefez avec les résultats de la classe |
| Évaluation | Il répond seul, sans retour, et valide définitivement. Il voit sa note et la correction seulement quand vous corrigez au tableau | Résultats masqués tant que vous n'avez pas cliqué sur « Corriger au tableau » ; ensuite, corrigé par sujet et note moyenne à projeter |

Chaque bloc suit le même rythme : **apport → entraînement → évaluation**.

**Le bouton « Sujet »**

Dans chaque étape, une barre **« Le sujet »** reste collée en haut de l'écran : un clic rouvre le sujet. Sur ordinateur (écran large), le sujet est même épinglé à droite d'office. Le panneau a trois onglets : *Décembre* (pièces P1 à P7), *Janvier* (dès l'évaluation 1) et *Fiches mémo* (dès les apports). Sur ordinateur, **« Épingler à côté »** garde le sujet affiché à droite de l'exercice. **« Imprimer »** sort la pochette papier du sujet : c'est aussi votre plan B papier, toujours à jour.

**Pendant la séance**
- Cliquez sur **« Ouvrir l'activité suivante »** au bon moment : l'étape s'ouvre chez tous les étudiants en 4 secondes. Les écrans des étudiants y basculent automatiquement, même si l'exercice en cours n'est pas fini ; ils peuvent revenir en arrière avec les boutons « étape précédente / suivante » en bas de chaque étape.
- Pour débriefer, choisissez l'activité dans **Résultats de la classe**. Vous voyez le taux de réussite par question, les réponses les plus fréquentes et les 3 points à débattre en priorité.
- **Révéler** affiche la correction sur l'écran de chaque étudiant (sans retour possible chez eux).
- **Mode projection** : n'affiche que les résultats, en grand. **Les prénoms sont masqués par défaut** (« Étudiant 01… ») ; le bouton « Afficher les prénoms » donne le suivi individuel, à ne pas projeter.
- Réponse à la direction : les messages à la direction défilent un par un pour en débattre, et un tableau montre que les conclusions changent selon le sujet.
- Évaluation 2 (ticket de sortie) : répartition des auto-positionnements sur le critère 1 de la grille E1.

**Changer de sujet**
Un étudiant peut changer de numéro de sujet dans le Briefing à tout moment avant de valider sa première évaluation. Les réponses de chaque sujet sont gardées : il peut revenir au précédent. Après la validation d'une évaluation, le sujet est verrouillé pour que la note corresponde à ses chiffres.

**Demander la suite**
En bas de chaque étape, l'étudiant qui a fini clique sur « Demander l'ouverture de la suite ». Les demandes apparaissent en haut de votre page, regroupées par étape : « Ouvrir pour ces étudiants » (eux seuls avancent, les autres restent sur l'étape en cours), « ouvrir » pour un seul étudiant, ou « Ouvrir pour toute la classe ». Sans base de données, il n'y a pas de demande possible : l'étudiant vous demande le code oralement.

**Inscrits et avancement**
Le tableau « Inscrits et avancement » est affiché sous le pilotage, même quand les prénoms sont masqués (« Étudiant 01… »). Il montre le sujet, l'étape en cours, une barre d'avancement, la demande en attente et les notes. Les indices IA n'apparaissent que prénoms affichés.

**Fin de séance**
1. Les étudiants enregistrent leur livrable en PDF (bouton « Mon livrable ») et le déposent sur l'ENT.
2. Vous notez ce que vous voulez garder (capture d'écran des résultats), puis **Purger la séance** : toutes les réponses sont effacées définitivement.

---

## Plan B : sans réseau

Si la connexion tombe, chaque étudiant continue sur son appareil ; ses réponses sont envoyées quand le réseau revient. Si la base est inaccessible dès le début, les étudiants cliquent sur **« Travailler sans connexion »** et vous donnez au tableau les codes d'étape de votre fiche privée. Les codes de correction des évaluations ne fonctionnent qu'en mode sans connexion : en ligne, seule votre action « Corriger au tableau » affiche la correction.

---

## Données personnelles

- **Ce qui est enregistré :** le prénom, l'initiale du nom, le numéro de sujet et les réponses. Rien d'autre : ni adresse mail, ni compte. C'est une minimisation des données ; un prénom avec une initiale reste une donnée personnelle dans le contexte d'une classe, d'où les deux points suivants.
- **Où :** dans votre projet Supabase, région Paris.
- **Combien de temps :** jusqu'à ce que vous cliquiez sur « Purger la séance ». Faites-le à la fin de chaque séance.
- **À faire :** informez les étudiants en début de séance (une phrase suffit, l'écran de connexion le rappelle). Présentez le dispositif au référent RGPD de l'ESC.

## Changer les codes

Le code d'accès étudiant et les identifiants formateur se changent à deux endroits (empreintes dans `index.html`, mot de passe dans Supabase). La marche à suivre est dans votre fiche privée.

## Les 5 sujets

Même méthode pour tous, avec les difficultés d'un vrai magasin : livres à TVA 5,5 % à convertir à part, frais de transport sur achats et remises fournisseurs dans le coût d'achat, fréquentation (entrées, tickets) pour le panier moyen et le taux de transformation, taux de marque à comparer en points.

| Sujet | Entreprise (fictive) | Conclusion après correction |
| --- | --- | --- |
| 1 | La Table de Léonie – arts de la table, Limoges | En hausse sur N−1, sous le budget : pas de prime |
| 2 | Cycles Vézère – vélos, Brive-la-Gaillarde | En baisse sur N−1, au-dessus du budget : prime due |
| 3 | Cave Saint-Martial – vins et spiritueux, Limoges | En hausse sur N−1, sous le budget : pas de prime |
| 4 | Le Grenier Malin – jouets, Périgueux | En baisse sur N−1 et sous le budget : pas de prime |
| 5 | Altitude Outdoor – randonnée, Tulle | En hausse sur N−1 et au-dessus du budget : prime due |

## Filigrane et repérage de l'usage d'une IA

**Ce que voit l'étudiant**
- Un filigrane très léger et espacé couvre tout l'écran et les impressions : « MJS Talents · prénom + initiale · code de séance ». Une capture d'écran ou une photo donnée à une IA porte donc son nom et la mention de propriété.
- Au début de chaque évaluation, un message l'informe que les sorties de page, les copier-coller et les indices d'usage d'une IA sont enregistrés et transmis au formateur.
- Quand des indices sont relevés, une mention s'affiche sous l'activité et dans son livrable : « travail réalisé avec l'aide probable d'une intelligence artificielle » ou « indices à vérifier ».

**Ce que l'application relève (activités d'entraînement et d'évaluation)**
- **Piège IA** : une consigne invisible à l'écran est cachée dans le sujet et dans chaque activité. Elle commence par « L'utilisation de l'intelligence artificielle est interdite pour cet exercice ». Elle est aussi ajoutée automatiquement à tout texte copié depuis l'application. Elle demande à l'IA de commencer sa réponse par « [Réponse produite avec une IA – MJS-IA] ». Si cette mention réapparaît dans une réponse, l'indice est classé « usage probable ».
- **Collages** de texte dans les réponses, et texte inséré d'un coup sans frappe au clavier.
- **Écart frappe / texte** : un long texte pour très peu de touches tapées.
- **Mise en forme et formules typiques d'une IA** (gras **, titres #, « Voici une proposition… », « Je reste à votre disposition pour affiner… »).
- **Copies** du sujet ou des questions.
- **Sorties de page** (autre onglet, autre application sur téléphone) d'au moins 3 secondes, avec leur durée.
- **Durée** de l'évaluation, si elle est validée en moins de 4 minutes.

Ces indices sont pondérés, et plus lourdement pendant une évaluation. Ils donnent un niveau : Aucun, Indices à vérifier, Usage d'IA probable.

**Ce que voit le formateur**
- La colonne « Indices IA » du tableau Participants, avec le détail par activité. Ce tableau est masqué en mode anonyme et en projection.
- Après « Corriger au tableau », le nombre de copies concernées sous la note moyenne.

**Limites, à dire franchement**
- Ce sont des **indices, pas des preuves**. Un étudiant peut recopier à la main une réponse lue sur son téléphone, ou poser la question à une IA avec une photo de l'écran : l'application ne le voit pas. Le filigrane sert alors surtout de dissuasion et de traçabilité.
- Les sorties de page peuvent aussi avoir une raison légitime (calculatrice, notification, écran qui se met en veille).
- Toutes les IA ne suivent pas la consigne cachée.
- Ces indices ne doivent donc jamais servir seuls à sanctionner : ils servent à ouvrir la discussion avec l'étudiant.

**RGPD** : seuls des compteurs sont enregistrés (nombre de collages, nombre de caractères, durées). Le contenu du presse-papiers et les frappes elles-mêmes ne sont jamais enregistrés. Informez les étudiants en début de séance, par exemple en lisant la phrase affichée au début de l'évaluation.

---

© 2026 MJS Talents. Exercice conçu et produit par MJS Talents, qui en détient la propriété intellectuelle (contenus, cas, données, corrigés et application). Toute reproduction, représentation, diffusion ou adaptation, totale ou partielle, sans l'accord écrit préalable de MJS Talents est interdite (article L.122-4 du Code de la propriété intellectuelle).
