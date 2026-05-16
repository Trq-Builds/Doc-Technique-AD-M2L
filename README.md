#  `  🔻  `︲Doc-Technique-AD-M2L

<p align="center">
  <img src="https://img.shields.io/badge/Context-Ateliers_Professionnels-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Formation-SISR-28A745?style=for-the-badge">
  <img src="https://img.shields.io/badge/Written_in-Markdown-2B7489?logo=markdown&style=for-the-badge">
  <img src="https://img.shields.io/badge/Made%20with-Mermaid-FF3670?logo=mermaid&style=for-the-badge">
</p>

---

## ` ❔ `︲Contexte : 

Le projet s'inscrit dans le cadre des **Ateliers Professionnels (AP)** de la formation **SISR**. L'objectif est de concevoir et de déployer l'intégralité de l'infrastructure réseau de la **Maison des Ligues de Lorraine (M2L)**. Ce montage servira de support technique pour l'examen final.

---

```mermaid
graph LR
    %% Définition du WAN sans subgraph
    WAN["WAN<br/>172.16.0.0/16"]

    WAN -- "DHCP <--> Port 1 (out)" --> FW[("Stormshield")]

    subgraph Management
    FW -- "Port 2 <--> Réseau" --> ADMIN["Admin<br/>172.30.0.0"]
    end

    subgraph LAME[Lame Serveur]
    NIC_DMZ["Carte réseau<br/>Haut à Droite (DMZ)"]
    NIC_LAN["Carte réseau<br/>Bas à Droite (LAN)"]
    
    APACHE["Serveur Apache<br/>192.168.2.1"]
    
    AD["Active Directory<br/>192.168.0.1"]
    GLPI["GLPI<br/>192.168.0.2"]
    FOG["FOG Server<br/>192.168.0.3"]
    end

    subgraph DMZ_Zone[Zone DMZ]
    FW -- "Port 3 <--> 192.168.2.0/24" --> NIC_DMZ
    NIC_DMZ --- APACHE
    end

    FW -- "Port 4 <--> Port 0/0/0<br/>Réseau: 172.19.0.2/16" --> R1(("Routeur Cisco<br/>.1"))
    
    R1 -- "Port 0/0/1 <--> Port Fa1/0/22<br/>VLAN 5<br/>" --> SW["Switch L3<br/>.254"]

    subgraph LAN_Segmentation[Segmentation LAN & Affectation des Ports]
    direction TB
    SW --- V1["VLAN 1<br/>192.168.1.0/24"]
    SW --- V2["VLAN 2<br/>10.0.0.0/8"]
    SW --- V3["VLAN 3<br/>172.18.0.0/16"]
    SW --- V4["VLAN 4 (LAN)<br/>192.168.0.0/24"]
    end

    V4 --- NIC_LAN
    NIC_LAN --- AD
    NIC_LAN --- GLPI
    NIC_LAN --- FOG

    %% Styles
    style WAN fill:#f9f,stroke:#333,stroke-width:2px
    style FW fill:#f66,stroke:#333,stroke-width:2px
    style R1 fill:#69f,stroke:#333,stroke-width:2px
    style SW fill:#9f9,stroke:#333,stroke-width:2px
    style V4 fill:#dfd,stroke:#333
    style ADMIN fill:#eee,stroke:#333,stroke-dasharray: 5 5
    style LAME fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    style APACHE fill:#fff,stroke:#333
    style AD fill:#fff,stroke:#333
    style GLPI fill:#fff,stroke:#333
    style FOG fill:#fff,stroke:#333
    
```

---

## 1. Résumé de l'infrastructure

| Paramètre | Valeur |
|---|---|
| Projet | M2L — Projet 2 — Active Directory |
| Domaine | `MA-SOC` (inféré des captures : `MA-SOC\Administrateurs`) |
| Rôle du serveur | Contrôleur de domaine + Serveur de fichiers + Serveur d'impression |
| Racine des données | `D:\M2L` (fallback : `C:\M2L`) |
| Nombre d'utilisateurs | 8 (organigramme de référence) |
| Nombre de groupes | 6 minimum (périmètre comptabilité seul) |
| Méthode de logon | Scripts `.bat` individuels déposés dans `SYSVOL\scripts` |
| Déploiement imprimantes | Script `.vbs` via GPO de type **User** |

