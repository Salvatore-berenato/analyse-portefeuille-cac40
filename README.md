# 📊 Analyse de Portefeuille — CAC 40 (2023–2025)

**Auteur :** Salvatore Berenato
**Outils :** Python · pandas · numpy · matplotlib · seaborn · yfinance

---

## 🎯 Objectif du projet

J'avais une question simple : parmi 5 grandes entreprises françaises du CAC 40, lesquelles ont vraiment bien performé ces deux dernières années — et surtout, comment les combiner intelligemment pour avoir le meilleur rendement possible sans prendre trop de risques ?

Pour y répondre, j'ai récupéré les vraies données boursières de 2023 à 2025 et écrit un programme Python qui analyse chaque action, compare leurs performances, et simule des milliers de combinaisons pour trouver l'allocation optimale.

---

## 📈 Actions analysées

| Entreprise | Ticker | Secteur |
|---|---|---|
| Société Générale | GLE.PA | Banque |
| BNP Paribas | BNP.PA | Banque |
| AXA | CS.PA | Assurance |
| TotalEnergies | TTE.PA | Énergie |
| LVMH | MC.PA | Luxe |

---

## 🔑 Concepts clés

**Rendement** : Combien une action a rapporté sur la période, exprimé en pourcentage annuel.

**Volatilité** : À quel point le cours d'une action est instable. Plus c'est élevé, plus c'est risqué.

**Ratio de Sharpe**: Est-ce que le rendement vaut le risque pris ? Un ratio > 1 est excellent, entre 0.5 et 1 est correct.

**Corrélation** : Est-ce que deux actions bougent dans le même sens ? Mélanger des actifs peu corrélés réduit le risque global.

**Simulation Monte Carlo** : On génère 5 000 portefeuilles avec des proportions aléatoires pour trouver la meilleure combinaison possible.

**Frontière efficiente (Markowitz)** : La théorie qui montre comment combiner des actifs pour maximiser le rendement à risque égal.

---

## 📊 Résultats obtenus

### Statistiques par action (2023–2025)

| Action | Perf. Totale | Rendement Annuel | Volatilité | Ratio Sharpe |
|---|---|---|---|---|
| Société Générale | +25.1% | 15.4% | 29.2% | 0.53 |
| BNP Paribas | +23.1% | 13.4% | 24.8% | 0.54 |
| AXA | +46.2% | 20.5% | 18.5% | **1.11** |
| TotalEnergies | -3.0% | 0.8% | 21.3% | 0.04 |
| LVMH | -5.2% | 1.0% | 27.2% | 0.04 |

**Observation clé :** AXA est l'action la plus efficiente du portefeuille avec le meilleur ratio Sharpe (1.11), combinant un rendement élevé et la volatilité la plus faible du groupe. TotalEnergies et LVMH ont stagné sur la période malgré un risque significatif.

### Portefeuille optimal (Markowitz)

L'optimisation par simulation Monte Carlo identifie l'allocation suivante comme optimale :

| Action | Poids optimal |
|---|---|
| AXA | **76.8%** |
| TotalEnergies | 10.9% |
| BNP Paribas | 4.9% |
| LVMH | 4.2% |
| Société Générale | 3.4% |

- **Rendement attendu :** 17.0%
- **Volatilité attendue :** 17.1%
- **Ratio Sharpe :** 0.99

---

## 📁 Structure du projet

```
projet-portefeuille/
│
├── Analyse portefeuille.py      # Script principal
├── figure1_statistiques.png     # Graphiques : performance, rendement, volatilité, corrélation
├── figure2_markowitz.png        # Frontière efficiente et allocation optimale
└── README.md                    # Ce fichier
```

---

## ▶️ Lancer le projet

### Prérequis
```bash
pip install pandas numpy matplotlib seaborn yfinance scipy
```

### Exécution
```bash
python "Analyse portefeuille.py"
```

Les figures sont automatiquement sauvegardées dans le dossier du projet.

---

## 🖼️ Aperçu des résultats

### Figure 1 — Statistiques du portefeuille
![Statistiques](figure1_statistiques.png)

### Figure 2 — Frontière Efficiente de Markowitz
![Markowitz](figure2_markowitz.png)

---

## 🛠️ Technologies utilisées

| Outil | Usage |
|---|---|
| `pandas` | Manipulation et analyse des données |
| `numpy` | Calculs matriciels et statistiques |
| `matplotlib` / `seaborn` | Visualisation des données |
| `yfinance` | Récupération des données boursières réelles |

---

## 👤 Contact

📧 salvatore.berenato0@gmail.com
🔗 [LinkedIn](www.linkedin.com/in/salvatore-berenato-172a942b3)
