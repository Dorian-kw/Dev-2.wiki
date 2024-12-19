# Description du Script

Ce script en ligne de commande permet d'effectuer des analyses de traceroute pour des adresses IP ou des noms de domaine spécifiés dans un fichier. Il est conçu pour afficher et/ou enregistrer le chemin réseau entre l'ordinateur local et les adresses IP spécifiées. Voici ses principales fonctionnalités :

1. **Lecture des adresses IP à partir d'un fichier** (ip.txt) : Le script extrait les adresses IP listées dans un fichier dédié pour les analyser. Ce fichier peut être modifié dynamiquement en ajoutant ou supprimant des adresses.

2. **Exécution du Traceroute Progressif** : Les résultats du traceroute sont affichés en temps réel dans la console. L'utilisateur peut suivre chaque saut réseau jusqu'à la destination.

3. **Enregistrement des Résultats** : Les résultats du traceroute peuvent être sauvegardés dans un fichier spécifié par l'utilisateur grâce à une option dédiée.

4. **Gestion des Adresses IP** :
     * Ajout d'une adresse IP : Permet de compléter le fichier ip.txt avec une nouvelle adresse IP ou un nouveau domaine.
     * Suppression d'une adresse IP : Permet de retirer une adresse IP existante de la liste.

5. **Compatibilité Multi-Système** : Le script est compatible avec les environnements Windows pour l'exécution des commandes système tracert.

# Fonctionnalités Clés et Utilisation

4. **Options de Ligne de Commande** 

Le script supporte plusieurs options en ligne de commande

     - -p / --progressive : Affichage progressif des résultats du traceroute dans la console.
     - -o / --output : Spécifie un fichier où enregistrer les résultats du traceroute.
     - -a / --add : Ajoute une adresse IP ou un domaine au fichier ip.txt.
     - -r / --remove : Supprime une adresse IP ou un domaine du fichier ip.txt.

**Exemple d’Utilisation**

**Traceroute progressif avec enregistrement :** 

python main.py -p -o output.txt


**Ajouter une nouvelle adresse IP :**

python main.py -a 192.168.1.1


**Supprimer une adresse IP :**

python main.py -r 8.8.8.8


# Journalisation et Gestion des Résultats
Tous les résultats du traceroute peuvent être enregistrés dans un fichier (par exemple : output.txt). Ce fichier contient :

* Les étapes du traceroute.
* Les temps de réponse pour chaque saut réseau.
* Les messages en cas d’échec (par exemple, "Délai d'attente dépassé").




# Lien vers le Code
[Liens vers le code ](https://github.com/Dorian-kw/Dev-2/blob/Tp06---Script-Traceroute-IP/main.py) 

# Video Demo
[Lien vers la video demo](https://youtu.be/6i0u8YjlmHU)