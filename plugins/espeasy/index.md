# ESPeasy, firmware polyvalent pour les ESP8266

ESPeasy est un firmware pour les différents types d’ESP8266.

Une fois chargé, vous disposez d’une page web d’administration qui permet de configurer les capteurs/actionneurs de l’ESP en live et aussi son interaction avec un logiciel de domotique

## Que fait le plugin Jeedom pour ESPeasy

Le plugin facilite l’utilisation d’ESPeasy avec Jeedom.

En revanche, il offre une URL unique à renseigner pour tous les ESP8266 et la création des équipements à la volée avec leurs capteurs. Les actionneurs sont ajoutés en saisissant juste leur ID et valeur.

## Références ESPeasy

Site ESPeasy : [https://www.letscontrolit.com/wiki/index.php/ESPEasy](https://www.letscontrolit.com/wiki/index.php/ESPEasy)

# Configuration du plugin

## Installation du plugin

Après installation et activation du plugin, l'installation des dépendances se lance.

Le démon lancé, la page du plugin indique les 3 informations à renseigner dans vos modules ESPeasy, il n’y a pas de configuration à faire pour les capteurs.

### Adresse d'écoute du démon

Par défaut (« Automatique »), le démon écoute sur l'adresse interne de Jeedom. Si la machine a plusieurs interfaces réseau, on peut choisir une autre adresse, ou « Toutes les interfaces ».

Il faut relancer le démon après un changement.

## Configuration des modules

**Il faut éditer la page controllers**

Rendez vous sur la page de configuration de l'ESPeasy et dans l'onglet controllers

**Editer les valeurs avec celles fournies par le plugin**

Il est nécessaire également que les capteurs aient un device renseigné, même si pour Jeedom il ne sert à rien, donc si rien ne remonte, n’oubliez pas de le saisir dans l’onglet "device"

Le « Publish template » à saisir est :

`device=%sysname%&taskid=%id%&cmd=%valname%&value=%value%&unitIp=%ip%`

Les ESP sont reconnus par leur adresse IP : il faut donc une adresse fixe ou réservée pour chacun.

## Jeedom dans Docker en mode bridge

* choisir « Toutes les interfaces » dans la configuration du plugin et publier le port 8121 du conteneur

* vérifier que le « Publish template » de chaque ESP contient bien `&unitIp=%ip%`, sinon tous les ESP sont vus avec la même adresse

* si un équipement a déjà été créé avec l'adresse de Docker, la remplacer par celle de l'ESP, puis lancer une inclusion pour les autres

## Commandes action

La requête est la commande envoyée à l'ESP, par exemple `gpio,12,1`.

On peut y insérer la valeur d'une commande Jeedom avec le bouton à droite du champ, par exemple `oledframedcmd,2,#[Salon][Sonde][Température]#`.

# FAQ

Est-ce que le plugin utilise le Cloud ?

> Non, les communications se font via HTTP directement des ESP à Jeedom

# Troubleshoting

Comment se créer mes équipements?

> A l’envoi d’informations par l’ESP

Vos ESPeasy ne remontent pas dans le plugin

> Vérifier que la configuration réseau interne de votre Jeedom est bien configurée avec une adresse IP et non DNS. L'adresse saisie dans l'ESP doit être celle affichée dans la configuration du plugin.

## Changelog

[Voir la page dédiée](changelog.md).
