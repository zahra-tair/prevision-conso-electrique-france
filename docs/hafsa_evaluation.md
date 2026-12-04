# Évaluation, calibration et fiabilité (étapes 25, 27 à 32 et 41)

## Résultats
- Test 2019 (utilisé une seule fois), MAE en MW : méthode « hier » 3 105, LSTM 1 601, LightGBM 1 624. Les deux modèles sont à égalité.
- Avec 5 graines, le LSTM varie d'environ ±80 MW. La moyenne des deux modèles réduit l'erreur d'environ 10 %.

## Fourchettes
- Marge fixe de 365 MW : couverture de 73,1 % à 81,9 % (juillet à décembre 2018).
- Marge adaptative : quantile 0,8 des erreurs des 28 derniers jours connus, calculée à minuit. Avril 2020 : couverture de 63 % à 81 %.

## Stress test 2020 (Covid)
- Couverture du LSTM : 60 % en mars, 53 % en avril. En avril, « hier » bat les deux modèles. LightGBM tient mieux (8 mois sur 9).

## Test anti-fuite
- Vérifie que l'entrée précède la sortie, que les périodes sont disjointes et que la normalisation vient de 2015-2017. Aucune fuite détectée. Limite : température et jours fériés non couverts.
