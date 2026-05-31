# Déploiement d'un Serveur Proxy de Filtrage Applicatif avec Squid

Projet pratique consistant à concevoir, déployer et valider une solution centralisée de filtrage et d'optimisation des accès internet au sein d'un réseau local informatique.

## Objectifs du Projet
* Interception des requêtes HTTP et HTTPS des clients du réseau local.
* Blocage ciblé de domaines spécifiques comme Facebook et YouTube pour optimiser la bande passante.
* Isolation et restriction des accès aux seuls équipements du segment réseau autorisé (192.168.1.0/24).
* Validation de la conformité du serveur par des outils de diagnostic système.

## Architecture Technique
* Passerelle et Box Internet : Adresse IP 192.168.1.1
* Serveur Proxy : Machine Virtuelle Kali Linux hébergée sur Oracle VirtualBox, configurée en mode Accès par pont (Bridge).
* Machine Cliente : Système d'exploitation hôte Windows 11 configuré pour utiliser le proxy sur le port standard 3128.

## Installation et Validation Rapide

1. Installation du service sous Linux :  
[ COMMANDE ] -> sudo apt update && sudo apt install squid -y

2. Vérification de la syntaxe du fichier de configuration :  
[ COMMANDE ] -> sudo squid -k parse

3. Gestion et démarrage du démon de service :  
[ COMMANDE ] -> sudo systemctl restart squid  
[ COMMANDE ] -> sudo systemctl status squid

## Configuration du Filtrage (Fichier squid.conf)

Les Listes de Contrôle d'Accès (ACL) ont été structurées de la manière suivante :

* Définition du segment réseau local :  
[ CONFIG ] -> acl mon_reseau src 192.168.1.0/24

* Définition des domaines à restreindre :  
[ CONFIG ] -> acl sites_bloques dstdomain .facebook.com .youtube.com

* Application des politiques d'accès :  
[ CONFIG ] -> http_access deny sites_bloques  
[ CONFIG ] -> http_access allow mon_reseau  
[ CONFIG ] -> http_access deny all  
[ CONFIG ] -> http_port 3128

## Résultat du Laboratoire
Une fois le proxy activé sur le navigateur du client Windows 11 :
* Accès autorisé : La navigation vers les sites légitimes s'effectue normalement à travers le proxy.
* Accès interdit : Toute tentative de connexion vers les domaines cibles (facebook.com ou youtube.com) est interceptée par Squid et retourne une erreur HTTP 403 Forbidden, validant le succès des règles mises en œuvre.

---
*Projet réalisé dans le cadre de ma formation en Réseaux et Sécurité Informatique.*
