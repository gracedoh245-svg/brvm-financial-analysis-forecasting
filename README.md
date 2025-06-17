# BRVM Financial Analysis & Forecasting

**Analyse statistique et prévision de séries temporelles financières — Bourse Régionale des Valeurs Mobilières**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Status](https://img.shields.io/badge/Status-Complete-green.svg)]()

---

## Présentation

Ce projet applique les méthodes de la statistique et de l'analyse de séries temporelles à des données financières de la **BRVM** (Bourse Régionale des Valeurs Mobilières, Abidjan), la bourse commune des huit pays membres de l'UEMOA.

**Titres étudiés** : SONATEL, ECOBANK, TOTALENERGIES CI, SOGB, BOA MALI  
**Période** : Janvier 2020 – Décembre 2024

---

## Objectifs

1. Constituer une base de données financières historiques propre et exploitable
2. Réaliser une analyse exploratoire complète (rendements, volatilité, corrélations)
3. Construire et évaluer un modèle de prévision ARIMA

---

## Structure du projet

```
brvm-financial-analysis-forecasting/
│
├── data/
│   └── brvm_historical_data.csv       # Données historiques (6 520 observations)
│
├── notebooks/
│   └── BRVM_analysis.ipynb            # Notebook principal — analyse complète
│
├── figures/
│   ├── 01_price_evolution.png         # Évolution des cours 2020–2024
│   ├── 02_cumulative_returns.png      # Rendements cumulés
│   ├── 03_returns_distribution.png    # Distribution des rendements
│   ├── 04_correlation_matrix.png      # Matrice de corrélation
│   ├── 05_rolling_volatility.png      # Volatilité glissante 60j
│   ├── 05b_acf_pacf.png              # ACF / PACF (identification ARIMA)
│   └── 06_arima_forecast.png          # Prévision ARIMA(1,1,1) — SONATEL
│
└── README.md
```

---

## Méthodologie

### 1. Analyse exploratoire

- Calcul des rendements journaliers : $r_t = \frac{P_t - P_{t-1}}{P_{t-1}}$
- Rendement moyen annualisé : $\bar{r} \times 252$
- Volatilité annualisée : $\sigma \times \sqrt{252}$
- Rendements cumulés et matrice de corrélation entre titres

### 2. Modélisation ARIMA

- Test de stationnarité ADF (Augmented Dickey-Fuller)
- Identification des ordres via ACF / PACF
- Modèle retenu : **ARIMA(1, 1, 1)** sur SONATEL
- Évaluation : MAE, RMSE, MAPE

### 3. Résultats

| Métrique | Valeur |
|----------|--------|
| MAE      | ~1 330 FCFA |
| RMSE     | ~1 598 FCFA |
| MAPE     | ~9,4% |

---

## Bibliothèques utilisées

| Bibliothèque | Usage |
|---|---|
| `pandas` | Manipulation des données |
| `numpy` | Calculs numériques |
| `matplotlib` | Visualisations |
| `seaborn` | Heatmap de corrélation |
| `statsmodels` | Modèle ARIMA, tests ADF |
| `scikit-learn` | Métriques d'évaluation (MAE, RMSE) |

---

## Reproductibilité

```bash
git clone https://github.com/gracedoh245-svg/brvm-financial-analysis-forecasting
cd brvm-financial-analysis-forecasting
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn jupyter
jupyter notebook notebooks/BRVM_analysis.ipynb
```

---

## Auteure

**Grace DOH**  
Licence Économie — Université Paris 1 Panthéon-Sorbonne  
Formations complémentaires : Probabilités & Statistique avec R, Finance de Marché (CNAM)  
Centres d'intérêt : marchés financiers africains, analyse quantitative, gestion des risques

---

## Contexte académique

Ce projet constitue une démonstration pratique de compétences en :
- Analyse de séries temporelles financières
- Modélisation statistique (ARIMA)
- Programmation Python pour la data science
- Connaissance des marchés africains (BRVM, UEMOA)

Il s'inscrit dans une démarche de constitution d'un portfolio quantitatif orienté finance de marché et gestion des risques.
