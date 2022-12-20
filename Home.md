Welcome to the AMT-Microservice-Main wiki!

# Microservices
## Structures
Les fichiers des microservices sont structurés de la manière suivante:
* Le code est contenu dans une package nommé **microserviceXXX**, ou XXX le nom du service (labeldetector, dataobject).
* Les couches (Controller, Service, Repository) sont tous séparées dans un package du même nom. Dans le cas de ce projet, les 2 microservices n'ont pas de couche Repository.
* Les interfaces sont à la racine du package **service** et les implémentations dans un sous-package nommé selon le service (ici aws).

## Contraintes REST
Les microservices respectent les contraintes REST à l'exception de *Cacheable* et *Code on demand*.
