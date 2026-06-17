
# Chapitre 3 — Conception du Système Mini-ERP 2NGE

---

## 3.1 Introduction

Ce chapitre présente la conception détaillée du système Mini-ERP développé pour l'entreprise 2NGE inc., spécialisée en électricité industrielle et automatisation à Drummondville (Québec). L'objectif de ce chapitre est de décrire l'architecture logicielle retenue, d'exposer la structure statique du système à travers un diagramme de classes global, puis d'illustrer le comportement dynamique du système au moyen de diagrammes de séquence, d'activité et d'états-transitions.

Le Mini-ERP 2NGE est une application web full-stack couvrant l'ensemble du cycle opérationnel de l'entreprise : gestion des clients, des projets, des soumissions techniques, des ordres de fabrication (OF), du stock, des employés, des fournisseurs, de la facturation et de la génération automatisée de documents officiels (Word, Excel, PDF).

La conception s'appuie sur une architecture **client-serveur à trois couches** (présentation, application, données), en respectant les principes de séparation des responsabilités, de modularité et de traçabilité des opérations.

---

## 3.2 Architecture du Système

### 3.2.1 Diagramme d'Architecture Globale

```mermaid
graph TB
    subgraph CLIENT["🖥️  Couche Présentation — Frontend"]
        direction TB
        VUE["Vue.js 3 &amp; Vite &amp; Vue Router<br/>SPA — 18 modules fonctionnels<br/>Dashboard · Clients · Projets · Soumissions<br/>OF · Stock · Employés · Scan QR · Comptabilité · IA"]
        AXIOS["Axios — Client HTTP<br/>Intercepteur JWT Bearer Token"]
    end

    subgraph BACKEND["⚙️  Couche Application — Backend FastAPI"]
        direction TB
        AUTH_MOD["auth.py<br/>JWT HS256 · PBKDF2 · RBAC<br/>4 rôles : admin / gestionnaire / comptable / employé"]
        API["main.py — Routeur REST<br/>/clients · /projets · /soumissions · /factures<br/>/ordres-fabrication · /stock · /employes<br/>/fournisseurs · /bons-commande · /bons-livraison"]
        GEN_DOC["Services Génération Documents<br/>generer_soumission.py · pdf_templates_2nge.py<br/>_remplir_word_direct · openpyxl · ReportLab"]
        IA["rag_2nge.py<br/>Assistant IA — RAG &amp; Ollama<br/>Base vectorielle ChromaDB"]
    end

    subgraph DATA["🗄️  Couche Données"]
        ORM["SQLAlchemy ORM<br/>models.py · schemas.py (Pydantic)"]
        DB[("SQLite<br/>mini_erp.db<br/>17 tables relationnelles")]
    end

    subgraph DOCS["📄  Sortie Documents"]
        WORD["Soumission Technique<br/>.docx — python-docx"]
        EXCEL["Chiffrage<br/>.xlsx — openpyxl"]
        PDF["PDF final<br/>ReportLab / LibreOffice"]
    end

    VUE <--> AXIOS
    AXIOS -- "HTTPS REST · JSON<br/>Authorization: Bearer &lt;JWT&gt;" --> API
    API --> AUTH_MOD
    API --> GEN_DOC
    API --> IA
    API --> ORM
    ORM <--> DB
    GEN_DOC --> WORD
    GEN_DOC --> EXCEL
    GEN_DOC --> PDF
```

### 3.2.2 Description de l'Architecture

Le système repose sur une **architecture à trois couches** strictement découplées :

**Couche Présentation (Frontend)**
Le frontend est une *Single Page Application* (SPA) développée avec **Vue.js 3** et compilée par **Vite**. La navigation entre les dix-huit modules fonctionnels est gérée par **Vue Router**. La communication avec le backend s'effectue exclusivement via **Axios**, configuré avec un intercepteur qui injecte automatiquement le jeton JWT dans l'entête `Authorization: Bearer` de chaque requête.

