# 🚀 Contexte du projet

## 📌 Contexte
La banque régionale **FinanceCore SA** exporte quotidiennement ses données transactionnelles dans un fichier CSV brut issu du système bancaire central.  
Ce fichier unique (`bank_transactions.csv`) contient **2060 lignes et 16 colonnes** couvrant les transactions clients, les devises, les taux de change et les profils de risque.

Cependant, ce fichier présente de nombreux problèmes de qualité qui le rendent inexploitable en l'état :  
- ❌ Valeurs manquantes sur les colonnes critiques (score crédit, segment client, agence)  
- 🔁 Doublons de transactions avec identifiants identiques et dates quasi-identiques  
- 📅 Formats de dates incohérents (JJ/MM/AAAA vs AAAA-MM-JJ)  
- 💶 Montants avec séparateur décimal incorrect (virgule au lieu de point)  
- ⚠️ Valeurs aberrantes sur les montants (0€, +99 999€, -200 000€) et les scores crédit  
- 🔤 Casses et espaces incohérents sur les colonnes textuelles  
- 📝 Colonnes mal typées (soldes avec suffixe texte, devises en minuscules)  

L'équipe Data doit produire un **pipeline complet** : nettoyage avancé → modèle relationnel PostgreSQL → dashboard interactif Streamlit pour la Direction Générale et la Direction des Risques de FinanceCore SA.

---

## 🛠️ Étapes du projet

### 1️⃣ Importation & Exploration
- 📂 Lire le fichier `bank_transactions.csv` et inspecter sa structure (`shape`, `dtypes`, `head`, `describe`)  
- 🔍 Identifier toutes les colonnes problématiques : types incorrects, formats mixtes, valeurs suspectes  
- 📊 Calculer le taux de valeurs manquantes par colonne et visualiser la distribution  
- 🕵️‍♂️ Repérer les doublons avec `transaction_id` et analyser les écarts de date  

---

### 2️⃣ Nettoyage des données
- 🧹 Supprimer les doublons : conserver uniquement la première occurrence de chaque `transaction_id`  
- 📅 Corriger les types de dates : unifier au format `AAAA-MM-JJ HH:MM:SS`  
- 💰 Corriger les montants : remplacer les virgules par des points et convertir en float  
- 🧾 Nettoyer la colonne `solde_avant` : supprimer le suffixe `' EUR'` et convertir en float  
- 🔠 Normaliser les devises : passer en majuscules (eur → EUR)  
- 🔤 Harmoniser `segment_client` : uniformiser la casse (PREMIUM → Premium)  
- ✂️ Supprimer les espaces parasites sur la colonne `agence`  
- 🧮 Traiter les valeurs manquantes : imputation par **médiane** ou **mode** selon le type de colonne  

---

### 3️⃣ Détection & Traitement des Valeurs Aberrantes
- 📈 Appliquer IQR ou Z-score sur `montant` pour identifier les transactions hors bornes  
- 📉 Appliquer IQR ou Z-score sur `score_credit_client` pour détecter les scores invalides (>850 ou négatifs)  
- 🚩 Créer la colonne `is_anomaly` pour flagger les lignes aberrantes  
- 🗂️ Décision : **conservation avec flag** pour ne pas perdre d’information  

---

### 4️⃣ Feature Engineering / Enrichissement
- 🕰️ Extraire depuis `date_transaction` : année, mois, trimestre, jour de la semaine  
- 💱 Calculer `montant_eur_verifie = montant / taux_change_eur` et comparer avec `montant_eur` existant  
- ⚖️ Créer `categorie_risque` basée sur `score_credit_client` (Low / Medium / High)  
- 💹 Calculer `solde_net` par client : total crédits – total débits  
- 📊 Agréger par client : `nb_transactions`, `montant_moyen`, `nb_produits_distincts`  
- 🏦 Calculer `taux_rejet` par agence : proportion de transactions rejetées  

---

### 5️⃣ Vérification finale & Export
- ✅ Vérifier la cohérence globale du dataset final (aucune valeur critique manquante, types corrects)  
- 💾 Exporter le dataset propre et enrichi : `financecore_clean.csv`  
- 📝 Documenter toutes les décisions dans `DECISIONS.md`  

---

