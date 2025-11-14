<div align="center">

# 🧑‍🍳 KITCHY

### L'Assistant Culinaire Intelligent qui Transforme Votre Frigo en Chef Étoilé

**Hackathon "Build The Future" – Eugénia Business School**  
*10-14 Novembre 2025*

[![Made with Love](https://img.shields.io/badge/Made%20with-❤️-red.svg)](https://github.com)
[![Hackathon](https://img.shields.io/badge/Hackathon-Build%20The%20Future-orange.svg)](https://eugeniaschool.com)
[![Status](https://img.shields.io/badge/Status-Prototype%20Fonctionnel-success.svg)](https://github.com)

[🎥 Démo Vidéo](#) • [🌐 Site Web](#) • [📊 Pitch Deck](#) • [🔗 Liens Utiles](#liens-utiles)

</div>

---

## 📋 Table des Matières

- [💡 Pitch](#-pitch)
- [😫 Problème](#-problème)
- [🎯 Solution](#-solution)
- [✨ Fonctionnalités](#-fonctionnalités)
- [🏗️ Architecture](#️-architecture)
- [⚙️ Stack Technique](#️-stack-technique)
- [🚀 Installation & Utilisation](#-installation--utilisation)
- [📊 Base de Données](#-base-de-données)
- [🤖 Automatisation](#-automatisation)
- [📈 Business Model](#-business-model)
- [👥 Équipe](#-équipe)
- [🔗 Liens Utiles](#-liens-utiles)

---

## 💡 Pitch

> **Tu ouvres ton frigo : 3 carottes, un bout de fromage, des pâtes.**  
> **Tu crois qu'il n'y a rien.**

**KITCHY** scanne ton frigo, identifie tes aliments, et te propose **automatiquement** des recettes réalisables avec ce que tu as.

### Résultat :
✅ **Moins de gaspillage** → 30kg économisés par an  
✅ **Moins de dépenses** → 159€ d'économies  
✅ **Plus d'idées** → Recettes personnalisées instantanées  

**Fini les "j'ai rien à manger" et les commandes Uber Eats à 20€.**

---

## 😫 Problème

### Le Constat Alarmant

🔴 **En France, chaque foyer jette 30kg de nourriture par an** (soit 159€)  
🔴 **67% des 18-35 ans commandent en livraison 3x/semaine** (300€/mois en moyenne)  
🔴 **Raison principale** : "Je ne sais pas quoi cuisiner avec ce que j'ai"

### Les Causes

❌ **Manque d'inspiration** → On ne sait pas quoi faire avec nos ingrédients  
❌ **Gestion du stock** → On oublie ce qu'on a acheté  
❌ **Manque de temps** → Chercher des recettes prend trop de temps  
❌ **Compétences limitées** → Peur de rater un plat  

### L'Impact

- **💸 500€/mois** perdus en livraison + gaspillage
- **🌍 10 millions de tonnes** de nourriture jetées en France/an
- **😰 Stress quotidien** : "Qu'est-ce que je mange ce soir ?"

---

## 🎯 Solution

### KITCHY : 3 Piliers Technologiques

┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  1️⃣ SCAN FRIGO (OCR + IA)                                   │
│     📸 Photo → 🤖 IA → 📝 Liste d'ingrédients                │
│                                                             │
│  2️⃣ GÉNÉRATION RECETTES (IA Personnalisée)                   │
│     🧠 Analyse stock → 🍳 Recettes adaptées                  │
│                                                             │
│  3️⃣ AUTOMATISATION (Email + Planning)                       │
│     📧 Recettes hebdo → 🛒 Liste courses                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘

## ✨ Fonctionnalités

### 🔥 Fonctionnalités Principales

#### 1. **Scan Intelligent du Frigo**
- 📸 **Photo → Ingrédients** : OCR + Vision AI
- 🧠 **Reconnaissance automatique** : "Tomates cerises" → "tomates"
- 💾 **Sauvegarde automatique** dans l'inventaire Supabase
- ⏰ **Alertes de péremption** : "Vos tomates périment dans 2 jours"

#### 2. **Chatbot IA Personnalisé**
- 💬 **Conversation naturelle** : "Je veux cuisiner avec du poulet"
- 🎯 **Recettes sur mesure** : Niveau, temps, budget, régime
- 🔄 **Adaptation en temps réel** : "Remplace le poulet par du tofu"
- 📱 **Interface intuitive** : Chat fluide comme ChatGPT

#### 3. **Gestion Intelligente de l'Inventaire**
- 📦 **Stock en temps réel** : Quantités, dates de péremption
- ➖ **Mise à jour automatique** : Ingrédients retirés après cuisine
- 📊 **Statistiques** : "Vous avez économisé 45€ ce mois-ci"
- 🔔 **Notifications** : Produits qui périment bientôt

#### 4. **Liste de Courses Automatique**
- 🛒 **Génération instantanée** : À partir des recettes choisies
- 📍 **Organisation par rayon** : Fruits & légumes, Boucherie, etc.
- 💰 **Budget estimé** : Prix total avant d'aller au supermarché
- ✅ **Mode checklist** : Cocher les produits achetés

#### 5. **Planning de Repas Hebdomadaire**
- 📅 **7 jours de recettes** : Petit-déj, déjeuner, dîner
- ⚖️ **Équilibré** : Nutrition optimisée automatiquement
- 📧 **Email automatique** : Chaque dimanche à 18h
- 🔄 **Personnalisable** : Drag & drop pour réorganiser

#### 6. **Base de Données de Recettes**
- 📚 **365 000+ recettes** : Scraping Marmiton + API Spoonacular
- 🔍 **Recherche avancée** : Par ingrédient, temps, difficulté
- ⭐ **Favoris & Notes** : Sauvegardez vos recettes préférées
- 📈 **Recommandations** : Basées sur vos goûts

---

## 🏗️ Architecture

### Schéma Global

┌──────────────────────────────────────────────────────────────────┐
│                         UTILISATEUR                              │
│                    (Navigateur Web / Mobile)                     │
└────────────────────────────┬─────────────────────────────────────┘
│
↓
┌──────────────────────────────────────────────────────────────────┐
│                      FRONTEND (SPA)                              │
│  ┌────────────┬────────────┬────────────┬────────────────────┐  │
│  │  Landing   │ Onboarding │    Chat    │   Inventaire       │  │
│  │    Page    │  (Profil)  │    IA      │   (Stock)          │  │
│  └────────────┴────────────┴────────────┴────────────────────┘  │
│                                                                  │
│  Fichier : index-standalone.html (Vanilla JS + Supabase SDK)    │
└────────────────────────────┬─────────────────────────────────────┘
│
┌────────────────────┼────────────────────┐
↓                    ↓                    ↓
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   SUPABASE    │   │  OPEN AI +    │   │  SPOONACULAR  │
│   (Backend)   │   │    BDD        │   │     (API)     │
└───────────────┘   └───────────────┘   └───────────────┘
│                   │                   │
│ • PostgreSQL      │ • Vision AI       │ • 365k recettes
│ • Auth            │ •                 │ • Nutrition
│ • Storage         │ • TTS             │ • Images
│ • RLS             │                   │
└───────────────┘   └───────────────┘   └───────────────┘
│
↓
┌───────────────┐
│      N8N      │
│ (Automation)  │
└───────────────┘
│
│ • Cron Jobs
│ • Email (Gmail)
│ • Workflows
└───────────────┘

### Flow Utilisateur Principal

📸 SCAN FRIGO
└→ Photo upload → OPEN AI Vision  → Extraction ingrédients
└→ Nettoyage JSON → Sauvegarde Supabase (table: inventory)
💬 GÉNÉRATION RECETTES
└→ User input → API Spoonacular (50%) + Scraping pyhton (Marmiton) (25%) + OPEN AI (25%) → Analyse stock + préférences
└→ Génération recette → Affichage + Sauvegarde (table: saved_recipes)
🛒 LISTE DE COURSES
└→ Sélection recettes → Calcul ingrédients manquants
└→ Organisation par rayon → Sauvegarde (table: shopping_list_items)
📧 EMAIL HEBDOMADAIRE
└→ N8N vérification des user inactif au bout d'un certains jours → envoi mail
└→ Récupération du programme de plat réalisé sur l'app + liste de course → envoi mail

---

## ⚙️ Stack Technique

### Frontend

| Technologie | Version | Rôle |
|------------|---------|------|
| **HTML5/CSS3** | - | Interface utilisateur |
| **Vanilla JavaScript** | ES6+ | Logique métier |
| **Supabase JS SDK** | 2.x | Client base de données |
| **Responsive Design** | - | Mobile-first |

### Backend & Database

| Technologie | Version | Rôle |
|------------|---------|------|
| **Supabase** | Cloud | PostgreSQL + Auth + Storage |
| **PostgreSQL** | 15+ | Base de données relationnelle |

### Intelligence Artificielle

| Technologie | Version | Rôle |
|------------|---------|------|
Open AI 

### APIs Externes

| Service | Rôle |
|---------|------|
| **Spoonacular API** | 365 000+ recettes avec nutrition |
| **Gmail API** | Envoi emails automatiques |

### Automatisation

| Technologie | Version | Rôle |
|------------|---------|------|
| **n8n** | Self-hosted | Workflows automatisés |
| **Cron Jobs** | - | Planification tâches |

### Data Engineering

| Technologie | Version | Rôle |
|------------|---------|------|
| **Python** | 3.11+ | Scripts de scraping |
| **crawl4ai** | - | Scraping asynchrone |
| **BeautifulSoup** | 4.x | Parsing HTML |
| **asyncio** | - | Scraping concurrent |

---

## 🚀 Installation & Utilisation

### Prérequis

```bash
# Navigateur moderne (Chrome, Firefox, Safari)
# Connexion internet
# Compte Supabase (gratuit)
# Clé API Open AI 

🙏 Remerciements
Merci à Eugénia Business School pour l'organisation de ce hackathon.
Merci à nos mentors pour leurs conseils précieux.
Merci aux jurys d'évaluer notre projet.

📜 Licence
© 2025 KITCHY Team - Hackathon "Build The Future"

Tous droits réservés.

<div align="center">
Made with ❤️ by the KITCHY Team
"No Limit. Real Impact. Ship or Die."
</div> ```