**Couche Application (Backend)**
Le backend est un serveur **FastAPI** (Python 3.x) exposant une API REST au format JSON. Il se décompose en quatre sous-systèmes :
- **Authentification et autorisation** (`auth.py`) : gestion des utilisateurs, hachage PBKDF2, émission et vérification de jetons JWT HS256, contrôle d'accès basé sur les rôles (RBAC) avec quatre niveaux : *admin*, *gestionnaire*, *comptable*, *employé*.
- **Routeur métier** (`main.py`) : point d'entrée de toutes les routes REST ; chaque module fonctionnel correspond à un ensemble de routes CRUD enrichies de logique métier (calcul automatique des totaux, gestion des statuts, génération des numéros de référence).
- **Services de génération documentaire** : moteur de production de documents officiels en Word (`.docx` via `python-docx`), Excel (`.xlsx` via `openpyxl`) et PDF (via `ReportLab` ou conversion LibreOffice).
- **Assistant IA** (`rag_2nge.py`) : module de génération augmentée par récupération (RAG) utilisant une base vectorielle **ChromaDB** et le modèle de langage **Ollama** pour répondre aux requêtes internes en langage naturel.

**Couche Données**
La persistance est assurée par **SQLite** via l'ORM **SQLAlchemy**. Les schémas de validation des données entrantes sont définis avec **Pydantic** (`schemas.py`). La base de données comprend dix-sept tables relationnelles couvrant l'ensemble des entités métier.

---

## 3.3 Vue Statique du Système — Diagramme de Classes Global

### 3.3.1 Diagramme de Classes

```mermaid
classDiagram
    direction TB

    class User {
        +int id
        +String username
        +String password
        +String role
        +int employe_id
        +bool actif
        +DateTime created_at
    }

    class Client {
        +int id
        +String code_client
        +String nom
        +String email
        +String telephone
        +String statut
        +String type_client
        +float limite_credit
        +String devise
        +DateTime date_creation
    }

    class Produit {
        +int id
        +String reference
        +String nom
        +int quantite_stock
        +int seuil_alerte
        +float prix_unitaire
        +String categorie
    }

    class MouvementStock {
        +int id
        +int produit_id
        +String type_mouvement
        +int quantite
        +String motif
        +DateTime date_mouvement
    }

    class Soumission {
        +int id
        +int client_id
        +int projet_id
        +String nom_projet
        +String statut
        +float montant_total
        +String revision
        +String type_proposition
        +String contacts
        +String demande_client
        +String livrables
        +String exclusions
        +DateTime date_creation
    }

    class SoumissionPiece {
        +int id
        +int soumission_id
        +String reference
        +String designation
        +float quantite_requise
        +float prix_unitaire
    }

    class Facture {
        +int id
        +int client_id
        +int soumission_id
        +String statut
        +float montant_total
        +String lignes
        +String fichier_pdf
        +DateTime date_creation
    }

    class Projet {
        +int id
        +String code_projet
        +int client_id
        +String nom_projet
        +String description
        +String statut
        +DateTime date_creation
    }

    class SousProjet {
        +int id
        +int projet_id
        +String nom
        +String statut
        +DateTime date_creation
    }

    class PieceProjet {
        +int id
        +int projet_id
        +int sous_projet_id
        +String reference
        +String designation
        +int quantite_requise
    }

    class OrdreFabrication {
        +int id
        +int projet_id
        +int sous_projet_id
        +String numero_of
        +String statut
        +DateTime date_creation
    }

    class PhaseOF {
        +int id
        +int of_id
        +String nom_phase
        +float heures_estimees
        +float taux_horaire
    }

    class Employe {
        +int id
        +String nom
        +String email
        +String poste
        +String role
        +String qr_code
    }

    class ScanPhase {
        +int id
        +int phase_id
        +int employe_id
        +String assembleur
        +DateTime heure_debut
        +DateTime heure_fin
        +float duree_minutes
    }

    class Fournisseur {
        +int id
        +String nom
        +String email
        +String telephone
        +String adresse
    }

    class BonCommande {
        +int id
        +int projet_id
        +int fournisseur_id
        +String statut
        +float montant_total
        +String lignes
        +String fichier_pdf
    }

    class BonLivraison {
        +int id
        +int projet_id
        +String statut
        +String lignes
        +String fichier_pdf
        +DateTime date_creation
    }

    %% Relations
    Client "1" --> "0..*" Soumission : passe
    Client "1" --> "0..*" Projet : commande
    Client "1" --> "0..*" Facture : reçoit

    Soumission "1" --> "0..*" SoumissionPiece : contient
    Soumission "0..1" --> "0..1" Projet : génère
    Soumission "0..1" --> "0..1" Facture : facturée via

    Projet "1" --> "0..*" SousProjet : décompose
    Projet "1" --> "0..*" PieceProjet : nécessite
    Projet "1" --> "0..*" OrdreFabrication : lance
    Projet "1" --> "0..*" BonCommande : génère
    Projet "1" --> "0..*" BonLivraison : reçoit

    SousProjet "1" --> "0..*" PieceProjet : détaille
    SousProjet "1" --> "0..*" OrdreFabrication : associé à

    OrdreFabrication "1" --> "0..*" PhaseOF : composé de
    PhaseOF "1" --> "0..*" ScanPhase : pointée par

    Employe "1" --> "0..*" ScanPhase : effectue
    User "0..1" --> "0..1" Employe : représente

    Fournisseur "1" --> "0..*" BonCommande : fournit
    Produit "1" --> "0..*" MouvementStock : subit
```

