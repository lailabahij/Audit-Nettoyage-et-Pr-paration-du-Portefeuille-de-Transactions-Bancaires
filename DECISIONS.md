# DECISIONS.md

## Contexte

Le fichier `bank_transactions.csv` brut contient 2060 lignes et 16 colonnes avec des données transactionnelles clients, mais présente de nombreux problèmes de qualité : valeurs manquantes, doublons, formats incohérents, montants aberrants, colonnes mal typées, etc.
L'objectif est de produire un **dataset propre et enrichi** pour analyses et dashboards.

---

## 1️⃣ Importation & Exploration
### Objectif
Explorer le dataset brut pour identifier les problèmes de qualité : types incorrects, valeurs manquantes, doublons, formats incohérents.

### Étapes et décisions

1. **Lecture du fichier CSV** (`pd.read_csv`)  
   - Charger les données dans un DataFrame Pandas.

2. **Inspection de la structure** (`head()`, `shape`, `info()`, `describe()`, `dtypes`)  
   - Visualiser les premières lignes, connaître le nombre de lignes/colonnes, vérifier les types et détecter des valeurs aberrantes.

3. **Taux de valeurs manquantes** (`isnull().mean()`)  
   - Identifier les colonnes critiques avec NaN pour prioriser le nettoyage.

4. **Visualisation des valeurs manquantes** (`matplotlib.pyplot.bar`)  
   - Repérer rapidement les colonnes les plus problématiques.

5. **Détection des doublons** (`duplicated()`, `sort_values()`)  
   - Identifier les transactions répétées et analyser les écarts de date pour décider de suppression ou correction.

---
## 2️⃣ Nettoyage des données

### Objectif
Corriger les anomalies identifiées lors de l'exploration pour obtenir un dataset cohérent et exploitable.

### Étapes et décisions

1. **Suppression des doublons** (`drop_duplicates`)  
   - Conserver uniquement la première occurrence de chaque `transaction_id`.

2. **Correction des dates** (`pd.to_datetime`)  
   - Unifier le format des dates au standard AAAA-MM-JJ HH:MM:SS.

3. **Correction des montants** (`pd.to_numeric` + `str.replace`)  
   - Remplacer les virgules par des points et convertir en float pour les colonnes financières.

4. **Nettoyage de la colonne solde_avant** (`str.replace`, `str.strip`, `pd.to_numeric`)  
   - Supprimer le suffixe texte `' EUR'` et convertir en float.

5. **Normalisation des devises** (`str.upper`)  
   - Passer toutes les valeurs en majuscules (eur → EUR).

6. **Harmonisation du segment_client** (`str.capitalize`)  
   - Uniformiser la casse (PREMIUM → Premium).

7. **Suppression des espaces parasites** (`str.strip`)  
   - Nettoyer la colonne `agence`.

8. **Traitement des valeurs manquantes** (`fillna`, `median`, `mode`)  
   - **Colonnes numériques** : remplacement des valeurs manquantes par la **médiane** (valeur centrale, moins sensible aux outliers).  
   - **Colonnes catégoriques** : remplacement par le **mode** (valeur la plus fréquente, préserve la distribution).  
   - **Colonnes datetime** : remplacement par la **médiane** (date centrale, moins sensible aux valeurs extrêmes).  

### Logique générale
- Chaque fonction appliquée **corrige un problème spécifique identifié lors de l'exploration**.  
- Cette étape garantit la **cohérence des types**, l’**uniformité des formats**, et la **suppression des anomalies critiques** avant l’enrichissement des indicateurs métier.
---

## 3️⃣ Détection & Traitement des Valeurs Aberrantes

### Objectif
Identifier les transactions et scores clients hors bornes et marquer les anomalies sans perdre d’information.

### Étapes et décisions

1. **Détection des anomalies sur les montants** (`quantile`, calcul IQR)  
   - Identifier les transactions dont le montant est inférieur au quartile 1 - 1.5*IQR ou supérieur au quartile 3 + 1.5*IQR.  
   - Flagger ces transactions via une colonne `anomaly_montant`.

