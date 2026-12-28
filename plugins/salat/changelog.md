# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- **Horaires modifiés pour certains** : l'ajustement UOIF était toujours appliqué. Il ne l'est plus que si le champ « Ajustement UOIF » vaut `1`. Sinon, Fajr, Maghrib et Isha changent de 5 minutes. Pour garder les horaires actuels, mettre `1` et enregistrer
- Les horaires sont lus correctement quelle que soit la langue du serveur
- Les évènements du jour et du lendemain sont renseignés
- Si `itools` est absent ou ne répond pas, les valeurs précédentes sont conservées
- Les messages d'erreur s'affichent de nouveau dans l'interface avec Jeedom 4.4 et suivants

## Janvier 2020

Possibilité d'utiliser la configuration géographique de Jeedom directement (nécessite le core en 4.0.36 minimum)
