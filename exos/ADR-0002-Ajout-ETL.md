# ADR-00XX : [Title of the decision]

## Statut

Accepted

## Contexte et problème

- difficulté d'ajouter des connecteurs des différents partenaires du système
- problème de responsabilité unique sur le service backend

## Decision Drivers

- nb d'intégrations embarquées par l'ETL
- low-code: quel language
- le volume moyen des données à traiter
- RGPD / cloud act ?

## Options considérées

### Option 1 : ETL payant cloud (Talend)
**Avantages** :
- support / garanties

**Inconvénients** :
- prix
- RGPD / cloud act

### Option 2 : ETL opensource (Apache Nifi / pentaho)
**Avantages** :
- mature et largement utilisé / bonne performance => 10/100G de chargement
- communauté active et documentation abondante

**Inconvénients** :
- courbe d'apprentissage élevée
- dépendant du langage

### Option 2 : ETL opensource (full code python/rust optimisé)
**Avantages** :
- mature et largement utilisé / bonne performance => 100G/1T de chargement

**Inconvénients** :
- courbe d'apprentissage élevée
- dépendant du python
- immature
- peu d'intégrations disponibles


## Décision

[Description de la décision prise, avec les raisons principales qui ont conduit à ce choix.]

## Conséquences

### Positives

* les technologies de connecteurs sont embarqués par l'ETL
  + les devs se concentrent sur l'optimisation des traitements

### Négatives

* on a toujours des problème de latence des cnx utilisateurs en cas de pic de charge de l'ETL

### Neutres

* - ajoute un profile utilisateur pour l'ETL dans la bdd
* - gestion de secret pour l'ETL

## Liens

[Liens vers les documents de référence, les discussions, les benchmarks, etc.]