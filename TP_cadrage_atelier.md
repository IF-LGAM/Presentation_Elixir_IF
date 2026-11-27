# Atelier Pratique & TP : « Les Bons Comptes » (Phoenix LiveView)

> ⏱️ **Durée totale de l'atelier :** 2 heures (Atelier hands-on encadré)  
> 🎤 **Présentation / Cadrage oral :** 5 minutes (Slide 16 / Clôture de la soutenance)  
> 👤 **Intervenant :** Gautier  
> 📂 **Dépôt officiel source :** [https://github.com/IF-LGAM/les_bons_comptes](https://github.com/IF-LGAM/les_bons_comptes)  
> 🛠️ **Environnement technique :** Pile Docker Compose isolée (Phoenix + PostgreSQL)  

---

## 1. Récupération du TP & Procédure de Fork

L'atelier repose sur un code source fourni et préconfiguré afin de garantir un démarrage instantané sans friction d'environnement.

### Procédure officielle pour les étudiants :
1. **Accès au dépôt source :** Se rendre sur l'URL officielle du projet : [https://github.com/IF-LGAM/les_bons_comptes](https://github.com/IF-LGAM/les_bons_comptes).
2. **Création du Fork :**
   - Cliquer sur le bouton **Fork** en haut à droite sur GitHub.
   - Sélectionner votre compte personnel ou votre organisation de binôme comme destination.
   - Conserver le nom du dépôt ou le préfixer par votre nom (`les_bons_comptes`).
3. **Clonage local de votre fork :**
   ```bash
   # Cloner votre propre fork (remplacer VOTRE-PSEUDO)
   git clone git@github.com:VOTRE-PSEUDO/les_bons_comptes.git
   cd les_bons_comptes
   ```
4. **Création de la branche de travail du binôme :**
   ```bash
   git checkout -b feat/tp-binome
   ```
5. **Configuration de l'upstream (optionnel, pour récupérer les patchs d'urgence) :**
   ```bash
   git remote add upstream git@github.com:IF-LGAM/les_bons_comptes.git
   git fetch upstream
   ```

---

## 2. Durée & Découpage Temporel (2 Heures)

Le temps alloué est calibré pour un groupe de Master 2 MIAGE avec travail en binôme.

| Phase | Durée | Activité & Objectif Clé | Rendu Attendu |
| :--- | :---: | :--- | :--- |
| **Phase 0 : Setup & Boot** | **15 min** | Fork GitHub, clone local, démarrage des conteneurs Docker, seeding de la base PostgreSQL. | Stack opérationnelle sur `http://localhost:4000` |
| **Phase 1 : Exploration BDD** | **30 min** | Inspection des schémas Ecto (`Expense`, `Wallet`), requêtage dans le contrôleur/LiveView, affichage brut dans le template HEEx. | Liste des dépenses affichée dynamiquement |
| **Phase 2 : Ajout de Données** | **40 min** | Implémentation du formulaire réactif LiveView (`phx-change`, `phx-submit`), validation par Changeset Ecto et persistance en base. | Nouvelle dépense enregistrée et visible |
| **Phase 3 : Temps Réel PubSub** | **25 min** | Brancher la diffusion `Phoenix.PubSub.broadcast/3` lors de l'ajout et l'écoute `handle_info/2` pour propager l'affichage aux autres clients. | Mise à jour simultanée sur 2 navigateurs |
| **Phase 4 : Débriefing & Q&A** | **10 min** | Revue collective de code, inspection de la BEAM sur `/dev/dashboard`, questions/réponses. | Synthèse des concepts assimilés |

---

## 3. Stack Technique Complète

L'application est conteneurisée. Aucune installation locale d'Elixir, Node.js ou PostgreSQL n'est nécessaire sur la machine hôte.

- **Moteur d'exécution & Langage :**
  - **Elixir :** v1.17+ (Typage dynamique fort, concurrence par processus légers, immuabilité)
  - **Erlang/OTP :** 26+ (BEAM Virtual Machine, supervision trees, isolation de fautes)
- **Framework Web & Temps Réel :**
  - **Phoenix Framework :** v1.8.15
  - **Phoenix LiveView :** v1.2.0 (Composants côté serveur, DOM patching chirurgical via WebSocket)
  - **Phoenix PubSub :** v2.1+ (Bus de messages distribué in-memory natif BEAM sans dépendance externe)
- **Persistance & Base de Données :**
  - **SGBD :** PostgreSQL 16 (image officielle `postgres:16-alpine`)
  - **ORM / Query Builder :** Ecto SQL v3.13 (`Ecto.Schema`, `Ecto.Changeset`, `Ecto.Repo`)
