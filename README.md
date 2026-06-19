# ⛏️ Minecraft RAG Chatbot — Projet LO17

Ce projet est réalisé par un **groupe de 5 étudiants** dans le cadre de l'UV **LO17 (Indexation et Recherche d'Information)** à l'Université de Technologie de Compiègne (UTC).

Il implémente un système de **RAG (Retrieval-Augmented Generation)** avancé basé sur l'architecture **Self-RAG** via LangGraph, doté d'une interface immersive Streamlit reprenant l'univers de Minecraft.

---

## 🌟 Fonctionnalités Clés

*   **Architecture Self-RAG (LangGraph)** : Un graphe d'états décisionnel autonome qui évalue la qualité des documents récupérés (RRR - Rewrite, Retrieve, Read).
*   **HyDE (Hypothetical Document Embeddings)** : En cas d'échec de récupération standard, le système génère un document hypothétique pour étendre le matching sémantique avec la base ChromaDB.
*   **Évaluation LLM-as-a-Judge optimisée** : Le pipeline valide rigoureusement ses propres réponses pour limiter les hallucinations.
*   **Interface Immersive Streamlit** : Chat UI dynamique stylisée avec des personas de mobs Minecraft (Creeper, etc.).

---

## 🚀 Guide de Démarrage Rapide

### 1. Prérequis et Installation
Configurez votre environnement virtuel Python et installez les dépendances :
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configuration de la clé API
Créez un fichier `.env` à la racine du projet et ajoutez-y votre clé Google Gemini (GenAI) :
```env
GOOGLE_API_KEY=votre_api_key_ici
```

### 3. Indexation de la base de données vectorielle
L'ingestion et la vectorisation des documents se font via Jupyter Notebook. Lancez Jupyter et exécutez l'intégralité du notebook suivant pour peupler ChromaDB :
```bash
# Assurez-vous d'avoir installé jupyter si nécessaire (pip install jupyter)
jupyter notebook RAG_indexing.ipynb
```

### 4. Lancement de l'Interface Chatbot
Une fois la base vectorielle prête (`db/`), lancez l'application web Streamlit :
```bash
streamlit run app.py
```
*(Note : Pendant que vous discutez sur l'interface graphique, les traces d'exécution de LangGraph — comme l'évaluation des documents, les requêtes fallbacks ou HyDE — s'afficheront en temps réel dans votre terminal).*