### 3.3.2 Description du Diagramme de Classes

Le diagramme de classes révèle une architecture de données organisée autour de **cinq domaines fonctionnels cohérents** :

**1. Domaine Commercial** — `Client`, `Soumission`, `SoumissionPiece`, `Facture`
Un client peut faire l'objet de plusieurs soumissions. Chaque soumission est composée de lignes de chiffrage (`SoumissionPiece`) et peut être transformée en facture. La soumission passe par des révisions successives (champ `revision`) avant acceptation.

**2. Domaine Gestion de Projet** — `Projet`, `SousProjet`, `PieceProjet`
Un projet est initié à partir d'une soumission acceptée. Il se décompose en sous-projets permettant une organisation hiérarchique des tâches. Chaque sous-projet est associé à une nomenclature de pièces (`PieceProjet`) constituant la liste des matériaux requis (BOM — *Bill of Materials*).

**3. Domaine Fabrication** — `OrdreFabrication`, `PhaseOF`, `ScanPhase`, `Employe`
L'ordre de fabrication (OF) pilote l'exécution physique du projet. Il est subdivisé en phases de travail (`PhaseOF`), chacune estimée en heures et valorisée à un taux horaire. Les employés pointent leurs interventions via un scan QR Code, créant un enregistrement `ScanPhase` horodaté permettant le suivi en temps réel.

**4. Domaine Approvisionnement** — `Fournisseur`, `BonCommande`, `BonLivraison`
Les achats de matériaux sont formalisés par des bons de commande émis vers les fournisseurs. La réception physique des articles est confirmée par un bon de livraison, clôturant le circuit d'approvisionnement.

**5. Domaine Stock** — `Produit`, `MouvementStock`
La gestion des stocks repose sur un suivi des mouvements d'entrée et de sortie associés à chaque produit. Un seuil d'alerte par produit déclenche une notification visuelle dans l'interface lorsque le stock descend en dessous du niveau critique.

**Gestion des accès** — `User`
La classe `User` est liée optionnellement à `Employe`, permettant à un utilisateur ayant le rôle *employé* d'être associé à un profil physique avec QR Code personnel.

---

## 3.4 Vue Dynamique du Système — Diagrammes de Séquence

### 3.4.1 Séquence 1 — Authentification et Contrôle d'Accès RBAC

Ce diagramme illustre le processus de connexion d'un utilisateur et la protection des routes par le mécanisme RBAC (Role-Based Access Control).

