# Microservices

Pour développer les microservices nous avons utilisés le framework Java **Spring Boot** qui nous simplifie le processus de configuration et de déploiement de l'API.

Comme discuté en cours, les deux microservices utilisent une implémentation avec le service AWS, **Rekognition** pour le **LabelDetector** et **S3** pour le **DataObject**. Cependant l'interface est homogène et le passage à un autre fournisseur cloud comme Google ou Microsoft est transparente tant que les nouvelles classes implémentent l'interface *ILabelDetector/IDataObjectHelper*.