### Contexte fonctionnel

Le projet consiste à configurer un contrôleur de domaine Active Directory pour une entreprise fictive organisée en deux services (Comptabilité et Informatique), avec un Directeur Général en tête. La configuration couvre :

- La création des comptes utilisateurs et des groupes de sécurité.
- La mise en place d'une arborescence de dossiers sous `D:\M2L`.
- L'application de permissions NTFS basées sur des groupes.
- La configuration de partages SMB.
- L'automatisation du montage des lecteurs réseau à l'ouverture de session.
- Le déploiement d'imprimantes réseau via GPO pour le service Comptabilité.

---

## 2. Structure organisationnelle

```
Directeur Général
M. Martin
│
├── Service Comptabilité
│   Responsable : Mme Dupont
│   │
│   ├── Mme Lucas          (employée)
│   ├── M. Machin          (employé)
│   └── M. Albert          (apprenti — droits restreints sur certains dossiers)
│
└── Service Informatique
    Responsable : M. Durand
    │
    ├── M. Georges         (employé)
    ├── Mme Annie          (employée)
    └── M. Struc           (employé)
```

### Règles de gestion associées à l'organigramme

| Règle | Description |
|---|---|
| RG-01 | Chaque utilisateur dispose d'un espace personnel privé. Lui seul peut lire et écrire dedans. |
| RG-02 | Le Directeur Général dispose d'un espace d'information descendante vers les chefs de service (lecture seule pour ces derniers). |
| RG-03 | Chaque responsable de service dispose d'un espace pour diffuser des consignes à ses employés (lecture seule pour les employés). |
| RG-04 | Les employés de chaque service disposent d'un dossier commun d'échange (modification pour tous les membres du service). |
| RG-05 | Un dossier transversal (ex : CE) permet l'échange entre tous les niveaux hiérarchiques. |
| RG-06 | Chaque chef de service peut accéder en lecture ET en écriture aux espaces d'échange de ses subordonnés. |
| RG-07 | M. Albert (apprenti Compta) n'a pas accès aux dossiers confidentiels, contrairement aux employés titulaires. |

---

## 3. Tableau des utilisateurs et groupes

### 3.1 Liste des comptes utilisateurs

| Compte | Nom complet | Poste | Service |
|---|---|---|---|
| `martin` | M. Martin | Directeur Général | Direction |
| `dupont` | Mme Dupont | Responsable | Comptabilité |
| `lucas` | Mme Lucas | Employée | Comptabilité |
| `machin` | M. Machin | Employé | Comptabilité |
| `albert` | M. Albert | Apprenti | Comptabilité |
| `durand` | M. Durand | Responsable | Informatique |
| `georges` | M. Georges | Employé | Informatique |
| `annie` | Mme Annie | Employée | Informatique |
| `struc` | M. Struc | Employé | Informatique |

### 3.2 Convention de nommage des groupes

Format retenu : `gr-<service>-<rôle>`

- Pas d'espace, pas d'accent, pas de majuscule.
- Séparateurs autorisés : `-` et `_`.
- Le nom doit être auto-descriptif (lisible sans documentation annexe).

### 3.3 Liste des groupes et membres

| Groupe | Membres | Rôle fonctionnel |
|---|---|---|
| `gr-compta-chef` | Mme Dupont | Responsable de la Comptabilité |
| `gr-compta-employes-confidentiels` | Mme Lucas, M. Machin | Employés titulaires Compta (accès confidentiel) |
| `gr-compta-employes-apprentis` | M. Albert | Apprentis Compta (accès restreint) |
| `gr-compta-employes-tous` | *(contient les deux groupes ci-dessous)* | Tous les employés Compta, apprentis compris |
| `gr-info-chef` | M. Durand | Responsable Informatique |
| `gr-info-employes` | M. Georges, Mme Annie, M. Struc | Employés Informatique |
| `gr-dg` | M. Martin | Directeur Général |

### 3.4 Imbrication de groupes (Group Nesting)

```
gr-compta-employes-tous
├── gr-compta-employes-confidentiels   → Mme Lucas, M. Machin
└── gr-compta-employes-apprentis       → M. Albert
```