2. **Détection des anomalies sur le score crédit client** (`quantile`, IQR, seuils métier)  
   - Identifier les scores en dehors du seuil FICO [300, 850] considérés comme invalides.  
   - Flagger via `anomaly_score`.

3. **Création d’un indicateur global d’anomalie** (`is_anomaly`)  
   - Combiner `anomaly_montant` et `anomaly_score`.  
   - Type booléen : True si la ligne est considérée comme aberrante.

4. **Décision retenue** : **conservation avec flag**  
   - Les lignes aberrantes **ne sont pas supprimées**, mais marquées pour suivi ou analyses futures.  
   - Permet de garder la trace des anomalies tout en utilisant le dataset pour d’autres traitements.

### Logique générale
- IQR est utilisé pour détecter les valeurs extrêmes robustes aux outliers.  
- Les seuils métier (FICO : [300, 850]) garantissent la cohérence des scores de crédit.  
- Le flag `is_anomaly` rend le traitement transparent et réversible.
--- 
## 4️⃣ Feature Engineering / Enrichissement

### Objectif
Créer des indicateurs métier et enrichir le dataset pour analyses et dashboards.

### Étapes et décisions

1. **Extraction de composantes temporelles** (`dt.year`, `dt.month`, `dt.quarter`, `dt.dayofweek`)  
   - Extraire année, mois, trimestre et jour de la semaine depuis `date_transaction` pour analyses temporelles.

2. **Vérification des conversions de devises** (`montant / taux_change_eur`)  
   - Calculer `montant_eur_verifie` et comparer avec `montant_eur` existant.  
   - Créer un flag `is_conversion_error` si l’écart > 1€.

3. **Création de la catégorie de risque client** (`apply` avec fonction `categorie_risque`)  
   - Basée sur `score_credit_client`:  
     - Low (>= 700), Medium (580–699), High (< 580).  
   - Permet de segmenter les clients selon risque financier.

4. **Calcul du solde net par client** (`groupby` + `sum`)  
   - `solde_net = total crédits – total débits`.  
   - Fournit un indicateur clé de santé financière par client.

5. **Agrégation par client** (`groupby`)  
   - Nombre de transactions (`nb_transactions`).  
   - Montant moyen des transactions (`montant_moyen`).  
   - Nombre de produits distincts (`nb_produits_distincts`).  
   - Utile pour profilage et analyses segmentées.

6. **Taux de transactions rejetées par agence** (`groupby` + `count`, `map`)
   `Objectif` 
   Connaître le pourcentage de transactions rejetées pour chaque agence
   - Calcul de `taux_rejet = nb_rejete / total_transactions * 100`.  
   - `df['taux_rejet'] = df['agence'].map(taux_rejet)` permet d’associer directement la valeur à chaque ligne.

### Logique générale
- Chaque indicateur enrichit le dataset pour **analyses statistiques, reporting, et dashboards**.  
- Flags (`is_conversion_error`) et catégories (`categorie_risque`) permettent un suivi et filtrage métier.  
- Agrégations par client et par agence préparent le dataset pour **KPIs financiers et risques**.
---
## 5️⃣ Vérification finale & Export

### Objectif
S’assurer que le dataset final est cohérent, propre, et prêt pour l’analyse ou l’export.

### Étapes et décisions

1. **Vérification globale du dataset** (`isnull().sum()`, `duplicated()`, `dtypes`, `describe()`, `head()`)  
   - Contrôler qu’aucune valeur critique n’est manquante.  
   - Vérifier qu’il n’y a pas de doublons restants.  
   - Confirmer que les types de colonnes sont corrects.  
   - Inspecter un aperçu statistique pour détecter anomalies résiduelles.

2. **Export du dataset propre** (`to_csv`)  
   - Enregistrer le dataset enrichi et nettoyé dans `financecore_clean.csv`.  
   - Index désactivé pour obtenir un CSV propre et prêt à l’usage.

### Logique générale
- Cette étape garantit que le **dataset final est fiable**, utilisable pour reporting, analyses, et dashboards.  
- La vérification pré-export est une **bonne pratique professionnelle** pour éviter erreurs et incohérences.