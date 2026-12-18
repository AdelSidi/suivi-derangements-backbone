# Suivi des dérangements

Application web de suivi des dérangements du réseau fibre optique : liaisons backbone, clients FTTH, liaisons en cours de déploiement et coupures fibre.

Développée par Adel Sidi M'Hamed pour le service Backbone du Département Fibre Optique de RIMATEL, en Mauritanie.

> **Outil interne : le code source n'est pas publié.** Les captures ont été faites avec des données fictives.

## Aperçu

![Dérangements backbone du jour](captures/01-backbone.png)
*Rapport du jour : chaque liaison tombée, depuis combien de temps, avec sa zone, son client et sa cause.*

![Dérangements FTTH du mois](captures/02-ftth.png)
*Vue mensuelle des dérangements FTTH : nouveaux, rétablis et encore ouverts chaque jour.*

![Liaisons en cours](captures/03-liaisons.png)
*Liaisons en cours de déploiement, suivies de « Soumis » à « Terminé ».*

![Coupures fibre](captures/04-coupures.png)
*Réparation des coupures fibre : tranchée, tirage, joints, pertes mesurées et responsables.*

![Statistiques](captures/05-statistiques.png)
*Statistiques : dérangements par semaine et par cabinet, délai moyen de rétablissement.*

## Fonctionnalités

- **Dérangements backbone et FTTH** : ouverture, passage de DOWN à UP, durée de la coupure. Un dérangement non rétabli est reporté sur les jours suivants.
- **Vues jour et mois**, filtres sur tous les champs et export Excel.
- **Rapport pour le groupe WhatsApp** de l'équipe : texte prêt à copier ou image générée.
- **Liaisons en cours** : étapes génie civil, raccordement et mise en service.
- **Coupures fibre** : avancement de la tranchée et du tirage, chambres avec photos, joints, pertes en dB.
- **Analyse** : clients tombés plusieurs fois, statistiques par semaine et par cabinet.
- **Comptes individuels** et journal de toutes les modifications.
- Sauvegarde et restauration des données en JSON.

## Technologies

Python (Flask) et SQLite pour le serveur, HTML, CSS et JavaScript sans framework pour l'interface. L'application tourne sur un PC du service ou en ligne sur PythonAnywhere.