**Avantage opérationnel** : l'ajout d'un nouvel apprenti se limite à l'insérer dans `gr-compta-employes-apprentis`. Les ACL NTFS pointant sur `gr-compta-employes-tous` propagent automatiquement les droits, sans aucune modification des permissions.

> **Règle absolue** : même si un groupe ne contient qu'un seul utilisateur, le groupe doit être créé. On ne pose jamais d'ACL directement sur un utilisateur, sauf pour son dossier personnel.

---

## 4. Arborescence des dossiers sous `D:\M2L`

```
D:\M2L\
│
├── Perso\
│   ├── Martin\
│   ├── Dupont\
│   ├── Lucas\
│   ├── Machin\
│   ├── Albert\
│   ├── Durand\
│   ├── Georges\
│   ├── Annie\
│   └── Struc\
│
├── Commun\
│   ├── MartinNotes\          ← DG → Chefs de service (lecture seule pour destinataires)
│   └── respEchange\          ← Échange entre responsables de service
│
├── Compta\
│   ├── respCompta\           ← Responsable Compta → Employés Compta (lecture seule)
│   ├── partage-compta-confidentiel\   ← Employés titulaires uniquement (pas apprentis)
│   └── partage-compta-employes\       ← Tous les employés Compta (apprentis compris)
│
├── Informatique\
│   ├── respInfo\             ← Responsable Info → Employés Info (lecture seule)
│   └── InfoCommun\           ← Tous les employés Info (modification)
│
└── CE\                       ← Dossier transversal tous niveaux hiérarchiques
```

### Règles de nommage des dossiers

- Interdits : espaces, lettres accentuées (é, è, ê, à, ù, ç...).
- Autorisés : lettres non accentuées, chiffres, `-`, `_`.
- Objectif : un collègue ou remplaçant doit comprendre l'utilité d'un dossier uniquement en lisant son nom.

---

## 5. Sécurité et permissions NTFS

### 5.1 Configuration initiale de la racine `D:\M2L`

