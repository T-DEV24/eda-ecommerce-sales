# 📊 EDA Ventes E-Commerce

Analyse exploratoire de données (EDA) sur un jeu de données réel de transactions e-commerce, réalisée avec **R**.

> Premier projet d'analyse de données, réalisé dans le cadre de ma formation en Big Data & Bases de Données (ISSEA-CEMAC).

## 🎯 Objectif

Explorer et analyser un dataset de ventes e-commerce afin d'en extraire des tendances temporelles, les produits et pays les plus performants, ainsi que les relations entre variables numériques.

## 🗂️ Données

Le dataset contient des transactions e-commerce avec les colonnes suivantes :

| Colonne | Description |
|---|---|
| `InvoiceNo` | Numéro de facture |
| `StockCode` | Code produit |
| `Description` | Description du produit |
| `Quantity` | Quantité commandée |
| `InvoiceDate` | Date et heure de la commande |
| `UnitPrice` | Prix unitaire |
| `CustomerID` | Identifiant client |
| `Country` | Pays du client |

## 🔧 Méthodologie

### 1. Nettoyage des données
- Suppression de **136 534** valeurs manquantes (NA)
- Suppression de **5 225** doublons
- Dataset final : **401 604** lignes propres

### 2. Analyse temporelle (`lubridate`)
- Extraction du mois, jour de la semaine et heure depuis `InvoiceDate`
- Ventes par mois, par jour de la semaine et par heure de la journée

### 3. Analyse Top 10 (`dplyr`)
- Top 10 des produits les plus vendus (en quantité)
- Top 10 des pays par volume de ventes

### 4. Analyse de corrélation (`corrplot`)
- Matrice de corrélation entre variables numériques
- Heatmap des corrélations

## 📈 Principaux résultats

- **Pic de ventes horaire** : entre **11h et 15h**, avec un maximum à **12h** (72 213 commandes)
- **Mois le plus actif** : **novembre** (64 232 commandes), porté par la période pré-fêtes
- **Jour le plus actif** : **jeudi**
- **Produit le plus vendu** : *World War 2 Gliders Asstd Designs* (53 119 unités)
- **Pays leader** : **Royaume-Uni**, très largement devant les Pays-Bas et l'Irlande
- **Corrélations** : aucune relation linéaire significative entre les variables numériques (prix, quantité, temps), suggérant que le comportement d'achat ne suit pas une logique linéaire globale

## 💡 Recommandations

Les ventes et le comportement d'achat ne suivant pas de tendance linéaire globale, une **segmentation plus fine** (par groupe de produits, par pays, par créneau horaire) est recommandée pour identifier de réels leviers de performance commerciale.

## 🛠️ Stack technique

- **R**
- `tidyverse` (dplyr, readr)
- `lubridate`
- `corrplot`
- R Markdown (génération du rapport HTML)

## 📁 Structure du repo

```
.
├── data.csv              # Jeu de données brut
├── EDA-E-Com.Rmd         # Script R Markdown de l'analyse
├── EDA-E-Com.html        # Rapport généré
└── README.md
```

## 🚀 Pour reproduire l'analyse

```r
install.packages(c("tidyverse", "lubridate", "corrplot"))
rmarkdown::render("EDA-E-Com.Rmd")
```

## 👤 Auteur

**TCHEUDJO Clotaire**
Étudiant en Licence Professionnelle Big Data & Bases de Données — ISSEA-CEMAC
GitHub : [@T-DEV24](https://github.com/T-DEV24)
