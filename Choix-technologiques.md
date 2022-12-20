# Microservices

Pour développer les microservices nous avons utilisés le framework Java **Spring Boot** qui nous simplifie le processus de configuration et de déploiement de l'API.

Comme discuté en cours, les deux microservices utilisent une implémentation avec le service AWS, **Rekognition** pour le **LabelDetector** et **S3** pour le **DataObject**. 

Cependant l'interface est homogène et le passage à un autre fournisseur cloud comme Google ou Microsoft est transparente tant que les nouvelles classes implémentent les interfaces *ILabelDetector/IDataObjectHelper*.

## Librairie JSON
Nous avons utilisé Jackson comme bibliothèque de traitement de données JSON. Ce choix est du au fait que Jackson est inclus par défaut dans les projets Spring Boot initialisé avec **Initializr** se qui nous a permis de gagner du temps. De plus Jackson est une librairie répandue, performante, flexible et facile à utiliser.