| Principal | Permission | Note |
|---|---|---|
| `Administrateurs du domaine` | Contrôle total | Conservé |
| `SYSTEM` | Contrôle total | Conservé |
| Héritage depuis `D:\` | — | **Supprimé** (rupture d'héritage) |

> Toute permission héritée du disque `D:\` est supprimée. Seuls les deux principals ci-dessus conservent un accès à la racine.

### 5.2 Règles de pose des ACL NTFS

| Règle | Détail |
|---|---|
| Uniquement `Autoriser` | La case `Refuser` ne doit **jamais** être cochée |
| Interdire = absence | Ne pas faire apparaître un groupe dans les ACL suffit à lui interdire l'accès |
| Groupes uniquement | Les ACL ne doivent porter que sur des groupes, jamais sur des utilisateurs individuels |
| Exception dossier perso | Le dossier personnel d'un utilisateur peut avoir une ACL directe sur cet utilisateur |
| Héritage | À rompre dossier par dossier dès que les permissions doivent diverger du dossier parent |

### 5.3 Matrice complète des droits d'accès

| Dossier | Groupe | Lecture | Modification | Contrôle total |
|---|---|:---:|:---:|:---:|
| `D:\M2L` | `Administrateurs` | ✓ | ✓ | ✓ |
| `D:\M2L` | `SYSTEM` | ✓ | ✓ | ✓ |
| `Perso\<utilisateur>` | `<utilisateur>` *(direct)* | ✓ | ✓ | |
| `Commun\MartinNotes` | `gr-dg` | ✓ | ✓ | |
| `Commun\MartinNotes` | `gr-compta-chef` | ✓ | | |
| `Commun\MartinNotes` | `gr-info-chef` | ✓ | | |
| `Commun\respEchange` | `gr-compta-chef` | ✓ | ✓ | |
| `Commun\respEchange` | `gr-info-chef` | ✓ | ✓ | |
| `Compta\respCompta` | `gr-compta-chef` | ✓ | ✓ | |
| `Compta\respCompta` | `gr-compta-employes-tous` | ✓ | | |
| `Compta\partage-compta-confidentiel` | `gr-compta-chef` | ✓ | | |
| `Compta\partage-compta-confidentiel` | `gr-compta-employes-confidentiels` | ✓ | ✓ | |
| `Compta\partage-compta-employes` | `gr-compta-chef` | ✓ | | |
| `Compta\partage-compta-employes` | `gr-compta-employes-tous` | ✓ | ✓ | |
| `Informatique\respInfo` | `gr-info-chef` | ✓ | ✓ | |
| `Informatique\respInfo` | `gr-info-employes` | ✓ | | |
| `Informatique\InfoCommun` | `gr-info-chef` | ✓ | ✓ | |
| `Informatique\InfoCommun` | `gr-info-employes` | ✓ | ✓ | |
| `CE` | `gr-dg` | ✓ | ✓ | |
| `CE` | `gr-compta-chef` | ✓ | ✓ | |
| `CE` | `gr-info-chef` | ✓ | ✓ | |
| `CE` | `gr-compta-employes-tous` | ✓ | ✓ | |
| `CE` | `gr-info-employes` | ✓ | ✓ | |

> **Lecture du tableau** : une case vide signifie que le droit n'est pas accordé — il n'y a pas de `Refuser`, le groupe n'apparaît simplement pas dans les ACL de ce dossier.

---

## 6. Partages réseau (SMB)

### 6.1 Principe

Les partages permettent à chaque utilisateur d'accéder aux dossiers depuis son Explorateur Windows sans connaître le chemin physique du serveur.

### 6.2 Méthode de définition des partages

Pour chaque utilisateur de l'organigramme :
1. Identifier tous les dossiers dont il a besoin au quotidien (selon les règles de gestion).
2. Partager uniquement ces dossiers.

### 6.3 Configuration des permissions de partage

| Paramètre | Valeur |
|---|---|
| Principal | `Tout le monde` |
| Permission de partage | `Contrôle total` |
| Contrôle effectif | Délégué entièrement aux **ACL NTFS** (étape 5) |

> Les permissions NTFS étant déjà restrictives, ouvrir le partage à `Tout le monde / Contrôle total` ne crée aucune faille. Le partage est une porte d'entrée ; les serrures sont les permissions NTFS.

### 6.4 Exemple de dossiers partagés pour Mme Dupont (Resp. Compta)

| Lettre réseau | Partage UNC | Dossier physique |
|---|---|---|
| `T:` | `\\serveur\dupont` | `D:\M2L\Perso\Dupont` |
| `P:` | `\\serveur\partage-compta-employes` | `D:\M2L\Compta\partage-compta-employes` |
| `R:` | `\\serveur\partage-compta-confidentiel` | `D:\M2L\Compta\partage-compta-confidentiel` |
| `S:` | `\\serveur\respCompta` | `D:\M2L\Compta\respCompta` |

> Les lettres de lecteur sont libres. Définir une convention interne et la documenter.

---

## 7. Scripts et GPO

### 7.1 Scripts de logon — Lecteurs réseau automatiques

**Emplacement sur le serveur :**
```
C:\WINDOWS\SYSVOL\sysvol\<nom_domaine>\scripts\
```

**Un fichier `.bat` par utilisateur**, nommé avec le nom de l'utilisateur (ex : `Dupont.bat`).

**Structure du script :**

```bat
rem Efface les anciens lecteurs reseaux
net use * /delete /y

rem Connecte les nouveaux lecteurs reseaux
rem Adapter les lettres et les noms de partages a chaque utilisateur
net use T: \\serveur\dupont
net use P: \\serveur\partage-compta-employes

rem Ligne de debug - a commenter apres validation (remplacer "pause" par "rem pause")
pause
```

**Procédure de déploiement par utilisateur :**
1. Copier-coller le fichier `.bat` de référence.
2. Renommer le nouveau fichier au nom de l'utilisateur concerné.
3. Modifier les lignes `net use` pour refléter les partages de cet utilisateur.
4. Dans les propriétés du compte AD de l'utilisateur, onglet **Profil**, renseigner le chemin du script de connexion.
5. Ouvrir une session avec cet utilisateur sur un poste joint au domaine et vérifier le montage des lecteurs.
6. Si correct : remplacer `pause` par `rem pause`.

### 7.2 GPO — Déploiement d'imprimantes (service Comptabilité)

**Prérequis :**
- Deux imprimantes installées sur le contrôleur de domaine (port parallèle).
- Imprimantes partagées depuis le serveur sous les noms `hp-2812` et `canon-v8`.
- Nom du serveur d'impression : `serv-00`.

**Type de GPO :** Configuration utilisateur *(User Configuration)* — non Computer.

**Scope :** Appliqué uniquement aux utilisateurs du service Comptabilité (via filtrage sur OU ou groupe de sécurité).

**Script VBS utilisé :**

```vbscript
'----------------------------------------------------------
' Script "imp.vbs"
' Permet d'installer une imprimante automatiquement
' GPO de type user (et non pas ordinateur)
'----------------------------------------------------------