```mermaid
sequenceDiagram
    actor Utilisateur
    participant Frontend as Vue.js (Frontend)
    participant API as FastAPI (Backend)
    participant Auth as auth.py
    participant DB as SQLite

    Utilisateur->>Frontend: Saisit login / mot de passe
    Frontend->>API: POST /auth/login {username, password}

    API->>Auth: verify_password(plain, hash)
    Auth->>DB: SELECT * FROM users WHERE username=?
    DB-->>Auth: Enregistrement User

    Auth-->>Auth: PBKDF2 hash compare

    alt Identifiants valides
        Auth->>Auth: create_token(user) -> JWT HS256
        Auth-->>API: {access_token, role, employe_id}
        API-->>Frontend: 200 OK {token, role}

        Frontend->>Frontend: Stockage token localStorage
        Frontend->>Frontend: Filtrage sidebar ROLE_ROUTES

        Frontend-->>Utilisateur: Accès dashboard

    else Identifiants invalides
        Auth-->>API: Exception 401
        API-->>Frontend: 401 Unauthorized
        Frontend-->>Utilisateur: Message d'erreur
    end

    Note over Frontend,API: Requête ultérieure sur route protégée

    Utilisateur->>Frontend: Accède au module /soumissions

    Frontend->>API: GET /soumissions
    Note right of Frontend: Authorization Bearer JWT

    API->>Auth: get_current_user(credentials)

    Auth->>Auth: jwt.decode(token)
    Auth->>DB: SELECT user by id

    alt Token valide et rôle autorisé
        Auth-->>API: User object
        API-->>Frontend: 200 OK {data}

    else Token expiré ou rôle insuffisant
        Auth-->>API: 401 ou 403
        API-->>Frontend: Erreur HTTP
        Frontend-->>Utilisateur: Redirection login ou refus
    end
```

**Description :** L'authentification s'effectue en deux temps. Lors de la connexion, le backend vérifie le mot de passe haché (PBKDF2-SHA256) et émet un jeton JWT signé avec l'algorithme HS256, valide 12 heures. Le rôle de l'utilisateur est encodé dans le payload du token. À chaque requête protégée, le middleware `get_current_user` décode le token, vérifie sa validité et instancie l'objet `User`. La dépendance `require_role()` ajoute un deuxième niveau de vérification pour les routes sensibles.

---

### 3.4.2 Séquence 2 — Génération de Soumission Technique (Word/PDF)

Ce diagramme modélise le processus complet de génération du document de soumission technique au format Word, depuis la requête frontend jusqu'à la production du fichier.

```mermaid
sequenceDiagram
    actor Admin
    participant FE as Vue.js (SoumissionsView)
    participant API as FastAPI (main.py)
    participant DB as SQLite
    participant Builder as _build_soumission_data()
    participant Generator as _remplir_word_direct()
    participant FS as Système de fichiers

    Admin->>FE: Clique "Générer soumission technique"
    FE->>API: POST /soumissions/{id}/generer-soumission-technique-pdf
    API->>DB: Suppression anciens fichiers générés

    API->>Builder: _build_soumission_data(soumission_id, db)
    Builder->>DB: SELECT soumission, client, lignes_chiffrage
    DB-->>Builder: Données brutes
    Builder-->>API: dict {soumission_id, client_nom, nom_projet,<br/>montant_total, lignes_chiffrage, contacts,<br/>demande_client, livrables, exclusions, ...}

    API->>Generator: _remplir_word_direct(data, out_dir)
    Generator->>FS: Document(Modele_soumission_template.docx)
    FS-->>Generator: Template Word chargé

    Note over Generator: Pass 1 — Cellules tableaux (en-tête)
    Generator->>Generator: iter_table_paras() → Soumission N°,<br/>Révision, Type proposition, Envoyée à,<br/>Montant total

    Note over Generator: Pass 2 — Paragraphes body (sections)
    Generator->>Generator: list(doc.paragraphs) → Titre projet,<br/>Demande client, Mandat, Livrables,<br/>Exclusions, Échéancier, Garantie, Normes

    Note over Generator: Pass 3 — Tableau des coûts
    Generator->>Generator: Détection table DESCRIPTION+HONORAIRE<br/>Mappage colonnes depuis en-tête<br/>Écriture lignes chiffrage + total

    Generator->>FS: doc.save(soumission_{id}.docx)
    FS-->>Generator: Fichier .docx écrit

    Generator-->>API: {docx: chemin, pdf: ""}
    API-->>FE: 200 OK {docx_url, soumission_id}
    FE-->>Admin: Téléchargement .docx déclenché
```

**Description :** La génération du document suit un pipeline en trois passes séquentielles sur le template Word. La première passe cible les cellules de tableaux de mise en page (en-tête du document) pour remplir les métadonnées de la soumission. La deuxième passe parcourt les paragraphes de corps pour injecter les sections techniques rédigées par l'administrateur. La troisième passe localise le tableau des coûts par détection dynamique de ses en-têtes, mappe les colonnes automatiquement et insère les lignes de chiffrage. Ce découplage entre le template `.docx` et la logique de remplissage permet de modifier la mise en page sans toucher au code.

