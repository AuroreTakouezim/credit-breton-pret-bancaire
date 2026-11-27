# Crédit Breton : dashboard de prêts bancaires et analyse des décisions

Refonte d'un projet Power BI (I1) en dashboard Tableau Public de 5 pages, puis analyse en Python de ce qui explique l'accord d'un prêt.

**Dashboard Tableau Public** : https://public.tableau.com/views/DashboardPretBancaire/1Accueil?:language=en-US&:display_count=n&:origin=viz_share_link


**Notebook** : `modele_accord.ipynb` 

> Les données sont fictives (banque « Crédit Breton », 6 agences en Bretagne).

![Vue d'ensemble](images/vue_ensemble.png)

## Le jeu de données

- 200 demandes de prêt, de janvier 2018 à mars 2021, dans 6 agences.
- 196 décisions prises (153 accords, 43 refus) et 4 dossiers encore en cours (mars 2021), exclus des taux d'accord.
- 5 tables Excel : demandes, agences, situation professionnelle, apport, situation familiale.

## Partie 1 : le dashboard (Tableau Public)

| Page | Question posée |
|---|---|
| Accueil | Quelle est l'histoire du dashboard ? |
| Vue d'ensemble | Combien de demandes, quel taux d'accord, quel délai ? |
| Agences & territoire | Où dépose-t-on, avec quel résultat ? |
| Profil emprunteur & risque | Qui obtient un prêt ? |
| Détail clients | Comment retrouver un dossier précis ? |

Ce que j'ai construit :
- un modèle de données avec relations entre les 5 tables ;
- des champs calculés : taux d'accord, délai de traitement, taux d'apport, âge et tranche d'âge, mensualité et taux d'endettement estimés (taux supposé de 3,5 %, modifiable avec un paramètre) ;
- 5 KPI en cartes, des filtres (année, agence, durée), des actions de filtrage entre graphiques, une navigation entre les pages ;
- le nettoyage des données : « PACS » et « Pacsé » regroupés, deux valeurs aberrantes d'enfants (30 et 20) interprétées comme des fautes de frappe pour 3 et 2, coordonnées des agences séparées en latitude et longitude.

Quelques chiffres :
- taux d'accord de 78,1 % (153 accords sur 196 décisions), délai moyen de 39,5 jours ;
- Quimper a le taux d'accord le plus bas (66,7 %), les 5 autres agences sont entre 79,4 % et 84,6 % ;
- le taux d'accord passe de 83,3 % (15 ans) à 70,0 % (25 ans), sur environ 60 à 70 décisions par durée.

## Partie 2 : qu'est-ce qui explique l'accord ? (Python)

Régression logistique et arbre de décision (scikit-learn), évalués par validation croisée 5 × 5 (l'échantillon est petit).

| Variables utilisées | AUC régression logistique | AUC arbre |
|---|---|---|
| Statut d'emploi, endettement, durée, apport | 0,871 | 0,802 |
| + régularité des revenus | 0,981 | 0,988 |
| Jeu complet (revenu, CSP, âge, ville...) | 0,990 | 0,989 |

À retenir :
- la régularité des revenus est la variable la plus utile ;
- un CDI avec revenus réguliers est toujours accordé (129 dossiers), un CDI avec revenus irréguliers jamais (20 dossiers) ;
- la règle « indépendant ou CDI avec revenus réguliers » reproduit 195 décisions sur 196.

## Limites

- 196 décisions et 43 refus seulement : les scores varient d'un découpage à l'autre.
- Des résultats aussi nets suggèrent un jeu de données construit pour l'exercice. Ils ne disent rien sur de vraies banques.
- Le taux d'endettement dépend d'un taux supposé (3,5 %), le taux réel n'est pas dans les données.
- Les modèles décrivent les données, ils ne prouvent aucune causalité.

## Lancer le notebook

```
pip install -r requirements.txt
jupyter notebook modele_accord.ipynb
```

Le fichier de données est dans `data/`.

## Outils

Tableau Public, Python (pandas, scikit-learn, matplotlib), Excel, Jupyter.
