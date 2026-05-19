# Système de Détection d'Intrusions Réseau Basé sur l'IA (NIDS)

Ce dépôt contient le projet de développement d'un système intelligent de détection d'intrusions réseau (NIDS). L'objectif est d'analyser le trafic en temps réel afin de repérer et bloquer automatiquement les activités suspectes ou malveillantes avant qu'elles ne perturbent les infrastructures de l'entreprise.

---
## 📌 Contexte et Problématique

L'entreprise fait face à des risques croissants d'intrusions, de vols de données et de coupures de services dus à une surveillance réseau insuffisante en temps réel. 

Le problème majeur réside dans l'absence d'un mécanisme automatique capable d'analyser les flux de données et de détecter les anomalies de comportement instantanément. Ce projet apporte une solution moderne en intégrant des modèles d'Intelligence Artificielle.

## 💡 Solution Proposée

Développement et déploiement d’un modèle d’**Apprentissage Supervisé (Machine Learning)** basé sur une approche de **Classification**. Le système va classifier le trafic réseau en deux catégories majeures :
* **Trafic Normal :** Activités légitimes des utilisateurs.
* **Trafic Malveillant (Attaque) :** Intrusions, scans de ports, dénis de service (DoS), etc.

**Architecture Globale de la Solution** <img width="968" height="655" alt="image" src="https://github.com/user-attachments/assets/20616af4-b3b4-4083-b5f1-17949a3c7cd7" />
**Architecture detaillée de la Solution** 
<img width="560" height="786" alt="image" src="https://github.com/user-attachments/assets/50c6ef33-36d4-4911-87a2-0e1ba0a851ee" />


---

## 🛠️ Étapes du Projet (En cours de développement)

Le projet est structuré selon le pipeline classique d'un projet de Data Science / Machine Learning :

### 1. Collecte et Préparation des Données (Dataset)
* **Description :** Identification des données réseaux (adresses IP, ports, protocoles, taille des paquets, durée des connexions) indispensables à l'apprentissage du modele

### 2. Extraction des Caractéristiques (Feature Engineering)
* **Description :** Sélection des variables les plus pertinentes pour maximiser la détection des attaques et réduction de la dimensionnalité.

### 3. Entraînement des Modèles de Classification
* **Description :** Test de plusieurs algorithmes de classification (ex: Random Forest, Support Vector Machine, ou Réseaux de Neurones) pour identifier le plus performant.
  
### 4. Évaluation des Performances
* **Description :** Analyse de la précision du modèle à l'aide d'une matrice de confusion (Calcul du taux de faux positifs et de faux négatifs).
  
## 💻 Technologies et Librairies Utilisées

* **Langage :** Python
* **Environnement :** Jupyter Notebook / Google Colab
* **Librairies ML :** Scikit-Learn, Pandas, NumPy
* **Visualisation :** Matplotlib, Seaborn

---
*Projet IA/ML réalisé dans le cadre du cursus Réseaux & Télécommunications.*