---

### 3.4.3 Séquence 3 — Cycle OF : Pointage QR Code Employé

Ce diagramme présente le flux de pointage d'une phase de fabrication par un employé via son QR Code personnel, depuis le scan jusqu'au calcul de la durée.

```mermaid
sequenceDiagram
    actor Employe as Employé
    participant Mobile as Interface Scan (ScanView)
    participant API as FastAPI (main.py)
    participant DB as SQLite

    Note over Employe,Mobile: Phase non commencée
    Employe->>Mobile: Scanne son QR Code personnel
    Mobile->>API: POST /scan {qr_code, phase_id}
    API->>DB: SELECT employe WHERE qr_code=?
    DB-->>API: Employe {id, nom, poste}

    API->>DB: SELECT scan_phases WHERE phase_id=?<br/>AND heure_fin IS NULL
    DB-->>API: Résultat (scan en cours ou non)

    alt Aucun scan en cours pour cette phase
        Note over API: DÉBUT de pointage
        API->>DB: INSERT scan_phases {phase_id, employe_id,<br/>assembleur, heure_debut=NOW}
        DB-->>API: ScanPhase créé
        API-->>Mobile: {statut: "debut", message: "Pointage démarré"}
        Mobile-->>Employe: ✅ Affichage confirmation démarrage
    else Scan en cours (même employé)
        Note over API: FIN de pointage
        API->>DB: UPDATE scan_phases SET heure_fin=NOW<br/>WHERE id=scan_actif.id
        API->>API: duree = (heure_fin - heure_debut).minutes
        API->>DB: UPDATE scan_phases SET duree_minutes=duree
        DB-->>API: OK
        API-->>Mobile: {statut: "fin", duree_minutes: X}
        Mobile-->>Employe: ✅ Affichage durée travaillée
    end

    Note over API,DB: Calcul coût réel phase
    API->>DB: SELECT phases_of WHERE id=phase_id
    DB-->>API: PhaseOF {heures_estimees, taux_horaire}
    API->>API: cout_reel = (duree_minutes/60) × taux_horaire
```

