# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- Choix de l'adresse d'écoute du démon dans la configuration : automatique (par défaut), une adresse de la machine ou toutes les interfaces (merci cweiland)
- Docker en mode bridge : chaque ESP est reconnu si `&unitIp=%ip%` est ajouté à son « Publish template » (merci tcalmant). Les ESP déjà configurés continuent de fonctionner sans ce paramètre
- Une commande Jeedom placée dans la requête d'une action est remplacée par sa valeur, avec un bouton pour la choisir
- Les espaces, accents, `#` et `&` sont transmis correctement. Une couleur arrive maintenant complète à l'ESP, avec son `#`
- Les nouveaux appareils sont créés activés
- Une requête mal formée n'arrête plus le démon, et un appareil injoignable est signalé dans le log
- La clé API n'est plus écrite dans les logs
- Les messages d'erreur s'affichent de nouveau dans l'interface avec Jeedom 4.4 et suivants

## Version juillet 2023
Correction installation des dépendances et lancement du daemon

***
## Version septembre 2022

Ajout des nouveau modèles
