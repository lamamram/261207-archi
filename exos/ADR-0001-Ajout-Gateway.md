# ADR-00XX : [Title of the decision]

## Statut

Accepted | Rejected | Deprecated | Superseded REF

## Contexte et problème

- trop de réponses 503, 504 ...
- besoin de routage entre mobile / SPA
- rajouter simplement un peu de cache et gestion d'erreur

## Decision Drivers

- ops dans l'équipe

## Options considérées

### Option 1 : passerelle payante cloud avec (déouverte de service & agrégation)

**Avantages** :
- clé en main
- intégration facile avec les services existants (Saas)

**Inconvénients** :
- çà coute un bras
- dépendance vis-à-vis du fournisseur cloud

### Option 2 : simple passerelle open-source Nginx

**Avantages**:
- large documentation & communauté technique 

**Inconvénients** :
- responsabilité

## Décision

option 2: simple passerelle open-source Nginx car on a la compétence, que le périmètre est limité, et les usages attendus ratelimiting, routage vhost et cache et gestion d'erreur sont couverts (vanilla).

## Conséquences

### Positives

* [Conséquence positive 1]

### Négatives

* il faut séparer les comptes et les droits de la base de données, pour l'ETL et le service

### Neutres

* on décide de ne pas chiffrer dans le environnement de prod
## Liens

![alt text](adr-0001-ajout-gateway.png)


[Liens vers les documents de référence, les discussions, les benchmarks, etc.]