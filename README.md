# 🌿 Système RAG — Pharmacopée Sahélienne & Mauritanienne

Assistant intelligent fondé sur une architecture **RAG (Retrieval-Augmented Generation)**, capable de répondre à des questions de santé, de beauté et de bien-être en s'appuyant **exclusivement** sur un corpus de fiches de plantes médicinales du Sahel et de la Mauritanie.

> ⚠️ **Avertissement** — Ce projet est un travail académique à visée **éducative**. Les réponses ne constituent pas un avis médical. Consultez un professionnel de santé avant tout usage thérapeutique.

---

## 👤 Auteur

| | |
|---|---|
| **Étudiante** | Khadijetou Sow |
| **Matricule** | C17879 |
| **Niveau** | Master 1 — Intelligence Artificielle |
| **Établissement** | Université de Nouakchott (U.N.A.) |
| **Date** | Juin 2026 |

---

## 🎯 Objectif

Concevoir, implémenter et évaluer un système RAG complet appliqué au domaine de la **pharmacopée traditionnelle**, de la constitution du corpus jusqu'à l'évaluation quantitative, en passant par une interface conversationnelle.

## ✨ Fonctionnalités

- 🔍 **Recherche sémantique** sur un corpus de 30 fiches de plantes (base vectorielle ChromaDB).
- 🌍 **Embeddings multilingues** (`paraphrase-multilingual-MiniLM-L12-v2`) adaptés au corpus français.
- 🤖 **Génération contextualisée** via **Llama 3.1** (API Groq) avec *prompt template* structuré.
- 🖼️ **Interface Gradio** : page d'accueil, mémoire conversationnelle, galerie d'images des plantes, compteur de session et export PDF.
- 📊 **Évaluation** sur 24 questions : Precision@k, Recall@k, MRR, fidélité (LLM-as-judge) et temps de réponse, avec graphiques.

---

## 🏗️ Architecture

```
PHASE 1 — INDEXATION (hors-ligne)
  Corpus (30 .txt) → Nettoyage + Chunking → Embeddings multilingues → ChromaDB

PHASE 2 — INTERROGATION (en ligne)
  Question → Retriever (Top-5) → Prompt template + contexte → Llama 3.1 (Groq)
           → Réponse structurée + sources → Interface Gradio
```

## 📁 Structure du dépôt

```
RAG-Pharmacopee-Sahelienne/
├── README.md
├── requirements.txt
├── .gitignore
├── notebook/
│   └── RAG_Pharmacopee_multilingue.ipynb   # pipeline complet + évaluation + interface
├── corpus/                                  # 30 fiches réparties en 5 catégories
│   ├── Arbres_Majeurs/
│   ├── Cultures_Utiles/
│   ├── Plantes_Medicinales/
│   ├── Autres_Essences/
│   └── Plantes_Sahariennes/
└── rapport/
    └── Rapport_RAG_Khadijetou_Sow.pdf
```

---

## 🚀 Installation et utilisation

Le projet est conçu pour **Google Colab**, mais peut tourner localement.

### 1. Dépendances

```bash
pip install -r requirements.txt
```

### 2. Clé API Groq

Le système utilise l'API Groq (gratuite). **Ne jamais écrire la clé en clair dans le code.**

- **Sur Colab** : ajouter un secret nommé `GROQ_API_KEY` (icône 🔑 dans la barre latérale).
- **En local** : le notebook demandera la clé au clavier de façon sécurisée.

Obtenir une clé : https://console.groq.com

### 3. Corpus

Le corpus est inclus dans `corpus/`. Sur Colab, le notebook attend par défaut un dossier
`/content/corpus_rag` (décompressé depuis un `RAG.zip` sur Google Drive) ; adaptez le chemin
`path_to_corpus` à votre arborescence si nécessaire.

### 4. Exécution

Ouvrir `notebook/RAG_Pharmacopee_multilingue.ipynb` et exécuter les cellules **de haut en bas**.
La dernière cellule lance l'interface Gradio (`demo.launch(share=True)`).

---

## 📊 Résultats d'évaluation (24 questions)

| Métrique | Valeur | Remarque |
|---|---|---|
| Precision@5 | **0,283** | plafonnée par construction (k=5 > nb. de plantes pertinentes) |
| Recall@5 | **0,474** | ~ moitié des plantes pertinentes retrouvées |
| MRR | **0,654** | la bonne plante est presque toujours en tête |
| Fidélité | **5,3 / 10** | ancrage correct, mesure bruitée (juge 8B) |
| Temps récupération | **0,056 s** | négligeable |
| Temps réponse complet | **7,75 s** | récupération + génération Llama |

**Décision d'ingénierie clé** : le passage d'un modèle d'embedding anglophone
(`all-MiniLM-L6-v2`) à un modèle multilingue a amélioré la récupération de **+18 % de rappel**
et **+21 % de précision**.

---

## 🛠️ Pile technique

LangChain · ChromaDB · Sentence-Transformers · Groq (Llama 3.1) · Gradio · matplotlib · fpdf2

## 🔭 Pistes d'amélioration

- Re-ranking par cross-encoder, recherche hybride (vectorielle + BM25).
- Juge de fidélité plus robuste (modèle plus puissant ou vote multiple).
- Élargissement du corpus et sources multilingues (hassaniya, pular).

---

## 📄 Licence

Projet académique — Université de Nouakchott, Master 1 IA, 2026.
