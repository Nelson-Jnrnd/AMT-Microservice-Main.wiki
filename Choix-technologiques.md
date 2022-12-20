# Microservices

Pour développer les microservices nous avons utilisés le framework Java **Spring Boot** qui nous simplifie le processus de configuration et de déploiement de l'API.

Comme discuté en cours, les deux microservices utilisent une implémentation avec le service AWS, **Rekognition** pour le **LabelDetector** et **S3** pour le **DataObject**. 

Cependant l'interface est homogène et le passage à un autre fournisseur cloud comme Google ou Microsoft est transparente tant que les nouvelles classes implémentent les interfaces *ILabelDetector/IDataObjectHelper*.

## Librairie JSON
Nous avons utilisé **Jackson** comme bibliothèque de traitement de données JSON. Ce choix est du au fait que **Jackson** est inclus par défaut dans les projets Spring Boot initialisé avec **Initializr** se qui nous a permis de gagner du temps. De plus Jackson est une librairie répandue, performante, flexible et facile à utiliser.

# Maven
Maven est un outil dont nous sommes habitués et nous avons donc décider de l'utiliser pour la production de notre logiciel. Nous l'utilisons pour importer les dépendances nécessaires, ainsi que pour une série d'action qu'il propose comme install, build et run que nous avons besoin. 

# Version Java
Nous avons développé l'application en utilisant la version 11.0.14 de Java, il s'agit de la version utilisée par Maven sur nos machines.
Pour le SDK Java Aws, nous utilisons la version [2.18.21](https://mvnrepository.com/artifact/software.amazon.awssdk/acm/2.18.21) car il s'agit de la version la plus récente.

# JUnit
JUnit est un framework de test unitaire pour Java. Nous avons choisi d'utiliser ses services pour nos tests unitaires. Nous avions déjà quelques connaissances avec ce framework, ce qui nous met plus à l'aise pour l'écriture de test.   