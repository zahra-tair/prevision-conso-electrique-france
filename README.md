# Prévision probabiliste de la consommation électrique de la France

Projet de module Deep Learning, Master BD2C, FSAC (groupe 17).

## Objectif
Prévoir, la veille, la consommation électrique horaire de la France pour les 24 heures suivantes (J+1), avec une fourchette d'incertitude (quantiles P10, P50, P90).

## Schéma du projet

```mermaid
flowchart TD
    A["Données OPSD<br/>299 colonnes, 2015-2020"] --> B["Nettoyage<br/>50 375 heures, 6 colonnes"]
    B --> C["Découpage chronologique<br/>Entraînement 2015-2017<br/>Validation 2018<br/>Test 2019<br/>Stress 2020"]
    C --> D["Fenêtres<br/>168 h en entrée, 24 h en sortie"]
    D --> E["LSTM<br/>quantiles P10, P50, P90"]
    D --> F["LightGBM<br/>quantiles P10, P50, P90"]
    M["Météo<br/>3 scénarios A, B, C"] --> E
    M --> F
    H["Jours fériés"] --> E
    H --> F
    E --> G["Moyenne des deux modèles"]
    F --> G
    G --> I["Marge adaptative<br/>fourchette calibrée"]
    I --> J["Évaluation<br/>test 2019 et stress test 2020"]
    I --> K["Batterie virtuelle<br/>coût de l'erreur"]
    I --> L["Interface Gradio"]
```

## Données
Open Power System Data (OPSD), fichier `time_series_60min_singleindex.csv`, 2015-2020, une ligne par heure (UTC). 6 colonnes gardées : consommation, solaire et éolien de la France et de l'Allemagne. Cible : consommation de la France.

## Méthode
1. **Découpage chronologique** : entraînement 2015-2017, validation 2018, test 2019 (utilisé une seule fois), stress test 2020 (Covid). Normalisation calculée sur 2015-2017 seulement.
2. **Fenêtres** : 168 h en entrée (12 variables), 24 h en sortie.
3. **Modèles** : LSTM (PyTorch) et LightGBM, avec la perte pinball. Le modèle final est la moyenne des deux.
4. **Météo** : A sans météo, B température passée (réaliste), C température passée et future (borne haute).
5. **Jours fériés** : un indicateur par heure à prédire.
6. **Marge adaptative** : quantile 0,8 des erreurs des 28 derniers jours connus, calculée à minuit.
7. **Batterie virtuelle** : 1 000 MW, 3 000 MWh, rendement 95 % (hypothèses). Stratégies : Hier, P50, Prudente.
8. **Interface Gradio** : prévision d'un jour et simulateur de batterie.

## Résultats principaux (test 2019)
| Méthode | Erreur absolue moyenne |
|---|---|
| « Hier » (méthode simple) | 3 105 MW |
| Modèle final (moyenne, avec fériés, scénario B) | 1 225 MW |

Le modèle fait environ 2,5 fois moins d'erreur, soit environ 2,3 % de la consommation. Le LSTM et LightGBM sont à égalité ; leur moyenne est meilleure que chacun. Face au choc du Covid (2020), le modèle se dégrade : limite mesurée.

## Limites
Scénario C = borne haute ; batterie virtuelle (hypothèses) ; température observée et non prévue ; France seule ; test anti-fuite non étendu à la température et aux jours fériés.

## Contenu du dépôt
- `notebooks/smart_grid_complet.ipynb` : le notebook complet (Google Colab).

## Comment reproduire
Ouvrir le notebook dans Google Colab (GPU conseillé pour le LSTM) et exécuter les cellules dans l'ordre. Les données OPSD sont téléchargées depuis le site du projet Open Power System Data.

## Fichiers volumineux
Les fichiers `.npz`, `.pt`, `.joblib` et `data_propre.csv` ne sont pas dans le dépôt (limite de 100 Mo). Ils se régénèrent en exécutant le notebook.
