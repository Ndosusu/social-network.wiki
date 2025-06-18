# 🌐 Cahier des charges – Réseau Social

---

## 📋 1. Présentation du projet

> **Objectif :** Création d'un réseau social avec fonctionnalités complètes d'interaction sociale

### 🎯 **Technologies principales**
- **Frontend :** JavaScript moderne (Next.js, Vue.js, Svelte)
- **Backend :** Go
- **Base de données :** SQLite
- **Déploiement :** Docker (2 conteneurs)

---

## ⚡ 2. Fonctionnalités principales

### 🔐 2.1. Authentification

#### ✅ **Création de compte**
| Champ | Type | Obligatoire |
|-------|------|-------------|
| 📧 Email | String | ✓ |
| 🔒 Mot de passe | String | ✓ |
| 👤 Prénom/Nom | String | ✓ |
| 📅 Date de naissance | Date | ✓ |
| 🖼️ Avatar | Image | ❌ |
| 🏷️ Pseudo | String | ❌ |
| 📝 À propos | Text | ❌ |

#### 🔑 **Session**
- ✅ Connexion/déconnexion via sessions et cookies
- ✅ Maintien automatique jusqu'à déconnexion manuelle

---

### 👥 2.2. Profils utilisateurs

#### 🎭 **Types de profils**
```
🌍 Public    ←→    🔒 Privé
```

#### 📊 **Contenu du profil**
- 📋 Informations personnelles (sauf mot de passe)
- 📝 Publications de l'utilisateur
- 👥 Abonnés et abonnements
- ⚡ Activité récente

---

### 🤝 2.3. Système d'abonnement


#### 📋 **Actions possibles**
- ➕ Envoyer demande de suivi (profils privés)
- ✅ Suivi automatique (profils publics)
- ✅/❌ Accepter/refuser demandes
- ➖ Se désabonner

---

### 📝 2.4. Publications et commentaires

#### 🎨 **Contenu des posts**
- 📝 **Texte**
- 🖼️ **Médias :** PNG, JPEG, GIF

#### 🔒 **Niveaux de confidentialité**
```
🌍 Public
    ↓
👥 Presque privé (abonnés)
    ↓
🔒 Privé (abonnés choisis)
```

#### 💬 **Commentaires**
- ✅ Sur publications visibles uniquement
- 🔗 Liés au niveau de confidentialité du post

---

### 👨‍👩‍👧‍👦 2.5. Groupes

#### 🏗️ **Structure**
```
📋 Groupe
├── 📌 Titre + Description
├── 👑 Créateur (admin)
├── 👥 Membres invités
└── 📅 Événements
```

#### ⚙️ **Fonctionnalités**
- ✉️ **Invitations** par le créateur ou membres
- 🚪 **Demandes d'entrée** (validation créateur)
- 🔍 **Exploration** des groupes
- 💬 **Publications** membres uniquement

#### 📅 **Événements de groupe**
- 📋 Titre, description, date/heure
- 🗳️ Choix minimum : "Participe" / "Ne participe pas"

---

### 💬 2.6. Messagerie (Chats)

#### ⚡ **Chat privé**
```
Utilisateur A ←→ WebSocket ←→ Utilisateur B
(suivent mutuellement ou dans un sens)
```

#### 🎯 **Fonctionnalités**
- 🚀 **Temps réel** via WebSockets
- 😀 **Emojis**
- 👥 **Chat de groupe** (membres uniquement)

---

### 🔔 2.7. Notifications

#### 📍 **Affichage**
- 🌐 Global sur toutes les pages
- 🆔 Distinctes des messages

#### 📢 **Types de notifications**
| Événement | Destinataire |
|-----------|-------------|
| 🤝 Demande de suivi | Profil privé |
| 📨 Invitation groupe | Utilisateur invité |
| 🚪 Demande d'entrée | Créateur du groupe |
| 📅 Nouvel événement | Membres du groupe |

---

## 🏗️ 3. Architecture technique

### 🎨 3.1. Frontend

```
📱 Application Web
├── 🖥️ Responsive design
├── ⚡ Framework JS moderne
└── 🔗 API calls vers backend
```

**Technologies suggérées :**
- Next.js
- Vue.js  
- Svelte

---

### ⚙️ 3.2. Backend

#### 🏛️ **Architecture**
```
🌐 Serveur Go
├── 📱 App (logique + routes HTTP)
├── 🗃️ Base de données (SQLite)
└── 🔌 WebSocket (chats)
```

#### 🛠️ **Fonctionnalités techniques**
- 🍪 **Sessions & Cookies**
- 📁 **Upload d'images** (PNG, JPEG, GIF)
- ⚡ **WebSocket** pour chats temps réel

#### 📊 **Migrations**
```
📁 /backend/pkg/db/migrations/sqlite/
├── 000001_create_users_table.up.sql
├── 000001_create_users_table.down.sql
├── 000002_create_posts_table.up.sql
└── 000002_create_posts_table.down.sql
```

**Outil :** `golang-migrate`

---

### 🐳 3.3. Dockerisation

#### 📦 **Architecture conteneurs**
```
🐳 Docker Compose
├── 🎨 Frontend Container
│   ├── Port: 3000
│   └── Fichiers statiques
└── ⚙️ Backend Container
    ├── Port: 8080
    ├── API REST
    ├── WebSocket
    └── Accès DB
```

#### 🔗 **Communication**
- 🌐 Réseau Docker interne
- 🔌 Exposition ports nécessaires
- 📁 Dockerfiles séparés

---

## ⚠️ 4. Contraintes et recommandations

### 🏗️ **Structure & Architecture**
- ✅ **MVC Pattern** recommandé
- 📁 **Organisation claire** des fichiers/packages
- 📝 **Code documenté**

### 🔒 **Sécurité**
- ✅ **Validation** des entrées
- 🍪 **Gestion sécurisée** des sessions
- 🛡️ **Protection** CSRF/XSS

### 🧪 **Tests**
- 🔍 **Tests manuels** de toutes les fonctionnalités
- ✅ **Validation** des cas d'usage

---

## 📦 5. Livrables attendus

### ✅ **Checklist finale**

- [ ] 💻 **Code source complet** (frontend + backend)
- [ ] 🐳 **Dockerfiles fonctionnels**
- [ ] 📊 **Scripts de migration SQL**
- [ ] 🗃️ **Base SQLite avec entités**
- [ ] 📖 **README détaillé** (installation + exécution)
- [ ] 📈 **Diagramme ERD** (relations entre entités)

---

> **📝 Note :** Ce projet vise à créer une expérience utilisateur fluide et sécurisée, similaire aux réseaux sociaux modernes, avec une architecture technique robuste et scalable.