**Description :** Le mécanisme de pointage est basé sur un principe de **bascule** (toggle) : un premier scan démarre le pointage (insertion d'un enregistrement avec `heure_debut`), un second scan du même employé sur la même phase clôture l'intervention (mise à jour avec `heure_fin` et calcul de la durée). Ce système permet un suivi granulaire du temps réel par phase d'OF, constituant la base du calcul des coûts de main-d'œuvre et de la comparaison avec les estimations initiales.

---

## 3.5 Diagramme d'Activité — Traitement Complet d'une Soumission

Ce diagramme d'activité décrit le flux de travail complet depuis la réception d'une demande client jusqu'à la facturation.

```mermaid
flowchart TD
    A([Début : Demande client reçue]) --> B[Création du client\ndans le système]
    B --> C[Création de la soumission\navec informations du projet]
    C --> D[Rédaction des sections techniques\nDemande · Mandat · Livrables · Exclusions]
    D --> E[Saisie des lignes de chiffrage\nDésignation · Quantité · Prix unitaire]
    E --> F[Génération automatique\ndu document Word .docx]
    F --> G{Révision\nnécessaire ?}
    G -- Oui --> H[Modification du contenu\net révision REV01, REV02...]
    H --> F
    G -- Non --> I[Envoi de la soumission\nau client]
    I --> J{Réponse\ndu client}
    J -- Refusée --> K[Statut : Refusée\nArchivage]
    J -- Acceptée --> L[Statut : Acceptée\nCréation du Projet]
    L --> M[Décomposition en Sous-Projets\net nomenclature de pièces BOM]
    M --> N[Émission Bons de Commande\nvers fournisseurs]
    N --> O[Création Ordres de Fabrication\navec phases estimées]
    O --> P[Exécution : Pointages QR\npar les employés]
    P --> Q{Toutes phases\nterminées ?}
    Q -- Non --> P
    Q -- Oui --> R[OF clôturé\nStatut : terminé]
    R --> S[Réception matériaux\nBon de Livraison]
    S --> T[Génération de la Facture\nclient]
    T --> U([Fin : Dossier clôturé])
    K --> U
```

**Description :** Le diagramme d'activité illustre la nature itérative du processus commercial et opérationnel. La boucle de révision de la soumission (`G → H → F`) reflète la réalité terrain où plusieurs versions (REV00, REV01…) sont échangées avant validation. Une fois acceptée, la soumission génère automatiquement un projet qui devient le pivot de toutes les opérations de fabrication, d'approvisionnement et de facturation. Les bons de commande et les ordres de fabrication peuvent se dérouler en parallèle.

---

## 3.6 Diagramme d'États-Transitions

### 3.6.1 Cycle de Vie d'une Soumission

```mermaid
stateDiagram-v2
    [*] --> brouillon : Création initiale

    brouillon --> envoyee : Envoi au client
    brouillon --> annulee : Annulation admin

    envoyee --> acceptee : Client accepte
    envoyee --> refusee : Client refuse
    envoyee --> brouillon : Demande de révision

    acceptee --> [*] : Projet créé et facture émise
    refusee --> [*] : Archivage
    annulee --> [*] : Suppression logique

    note right of brouillon
        Rédaction sections techniques
        Saisie lignes chiffrage
        Génération document Word
    end note

    note right of acceptee
        Création automatique du projet
        Déclenchement cycle OF
    end note
```

### 3.6.2 Cycle de Vie d'un Ordre de Fabrication (OF)

```mermaid
stateDiagram-v2
    [*] --> planifie : Création OF depuis projet

    planifie --> en_cours : Premier scan employé détecté

    en_cours --> en_cours : Pointages intermédiaires\n(scan début / fin par phase)

    en_cours --> termine : Toutes phases clôturées

    planifie --> annule : Annulation projet
    en_cours --> annule : Arrêt exceptionnel

    termine --> [*] : Clôture et archivage
    annule --> [*] : Archivage

    note right of planifie
        Phases estimées définies
        Taux horaires affectés
    end note

    note right of en_cours
        Suivi temps réel
        Durées calculées automatiquement
        Comparaison estimé / réel
    end note
```

**Description :** Deux machines à états régissent les entités les plus critiques du système. Pour la **soumission**, l'état `brouillon` est le seul état modifiable librement ; une fois envoyée, la soumission ne peut retourner à l'état brouillon que sur demande explicite (cas de révision). L'état `acceptée` est un état terminal positif déclenchant automatiquement la création du projet associé. Pour l'**ordre de fabrication**, la transition vers `en_cours` est déclenchée implicitement par le premier pointage QR d'un employé, sans intervention manuelle de l'administrateur, assurant une traçabilité continue sans friction opérationnelle.

---

## 3.7 Conclusion

Ce chapitre a présenté la conception complète du Mini-ERP 2NGE selon quatre perspectives complémentaires.

L'**architecture en trois couches** (Vue.js 3 / FastAPI / SQLite) assure une séparation nette des responsabilités et facilite la maintenance évolutive du système. Le choix de FastAPI garantit des performances élevées grâce à la gestion asynchrone des requêtes, tandis que SQLAlchemy offre une abstraction de la couche données indépendante du moteur de base de données.

Le **diagramme de classes global** expose un modèle de données cohérent articulé autour de cinq domaines fonctionnels (commercial, gestion de projet, fabrication, approvisionnement, stock), avec des relations claires et des cardinalités bien définies.

Les **diagrammes de séquence** illustrent les trois flux les plus critiques : la sécurisation des accès par JWT et RBAC, la chaîne de production documentaire en trois passes sur le template Word, et le mécanisme de pointage QR Code sans friction pour les employés.

Les **diagrammes d'activité et d'états-transitions** formalisent le cycle de vie des entités métier centrales — la soumission et l'ordre de fabrication — en mettant en évidence les points de décision et les transitions automatiques qui réduisent la charge cognitive des utilisateurs.

L'ensemble de ces choix de conception vise à répondre aux contraintes spécifiques d'une PME de taille moyenne : robustesse, facilité de déploiement, interface intuitive, et génération automatisée de documents conformes aux standards professionnels québécois.

Le chapitre suivant détaillera l'implémentation concrète de ces choix de conception, les défis techniques rencontrés et les solutions adoptées.