- **Frontend & Interface Graphique :**
  - **Moteur de template :** HEEx (HTML + Embedded Elixir, validation syntaxique à la compilation)
  - **CSS Framework :** Tailwind CSS + DaisyUI (Composants UI prêts à l'emploi)
- **Conteneurisation & Outils Intégrés :**
  - **Docker Compose :** v2 (orchestration des 2 conteneurs `web` et `db` avec volume persistant)
  - **Phoenix LiveDashboard :** Intégré nativement sur `http://localhost:4000/dev/dashboard`
  - **Swoosh Mailbox Preview :** Intégré sur `http://localhost:4000/dev/mailbox`

---

## 4. Les Étapes Détaillées du TP (Guide Pas-à-Pas)

### Étape 0 : Fork, Clone et Lancement Docker
```bash
# 1. Démarrer les services en arrière-plan
docker compose up -d

# 2. Exécuter la création de la base, migrations et injection du dataset
docker compose exec web mix ecto.setup

# 3. Vérifier le bon fonctionnement
# Web           : http://localhost:4000
# Compte admin  : admin@exemple.com / Mot de passe : admin123
# Dashboard     : http://localhost:4000/dev/dashboard
```

### Étape 1 : Exploration & Requêtage BDD (Ecto)
- **Objectif :** Comprendre l'architecture de données existante sans rien recréer.
- **Fichiers cibles :** `lib/les_bons_comptes/expenses/expense.ex` et `lib/les_bons_comptes/expenses.ex`.
- **Travail demandé :**
  1. Inspecter la fonction `list_expenses_for_wallet(wallet_id)` qui utilise Ecto.
  2. Charger cette liste dans le montage LiveView (`mount/3` de `lib/les_bons_comptes_web/live/wallet_live/show.ex`) via `assign(socket, :expenses, expenses)`.
  3. Effectuer le rendu dans le template HEEx (`show.html.heex`) via une boucle `<:col>` ou `<tr :for={exp <- @expenses}>`.

### Étape 2 : Implémentation du Formulaire d'Ajout Réactif
- **Objectif :** Créer un formulaire d'ajout de dépense avec validation en temps réel à la frappe.
- **Travail demandé :**
  1. Instancier un `Changeset` vierge dans le socket : `assign(socket, :form, to_form(Expenses.change_expense(%Expense{})))`.
  2. Ajouter le formulaire HEEx avec les directives `phx-change="validate"` et `phx-submit="save_expense"`.
  3. Gérer l'événement `handle_event("validate", %{"expense" => params}, socket)` pour afficher les erreurs à la volée.
  4. Gérer l'événement `handle_event("save_expense", %{"expense" => params}, socket)` pour insérer la dépense en base via `Expenses.create_expense/2`.

### Étape 3 : Synchronisation Collective Temps Réel (PubSub)
- **Objectif :** Rendre l'ajout visible instantanément chez tous les participants connectés sans recharger.
- **Travail demandé :**
  1. Lors de l'ouverture du socket (`mount/3`), s'abonner au topic si le client est connecté :
     ```elixir
     if connected?(socket), do: Phoenix.PubSub.subscribe(LesBonsComptes.PubSub, "wallet:#{wallet_id}")
     ```
  2. Dès qu'une dépense est insérée avec succès, diffuser le message à tous les abonnés :
     ```elixir
     Phoenix.PubSub.broadcast(LesBonsComptes.PubSub, "wallet:#{wallet_id}", {:expense_created, new_expense})
     ```
  3. Implémenter le callback `handle_info/2` pour réceptionner l'événement et mettre à jour la liste des dépenses :
     ```elixir
     def handle_info({:expense_created, expense}, socket) do
       {:noreply, update(socket, :expenses, fn list -> [expense | list] end)}
     end
     ```

### Étape 4 : Test Multi-Utilisateurs & Validation
- **Objectif :** Valider la robustesse et la synchronisation.
- **Protocole :**
  1. Ouvrir deux fenêtres de navigation côte-à-côte (ex: Chrome normal + Chrome navigation privée avec 2 comptes différents).
  2. Renseigner et soumettre une dépense sur l'écran A.
  3. Observer l'apparition instantanée de la nouvelle ligne et le recalcul automatique des soldes sur l'écran B sans interaction.

---

## 5. Points Techniques Clés

### 1. Ecto : Séparation Explicite des Responsabilités
- **`Schema` (`schema "expenses"`) :** Modélise la structure de la table SQL et ses associations (`belongs_to`, `has_many`).
- **`Changeset` (`cast/3`, `validate_required/2`) :** Pipeline de validation purement fonctionnelle et sécurisée avant toute écriture.
- **`Repo` (`Repo.all`, `Repo.insert`) :** Seul point de contact physique avec PostgreSQL.

### 2. Le Cycle de Vie Phoenix LiveView
- **Double rendu initial :**
  1. Rendu HTTP statique (SSR immédiat pour le SEO et le premier affichage `< 50 ms`).
  2. Établissement du canal persistant WebSocket (`connected?(socket) == true`).
- **Stateful Server Process :** Chaque utilisateur connecté maintient un processus BEAM dédié et isolé côté serveur qui conserve son `socket.assigns`.

### 3. PubSub In-Memory BEAM (Zéro Broker Externe)
- Contrairement à d'autres écosystèmes nécessitant Redis ou RabbitMQ pour relayer les WebSockets, Phoenix intègre son propre bus PubSub distribué directement dans la mémoire de la machine virtuelle BEAM.
- Distribution automatique en cluster sans changer une ligne de code applicatif.

### 4. Diffing Binaire & Patching DOM
- Le moteur HEEx sait exactement quelles parties du template sont statiques et quelles variables sont dynamiques.
- Lors d'une mutation, seuls les octets modifiés sont transmis sur le WebSocket, garantissant une empreinte réseau minimale (souvent < 150 octets par mutation).

### 5. Outillage Intégré pour le Développeur
- **LiveDashboard (`/dev/dashboard`) :** Permet d'observer en direct le garbage collector, la RAM par processus, les métriques I/O et les crashs de processus.
- **LiveReload :** Toute modification de code Elixir ou de template HEEx déclenche un rechargement à chaud instantané dans le navigateur sans perte d'état.

---

## 6. Spécification de la Slide 16 pour le Deck Engine

```markdown
<!-- SLIDE 16 : CADRAGE DE L'ATELIER PRATIQUE & TP (CLÔTURE) -->
- **Type de slide** : slide
- **Titre (title-slide)** : Atelier Pratique : Déployer et Étendre « Les Bons Comptes »
- **Sous-titre (subtitle-slide)** : 2 heures en binôme : BDD Ecto, saisie réactive et synchronisation PubSub
- **Mise en page** : grid-3
  - **Colonne 1 (Missions Ciblées)** : card
    - badge-solid : Missions Pédagogiques (2h)
    - Titre : Focus sur la Réactivité
    - Liste (icon-bullet) :
      - Base fournie clé en main : Dépôt GitHub prêt à forker avec auth et BDD préconfigurées.
      - Exploitation BDD (Ecto) : Requêter PostgreSQL et injecter les dépenses dans les templates HEEx.
      - Ajout de données en direct : Valider à la frappe via Changeset et persister en base.
      - Synchro collective PubSub : Diffuser l'ajout en direct sans rechargement de page.
  - **Colonne 2 (L'Environnement Technique)** : card-featured
    - badge-solid : Zéro Friction
    - Titre : Stack & Outils Intégrés
    - Liste (icon-bullet) :
      - Pile 100% Dockerisée : Phoenix 1.8 + PostgreSQL 16. Aucun runtime Elixir local requis.
      - Dataset « Think HUGE » : 130+ porte-monnaies et 440+ dépenses pré-générées pour les tests.
      - Phoenix LiveDashboard : Métriques machine et introspection des processus sur `/dev/dashboard`.
      - Identifiants prêts : admin@exemple.com / admin123.
  - **Colonne 3 (Procédure de Démarrage)** : card
    - badge-gray : Terminal Rapide
    - Titre : Fork & Boot en 3 Commandes
    - Code (terminal-box) :
      # 1. Forker sur GitHub puis cloner
      git clone git@github.com:VOTRE-PSEUDO/les_bons_comptes.git
      cd les_bons_comptes && docker compose up -d

      # 2. Initialiser la BDD PostgreSQL et les seeds
      docker compose exec web mix ecto.setup

      # 3. Ouvrir dans le navigateur :
      # Web app       : http://localhost:4000
      # LiveDashboard : http://localhost:4000/dev/dashboard
  - **Pied de slide** : banner
    - Consigne générale : Forkez le dépôt GitHub (IF-LGAM/les_bons_comptes) et travaillez en binôme. L'équipe passe dans les rangs pour vous accompagner.
```

---

## 7. Notes d'Orateur Minutées (5 minutes de Clôture)

> - **0:00 - 0:45 (Lancement & Cadrage) :** « Merci. Pour clore cette soutenance et passer de la théorie à la pratique, nous vous proposons un atelier de 2 heures en binôme autour de notre application « Les Bons Comptes ». »
> - **0:45 - 1:45 (Pas de code from scratch & Fork) :** « Rassurez-vous : nous ne vous demandons pas de réinventer la roue. Le projet est hébergé sur GitHub sous l'organisation `IF-LGAM`. La première consigne est simple : forkez le dépôt sur votre propre compte GitHub et clonez votre copie en local. »
> - **1:45 - 2:45 (Environnement Zéro Friction) :** « Côté environnement, nous avons éliminé toute friction : aucun besoin d'installer Elixir, Erlang ou PostgreSQL sur votre machine. Tout tourne dans deux conteneurs Docker Compose légers. Une commande `docker compose up -d`, un `mix ecto.setup` pour charger la base, et vous êtes prêts sur localhost:4000. »
> - **2:45 - 4:00 (Le Cœur Pédagogique du TP) :** « Vos missions se concentrent sur ce qui fait la force unique de Phoenix : d'abord requêter et afficher les données avec Ecto, ensuite ajouter un formulaire de saisie avec validation instantanée, et enfin brancher PubSub pour que la dépense créée sur votre machine apparaisse instantanément sur celle de votre binôme. »
> - **4:00 - 5:00 (Top Départ & Accompagnement) :** « La base de données embarque déjà plus de 130 porte-monnaies pour éprouver la scalabilité de l'application. Les dépôts sont ouverts, les commandes sont affichées à l'écran. Bon TP à tous, nous restons disponibles dans les rangs pour vous guider ! »