' Imprimantes a installer sur le poste client :
WshNetwork.AddWindowsPrinterConnection "\\serv-00\hp-2812"
WshNetwork.AddWindowsPrinterConnection "\\serv-00\canon-v8"

' Definit l'imprimante par defaut :
WshNetwork.SetDefaultPrinter "\\serv-00\canon-v8"
```

**Déclencheur :** Logon script (script exécuté à l'ouverture de session utilisateur).

---

## 8. Procédures de test

### 8.1 Validation des permissions NTFS et des partages

**Méthode :** Pour chaque utilisateur de l'organigramme, dans l'ordre :

```
1. Sur un poste intégré au domaine, ouvrir une session avec l'utilisateur à tester.
2. Ouvrir l'Explorateur Windows.
3. Dans la barre d'adresse, saisir : \\<adresse_ip_du_serveur>
   → Tous les dossiers partagés du serveur doivent être visibles.
4. Pour chaque dossier ACCESSIBLE à cet utilisateur :
   a. Cliquer sur le dossier → vérifier que l'accès est autorisé.
   b. Si droit = LECTURE :
      → Tenter de créer un fichier texte ou un sous-dossier.
      → Résultat attendu : REFUS (message d'erreur Windows).
   c. Si droit = MODIFICATION :
      → Tenter de créer un fichier texte ou un sous-dossier.
      → Résultat attendu : SUCCÈS (le fichier ou dossier est créé).
5. Pour chaque dossier INTERDIT à cet utilisateur :
   → Cliquer sur le dossier.
   → Résultat attendu : accès refusé.
6. Fermer la session.
7. Passer à l'utilisateur suivant.
```

### 8.2 Validation des lecteurs réseau automatiques

```
1. Ouvrir une session avec l'utilisateur concerné.
2. Vérifier dans l'Explorateur Windows que les lettres réseau définies
   dans le script .bat sont bien montées (ex : T:, P:, etc.).
3. Vérifier que chaque lecteur pointe bien sur le bon dossier partagé.
4. Si tout est correct : éditer le script .bat et remplacer "pause" par "rem pause".
```

### 8.3 Validation des imprimantes réseau (Comptabilité)

```
1. Ouvrir une session avec un utilisateur du service Comptabilité.
2. Vérifier dans Panneau de configuration > Périphériques et imprimantes
   que hp-2812 et canon-v8 sont bien installées.
3. Vérifier que canon-v8 est définie comme imprimante par défaut.
4. Ouvrir une session avec un utilisateur hors Comptabilité
   → les imprimantes ne doivent PAS être présentes.
```

---

## 9. Bonnes pratiques et points de vigilance

| Thème | Bonne pratique |
|---|---|
| Départ d'un employé | Ne pas supprimer le compte AD — le **désactiver** uniquement. |
| Arrivée d'un remplaçant | Identifier tous les groupes de l'ancien titulaire → mettre le remplaçant dans les mêmes groupes. |
| Nouvel apprenti | Créer le compte → l'insérer dans `gr-compta-employes-apprentis` uniquement. Les droits s'appliquent automatiquement. |
| Ajout de droits | Toujours passer par un groupe, jamais en ajoutant un utilisateur directement sur une ACL. |
| Héritage NTFS | Vérifier systématiquement les héritages sur les sous-dossiers sensibles après leur création. |
| Nommage | Groupes et dossiers : pas d'espace, pas d'accent, noms auto-descriptifs. |
| Scripts `.bat` | Tester avec `pause` actif avant de le commenter. Valider dossier par dossier. |
| `Refuser` | Ne jamais cocher cette case. L'absence du groupe dans les ACL est suffisante pour interdire l'accès. |

---
