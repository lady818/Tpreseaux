# TP Réseaux : SSH, RDP, VNC et noVNC

> Version Markdown allégée du PDF fourni. Les captures sont enregistrées séparément dans `images/` afin d’éviter les images base64 qui rendent le fichier trop volumineux.

Université Cheikh Anta Diop

École supérieure polytechnique
Département génie logiciel
Année scolaire 2026-2027
Licence en Génie Logiciel et Système d’Information (GLSI B, 3éme année)
Services Réseaux Avancés
TP : ssh, Configuration et Utilisation de Remote Desktop Protocol (RDP) et Configuration
et Utilisation de VNC et NoVNC

Mame Sadio Guissé
Sokhna Salimata Ogo Seck

Rendu le 25 /11/2026


![Capture de la page 1, image 1](images/page-01-capture-01.png)

SSH

Objectif du TP

Comprendre comment utiliser SSH (Secure Shell) pour sécuriser l'accès à une machine distante.
Durant ce tp nous verrons l’installation d'un serveur OpenSSH, la connexion depuis un client,
l’authentification par paire de clés et l’utilisation d'un tunnel SSH pour faire transiter d'autres
protocoles (HTTP, MySQL/MariaDB).

Environnement de travail

Le TP a été réalisé sur deux machines virtuelles Ubuntu 26.10 hébergées sous UTM (macOS),
reliées par le réseau partagé 192.168.64.0/24.

Serveur SSH (serveur-QEMU-Virtual-Machine) : 192.168.64.3, utilisateur serveur

Client Linux (mame-sadio-QEMU-Virtual-Machine) : 192.168.64.2, utilisateur mame-sadio

1. Installation de SSH sur le serveur

Sur la machine serveur, on installe le paquet openssh-server, puis on active le service au
démarrage et on le lance

Vérification que le port 22 est ouvert
La commande ss -tlnp liste les ports TCP en écoute. Le démon sshd écoute bien sur le port 22
(IPv4 0.0.0.0:22 et IPv6 [::]:22), et le pare-feu ufw est inactif, il ne bloque donc pas les
connexions

2. Connexion SSH depuis le client

Depuis la machine cliente, on vérifie d'abord la connectivité réseau avec le serveur :


![Capture de la page 3, image 1](images/page-03-capture-01.png)
![Capture de la page 3, image 2](images/page-03-capture-02.png)
![Capture de la page 3, image 3](images/page-03-capture-03.png)

On se connecte ensuite avec la commande :

ssh username@adresse_ip_du_serveur
ssh serveur@192.168.64.3

Sans clé, le serveur demande le mot de passe de l'utilisateur cible :

Une fois authentifié, on obtient un shell sur le serveur : l'invite de commande devient
serveur@serveur-QEMU-Virtual-Machine.

Lors de la toute première connexion, le client affiche l'empreinte (fingerprint) de la clé du
serveur et demande de la confirmer ensuite elle est enregistrée dans ~/.ssh/known_hosts. Cela
protège contre les attaques de type “homme du milieu” lors des connexions suivantes.


![Capture de la page 4, image 1](images/page-04-capture-01.png)
![Capture de la page 4, image 2](images/page-04-capture-02.png)
![Capture de la page 4, image 3](images/page-04-capture-03.png)

3. Configuration des clés SSH

3.1 Génération de la paire de clés sur le serveur

ssh-keygen -t rsa: commande qui génère deux fichiers dans ~/.ssh : la clé privée id_rsa (qui doit
rester secrète) et la clé publique id_rsa.pub (que l'on peut distribuer)

3.2 Vérification de la présence du fichier

3.3 Contenu du répertoire .ssh

3.4 Copie de la clé publique du serveur sur le client

Le serveur est à l'adresse 192.168.64.3 et le client Linux à l'adresse 192.168.64.2. Depuis le
serveur, on envoie la clé publique dans le répertoire personnel de l'utilisateur du client avec:scp
id_rsa.pub mame-sadio@192.168.64.2:/home/mame-sadio


![Capture de la page 5, image 1](images/page-05-capture-01.png)
![Capture de la page 5, image 2](images/page-05-capture-02.png)
![Capture de la page 5, image 3](images/page-05-capture-03.png)

3.5 Vérification sur le client

Sur le client, on vérifie la présence du fichier id_rsa.pub dans /home/mame-sadio. Pour que sshd
l'accepte, la clé publique est ajoutée au fichier ~/.ssh/authorized_keys (c'est ce que fait
automatiquement ssh-copy-id) :

3.6 Test de connectivité sans mot de passe

Depuis le serveur, on se connecte au client : aucun mot de passe n'est demandé, l'authentification
se fait par la paire de clés.


![Capture de la page 6, image 1](images/page-06-capture-01.png)
![Capture de la page 6, image 2](images/page-06-capture-02.png)

4. Tunnel SSH en ligne de commande

Le principe consiste à établir un tunnel construit avec le protocole SSH entre un client et un
serveur pour faire transiter d'autres protocoles (HTTP, FTP, MySQL…). Toutes les données
passent ainsi, chiffrées, par un seul port autorisé : le port 22.

4.1 Mise en place d'un serveur Web et d'une base de données

Sur le serveur, on installe Apache et MariaDB, puis on crée une base de test “tp_ssh” contenant
une table etudiants :


![Capture de la page 7, image 1](images/page-07-capture-01.png)
![Capture de la page 7, image 2](images/page-07-capture-02.png)
![Capture de la page 7, image 3](images/page-07-capture-03.png)

4.2 Tunnel vers le serveur Web

Depuis le client, on crée le tunnel vers le serveur SSH :

ssh -L 1024:127.0.0.1:80 serveur@192.168.64.3

● -L 1024 : le port 1024 de la machine locale (client) est redirigé…
● 127.0.0.1:80 : …vers le port 80 de l'adresse 127.0.0.1 à travers la connexion SSH chiffrée.

Le port 1024 est alors en écoute sur le client, et la page web du serveur est accessible via http://
localhost:1024 :

Dans un navigateur, l'adresse http://localhost:1024 affiche la page :

4.3 Tunnel vers la base de données

On procède de la même façon pour MariaDB, en redirigeant le port local 3307 vers le port 3306
du serveur (-f : passe en arrière-plan, -N : n'exécute aucune commande, uniquement le tunnel) :


![Capture de la page 8, image 1](images/page-08-capture-01.png)
![Capture de la page 8, image 2](images/page-08-capture-02.png)
![Capture de la page 8, image 3](images/page-08-capture-03.png)

ssh -fN -L 3307:127.0.0.1:3306 serveur@192.168.64.3
mariadb -h 127.0.0.1 -P 3307 -u tpuser -p tp_ssh

sans tunnel, la connexion directe au port 3306 du serveur est refusée :

Conclusion

Ce TP nous a permis de :

● installer et vérifier un serveur OpenSSH (service actif, port 22)
● nous connecter à une machine distante de façon chiffrée avec la commande ssh
utilisateur@adresse
● remplacer l'authentification par mot de passe par une authentification par paire de clés RSA,
plus sûre et sans saisie de mot de passe
● utiliser SSH comme tunnel (redirection de port locale -L) pour faire transiter de façon
sécurisée les protocoles HTTP et MySQL par un seul port autorisé, y compris vers des
services qui ne sont pas exposés sur le réseau


![Capture de la page 9, image 1](images/page-09-capture-01.png)
![Capture de la page 9, image 2](images/page-09-capture-02.png)

Configuration et utilisation de Remote Desktop Protocol
(RDP)

Introduction
Le protocole RDP (Remote Desktop Protocol) permet d’accéder à distance à l’interface
graphique d’une machine Windows et de contrôler ses applications, ses fichiers et ses paramètres
système.
L’objectif de ce TP est de configurer un serveur RDP sous Windows, d’établir une connexion
depuis une machine cliente et de vérifier le bon fonctionnement du service.

Environnement de travail

Les manipulations des trois premières parties ont été réalisées à l’aide de trois machines
virtuelles sous UTM. Une machine virtuelle supplémentaire sous VirtualBox a été utilisée pour la
réalisation de la partie 4.

Caractéristique Serveur RDP Client Windows Client Linux

Système Windows 11 Windows 11 Ubuntu
d’exploitation Professionnel 24H2 Professionnel 24H2

Adresse IPv4 192.168.64.6 192.168.64.7 192.168.64.4

Nom de la WIN-M8EJSC1AOKS RDP-CLIENT vm3
machine

Logiciel utilisé Bureau à distance Connexion Bureau à Remmina 1.4.40
Windows distance

Port RDP 3389 — —

Hyperviseur UTM UTM UTM

Partie 1 : Activer le Bureau à distance sur le serveur Windows
Étape 1 : Vérification de la version de Windows
L’utilisation de Windows comme serveur RDP nécessite une édition Professionnel, Enterprise ou
Education. La machine virtuelle utilisée dispose de Windows 11 Professionnel, version 24H2,
compatible avec cette fonctionnalité.

Étape 2 : Activation du Bureau à distance

Nous avons activé le Bureau à distance depuis les paramètres système de Windows.
L’authentification au niveau du réseau (NLA) a été maintenue afin d’exiger l’authentification de
l’utilisateur avant l’établissement de la session distante.


![Capture de la page 11, image 1](images/page-11-capture-01.jpg)

L’identification de la machine serveur et de son adresse IP permet au client de localiser le
serveur RDP sur le réseau.

Étape 3 : Configuration de l’accès des utilisateurs

Le compte rdpadmin dispose déjà des droits nécessaires pour accéder au Bureau à distance. Il
n’est donc pas nécessaire de l’ajouter manuellement à la liste des utilisateurs autorisés.


![Capture de la page 12, image 1](images/page-12-capture-01.jpg)
![Capture de la page 12, image 2](images/page-12-capture-02.jpg)

Étape 4 : Vérification des paramètres du pare-feu

Les règles de trafic entrant associées au Bureau à distance doivent autoriser les communications
nécessaires au fonctionnement du protocole RDP.
Les règles TCP et UDP du Bureau à distance sont activées. Les règles WebSocket restent
désactivées, car elles ne sont pas nécessaires à la connexion RDP classique utilisée dans ce TP.

Vérification du fonctionnement du service RDP
Le service TermService, responsable des services Bureau à distance, est en cours d’exécution. Le
serveur est également en écoute sur le port TCP 3389, en attente de connexions entrantes.


![Capture de la page 13, image 1](images/page-13-capture-01.jpg)
![Capture de la page 13, image 2](images/page-13-capture-02.jpg)

Partie 2 : Connexion au serveur RDP depuis un client Windows

Préparation de l’environnement
Le matériel utilisé étant un Mac Apple Silicon, nous avons utilisé UTM pour virtualiser deux
machines Windows. Une machine virtuelle Windows existante a été clonée afin de disposer d’un
serveur (RDP-SERVER) et d’un client (RDP-CLIENT).
Les deux machines ont été configurées en mode réseau partagé. L’adresse MAC de la machine
cliente a été modifiée afin d’éviter les conflits liés au clonage.


![Capture de la page 14, image 1](images/page-14-capture-01.jpg)
![Capture de la page 14, image 2](images/page-14-capture-02.jpg)

Configuration réseau des machines
Les adresses IPv4 obtenues sont les suivantes :
● Serveur Windows : 192.168.64.6
● Client Windows : 192.168.64.7

La machine cliente a été renommée RDP-CLIENT afin de la distinguer du serveur.


![Capture de la page 15, image 1](images/page-15-capture-01.jpg)
![Capture de la page 15, image 2](images/page-15-capture-02.jpg)
![Capture de la page 15, image 3](images/page-15-capture-03.jpg)

Vérification de la connectivité réseau
Le test ICMP n’a reçu aucune réponse. Cependant, le test de connectivité TCP confirme que le
port 3389 est accessible depuis la machine cliente. L’absence de réponse au ping ne constitue
donc pas un obstacle à la connexion RDP.

Étape 1 : Ouverture de l’outil de connexion Bureau à distance
Sur la machine cliente Windows, nous avons lancé l’application Connexion Bureau à distance,
qui permet d’accéder à l’interface graphique d’un ordinateur distant.
Étape 2 : Saisie des informations de connexion

Nous avons renseigné l’adresse IP du serveur (192.168.64.6) ainsi que les identifiants du compte
local rdpadmin.


![Capture de la page 16, image 1](images/page-16-capture-01.jpg)

Problème d’authentification rencontré
Lors des premières tentatives, un problème d’authentification a été rencontré malgré
l’accessibilité du service RDP.
Après plusieurs vérifications, notamment la consultation du journal de sécurité Windows, nous
avons constaté que les deux machines possédaient des identifiants de sécurité (SID) identiques à
la suite du clonage.
Nous avons donc utilisé l’utilitaire Sysprep pour généraliser la machine cliente. Une première
tentative a échoué en raison de mises à jour Windows en attente. Après redémarrage, la
généralisation a été effectuée avec succès, suivie d’une reconfiguration du système.
La vérification des SID a ensuite confirmé que les deux machines possédaient des identifiants
distincts.


![Capture de la page 17, image 1](images/page-17-capture-01.jpg)

Certificat du serveur
Lors de la nouvelle tentative de connexion, Windows a présenté un avertissement relatif au
certificat de sécurité du serveur, celui-ci n’étant pas reconnu par une autorité de certification de
confiance. Dans le cadre de notre environnement de test, le certificat a été accepté afin de
poursuivre la connexion.

Étape 3 : Gestion des options de connexion
L’outil Connexion Bureau à distance permet, à travers le bouton « Afficher les options », de
personnaliser plusieurs paramètres :
● Affichage : résolution et profondeur de couleur.
● Ressources locales : partage du son, du presse-papiers et des lecteurs locaux.
● Expérience : adaptation de la qualité de connexion à la bande passante disponible.

Étape 4 : Prise de contrôle à distance

Établissement de la connexion distante
La connexion au serveur Windows depuis la machine cliente Windows a été établie avec succès
après la généralisation du système client.


![Capture de la page 18, image 1](images/page-18-capture-01.jpg)

Vérification de la session distante
La vérification du nom de la machine, du compte utilisateur et de l’adresse IP confirme que nous
sommes bien connectés au serveur Windows par l’intermédiaire du protocole RDP.

Test d’interaction avec les applications et les fichiers
Afin de vérifier la prise de contrôle effective du serveur, nous avons ouvert le Bloc-notes depuis
la session distante et créé un fichier nommé test_rdp.txt.


![Capture de la page 19, image 1](images/page-19-capture-01.jpg)
![Capture de la page 19, image 2](images/page-19-capture-02.jpg)

Vérification des modifications côté serveur
Après déconnexion du client RDP, nous avons accédé directement à la machine virtuelle RDP-
SERVER afin de vérifier la présence du fichier créé à distance.

Le fichier a bien été enregistré sur le serveur, ce qui confirme le bon fonctionnement de la
connexion RDP entre les deux machines Windows.


![Capture de la page 20, image 1](images/page-20-capture-01.jpg)
![Capture de la page 20, image 2](images/page-20-capture-02.jpg)

Partie 3 : Connexion au serveur RDP depuis un client Linux
Étape 1 : Installation d’un client RDP

Remmina est un logiciel permettant d’accéder à des machines distantes depuis un environnement
Linux. Il prend notamment en charge le protocole RDP grâce à son module dédié.
Son installation sous Ubuntu s’effectue à l’aide des commandes suivantes :
sudo apt update
sudo apt install remmina remmina-plugin-rdp
La version installée sur notre machine cliente est Remmina 1.4.40.

Étape 2 : Lancement de Remmina et configuration de la connexion

Vérification de la connectivité réseau
Avant d’établir la connexion distante, nous avons vérifié l’accessibilité du serveur depuis la
machine cliente.
Le test ICMP réalisé avec ping n’a reçu aucune réponse. Cela peut s’expliquer par le filtrage des
requêtes ICMP par le pare-feu Windows.
Cependant, le test de connectivité TCP réalisé avec Netcat confirme que le port 3389 est
accessible depuis Ubuntu. L’absence de réponse au ping ne constitue donc pas un obstacle à la
connexion RDP.


![Capture de la page 21, image 1](images/page-21-capture-01.jpg)
![Capture de la page 21, image 2](images/page-21-capture-02.jpg)

Configuration du profil de connexion
Un profil de connexion nommé RDP-SERVER a été créé dans Remmina avec les paramètres
suivants :

Certificat du serveur
Lors de la première connexion, Remmina présente le certificat du serveur Windows. Les
informations affichées indiquent qu’il s’agit d’un certificat auto-signé, ce qui explique la
demande de confirmation affichée par le client.
Dans le cadre de notre environnement de test, le certificat a été accepté afin de poursuivre la
connexion.


![Capture de la page 22, image 1](images/page-22-capture-01.jpg)
![Capture de la page 22, image 2](images/page-22-capture-02.jpg)

Étape 3 : Test de la connexion

Établissement de la connexion distante
La connexion au serveur Windows depuis Ubuntu a été établie avec succès. Remmina permet
désormais d’accéder à l’interface graphique du serveur et d’interagir avec ses applications et ses
paramètres système.

Vérification de la session distante
La présence d’une session rdp-tcp#0 à l’état actif, associée au compte rdpadmin, confirme que
l’utilisateur est connecté au serveur par l’intermédiaire du protocole RDP.


![Capture de la page 23, image 1](images/page-23-capture-01.jpg)
![Capture de la page 23, image 2](images/page-23-capture-02.jpg)

Analyse de la connexion côté serveur
L’état ESTABLISHED confirme l’existence d’une connexion TCP active entre le serveur
Windows et la machine cliente Ubuntu.
Le serveur utilise le port 3389, tandis que le client utilise le port dynamique 41684.

Analyse de la connexion côté client
La connexion observée depuis Ubuntu correspond à celle identifiée sur le serveur Windows. Elle
est associée au processus Remmina, ce qui confirme l’utilisation effective du protocole RDP par
le logiciel client.

Déconnexion de la session distante
Après la fermeture de la connexion depuis Remmina, aucune connexion TCP active sur le port
3389 n’est observée côté client.
La déconnexion met fin à la communication réseau sans nécessiter l’arrêt du serveur Windows.


![Capture de la page 24, image 1](images/page-24-capture-01.jpg)
![Capture de la page 24, image 2](images/page-24-capture-02.jpg)
![Capture de la page 24, image 3](images/page-24-capture-03.jpg)

Reconnexion au serveur
Une nouvelle connexion depuis Remmina permet de retrouver la session précédemment ouverte.
L’identifiant de session reste identique, ce qui illustre la distinction entre la déconnexion du
client RDP et la fermeture de la session utilisateur.

Partie 4 : Activation du service RDP sous VirtualBox pour accès
à une machine

Cette partie du TP concerne l’activation du serveur d’affichage distant intégré à VirtualBox,
appelé VRDE (VirtualBox Remote Desktop Extension). Contrairement aux manipulations
précédentes, le service RDP est fourni directement par l’hyperviseur et non par le système
d’exploitation invité.

Préparation de l’environnement
Notre environnement de travail reposant initialement sur UTM, nous avons installé VirtualBox
sur notre Mac Apple Silicon afin de réaliser cette partie du TP.
L’installation de l’Oracle VirtualBox Extension Pack permet de disposer des fonctionnalités
nécessaires à l’utilisation du serveur d’affichage distant VRDE.


![Capture de la page 25, image 1](images/page-25-capture-01.jpg)

Une nouvelle machine virtuelle nommée VRDE-SERVER a été créée sous VirtualBox à partir
d’une image ISO d’Ubuntu 25.10 ARM64. La machine cliente Windows RDP-CLIENT,
précédemment configurée sous UTM, a été réutilisée pour établir la connexion distante.

Activation et configuration du serveur d’affichage distant
Dans les paramètres de la machine virtuelle VRDE-SERVER, nous avons accédé à la rubrique
Display, puis à l’onglet Remote Display afin d’activer le serveur d’affichage distant.
Les paramètres utilisés sont les suivants :
● Port du serveur : 3389.
● Méthode d’authentification : Null.


![Capture de la page 26, image 1](images/page-26-capture-01.jpg)
![Capture de la page 26, image 2](images/page-26-capture-02.jpg)

La méthode d’authentification Null permet d’établir une connexion sans fournir d’identifiants.
Cette configuration est utilisée uniquement dans le cadre de notre environnement de test et n’est
pas recommandée en production.
Après validation des paramètres, nous avons démarré la machine virtuelle.

Identification de l’adresse IP de la machine physique
Le serveur VRDE étant fourni par VirtualBox, la connexion distante s’effectue à partir de
l’adresse IP de la machine physique et non de celle du système invité.
L’adresse IP utilisée pour accéder au Mac depuis la machine cliente Windows est 192.168.64.1.


![Capture de la page 27, image 1](images/page-27-capture-01.jpg)
![Capture de la page 27, image 2](images/page-27-capture-02.jpg)

Vérification du fonctionnement du serveur VRDE
Nous avons vérifié que le serveur d’affichage distant est actif et en écoute sur le port TCP 3389.

Depuis la machine cliente Windows, un test de connectivité TCP a ensuite été effectué vers
l’adresse 192.168.64.1 sur le port 3389.
Le résultat TcpTestSucceeded: True confirme que le serveur VRDE est accessible depuis la
machine cliente.


![Capture de la page 28, image 1](images/page-28-capture-01.jpg)
![Capture de la page 28, image 2](images/page-28-capture-02.jpg)
![Capture de la page 28, image 3](images/page-28-capture-03.jpg)

Connexion depuis un client Windows
Sur la machine cliente RDP-CLIENT, nous avons lancé l’application Connexion Bureau à
distance et renseigné l’adresse de la machine physique suivie du port du serveur VRDE :
192.168.64.1:3389.

Lors de l’établissement de la connexion, Windows a présenté un avertissement relatif au
certificat de sécurité du serveur. Dans le cadre de notre environnement de test, nous avons
accepté ce certificat afin de poursuivre la connexion.


![Capture de la page 29, image 1](images/page-29-capture-01.jpg)
![Capture de la page 29, image 2](images/page-29-capture-02.jpg)

La connexion distante a été établie avec succès. L’interface graphique de la machine virtuelle
Ubuntu hébergée sous VirtualBox est désormais accessible depuis la machine Windows hébergée
sous UTM.

Ajustement des paramètres d’affichage
Lors de la première connexion, une partie de l’interface graphique d’Ubuntu était tronquée en
raison des paramètres d’affichage.
Nous avons ajusté les paramètres d’affichage du système invité et la résolution demandée par le
client RDP afin de visualiser correctement l’ensemble de l’interface distante.

Test de prise de contrôle à distance
Afin de vérifier que la connexion permet non seulement de visualiser la machine virtuelle, mais
également de la contrôler, nous avons modifié la langue de l’interface d’installation d’Ubuntu
depuis le client RDP Windows.
La langue française a été sélectionnée directement depuis la session distante.


![Capture de la page 30, image 1](images/page-30-capture-01.jpg)

Vérification des modifications côté VirtualBox
En accédant directement à la console de la machine virtuelle VRDE-SERVER depuis
VirtualBox, nous avons constaté que la modification effectuée à distance était également visible
sur celle-ci.


![Capture de la page 31, image 1](images/page-31-capture-01.jpg)
![Capture de la page 31, image 2](images/page-31-capture-02.jpg)

Cette manipulation confirme le bon fonctionnement du serveur VRDE et la prise de contrôle
effective de la machine virtuelle à distance.
L’accès à l’interface d’installation d’Ubuntu démontre également que le serveur VRDE
fonctionne indépendamment du système d’exploitation invité, sans nécessiter l’installation ou
l’activation d’un service RDP au sein de celui-ci.

Conclusion
Ce TP nous a permis de :
● Configurer et activer le service RDP sous Windows.
● Gérer les droits d’accès des utilisateurs et les règles du pare-feu.
● Établir une connexion distante depuis des clients Windows et Linux.
● Vérifier le fonctionnement du service RDP et analyser les connexions TCP sur le port
3389.
● Comprendre la gestion des sessions distantes à travers les tests de déconnexion et de
reconnexion.
● Configurer le serveur d’affichage distant VRDE sous VirtualBox et contrôler une
machine virtuelle à distance.
● Distinguer l’accès distant fourni par le système d’exploitation de celui fourni directement
par l’hyperviseur.

Configuration et Utilisation de VNC et NoVNC

Objectif :

Configurer un serveur VNC sur une machine Linux pour permettre une prise de contrôle distante
sécurisée et efficace.

Pré-requis

Une machine Linux qui servira de serveur VNC.
Une machine cliente (Windows, Linux, ou macOS) pour se connecter au serveur VNC.
Accès administrateur sur la machine serveur.

Partie 1 : Installation et Configuration du Serveur VNC

1. Mise à jour de la machine :
Connectons-nous à la machine serveur et mettons la à jour.

2. Installation du Serveur VNC :
Installons TigerVNC:


![Capture de la page 33, image 1](images/page-33-capture-01.png)

3. Configuration de l’Environnement de Bureau :
Installons l'environnement de bureau

4. Initialisation du Serveur VNC :
Démarrons le serveur VNC pour créer une configuration initiale

Le port est 5901

5. Arrêter le Serveur pour Configuration Avancée :
Arrêtons le serveur VNC pour configurer les fichiers de démarrage

6. Personnaliser le Fichier de Configuration :


![Capture de la page 34, image 1](images/page-34-capture-01.png)
![Capture de la page 34, image 2](images/page-34-capture-02.png)
![Capture de la page 34, image 3](images/page-34-capture-03.png)
![Capture de la page 34, image 4](images/page-34-capture-04.png)

Éditons le fichier de configuration du VNC pour spécifier l’environnement de bureau:

rendons le exécutable:

7. Relancer le Serveur VNC :
Démarrons le serveur VNC pour appliquer les nouvelles configurations.

Partie 2 : Connexion depuis une Machine Cliente

Le Mac hôte (192.168.64.1) sert de client. Il s'est connecté au serveur 192.168.64.3:5901 et a
piloté le bureau XFCE à distance.

1. Installation du Client VNC sur la Machine Cliente :
Téléchargons un client VNC sur la machine cliente. Les clients populaires


![Capture de la page 35, image 1](images/page-35-capture-01.png)
![Capture de la page 35, image 2](images/page-35-capture-02.png)
![Capture de la page 35, image 3](images/page-35-capture-03.png)

incluent RealVNC Viewer, TigerVNC Viewer, ou Remmina pour Linux.

2. Connexion au Serveur VNC :
Entrons l'adresse IP du serveur suivie du port. Aprés connexion voici ce que recoit le client

3. Test de la Connexion :
Une fois connecté, nous voyons que l'environnement de bureau du serveur apparaît sur votre
écran.


![Capture de la page 36, image 1](images/page-36-capture-01.png)
![Capture de la page 36, image 2](images/page-36-capture-02.png)
![Capture de la page 36, image 3](images/page-36-capture-03.png)

Testons maintenant les interactions, comme l'ouverture de fichiers, l'accès aux paramètres,
ou le lancement d’applications pour vous assurer que le VNC fonctionne correctement

Partie 3 : Sécurisation de la Connexion VNC avec un Tunnel SSH
1. Configuration du Tunnel SSH :
Pour sécuriser la connexion VNC, il est recommandé d'utiliser un tunnel SSH
pour chiffrer le trafic. Sur la machine cliente, ouvrons un terminal et exécutons en remplaçant
user et serveur_ip par le nom d’utilisateur et l’adresse IP du serveur :

sur le mac: La capture montre trois résultats:
- L'accès direct 192.168.64.3:5901 est désormais refusé
- Le processus ssh écoute sur 127.0.0.1:5901 du Mac
- La connexion VNC passe par ce port local


![Capture de la page 37, image 1](images/page-37-capture-01.png)
![Capture de la page 37, image 2](images/page-37-capture-02.png)

Cette commande crée un tunnel sécurisé entre le port 5901 du client et le serveur, en chiffrant le
trafic VNC.
2. Connexion au Serveur VNC via le Tunnel :
Dans le client VNC, connectons nous à localhost:5901 au lieu de l'adresse IP du serveur. Et
l’écran qu’on voit cest bien le bureau du serveur

3. Vérification du Chiffrement :
Journaux SSH : chaque ouverture de tunnel apparaît comme une connexion SSH authentifiée par
clé depuis 192.168.64.1.


![Capture de la page 38, image 1](images/page-38-capture-01.png)
![Capture de la page 38, image 2](images/page-38-capture-02.png)
![Capture de la page 38, image 3](images/page-38-capture-03.png)

Sur le port 22 pendant la connexion via le tunnel : les données sont illisibles et grep -c RFB
renvoie 0:

Ce TP nous a permis de nous familiariser avec VNC, en couvrant à la fois l’installation, la
configuration, et les aspects de sécurité, tout en favorisant une bonne pratique du contrôle
distant sécurisé sous Linux.

Mise en Place d’un Accès noVNC pour le Contrôle à
distance via un Navigateur Web

Objectif :

Configurer un accès à un serveur VNC via noVNC pour permettre une prise de
contrôle à distance sécurisée et accessible depuis un navigateur.

Pré-requis

Une machine Linux qui servira de serveur VNC avec un environnement de bureau installé.
Accès administrateur à la machine serveur.


![Capture de la page 39, image 1](images/page-39-capture-01.png)

noVNC et un serveur VNC (par exemple, TigerVNC) installés sur le serveur.

Étape 1 : Installation du Serveur VNC et de noVNC

1. Mise à jour du système

2. Installation du Serveur VNC
VNC est deja presente
3. Installation de noVNC
Clonons le dépôt noVNC depuis GitHub dans un répertoire


![Capture de la page 40, image 1](images/page-40-capture-01.png)
![Capture de la page 40, image 2](images/page-40-capture-02.png)

4. Installation de Websockify
La commande du sujet échoue sur Ubuntu 26.10. Pour l’installation de websockify:

Donc installons le paquet de la distributions

Étape 2 : Configuration du Serveur VNC

1. Lancer une session VNC
2. Configurer le fichier xstartup
Le fichier ~/.vnc/xstartup est celui de la Partie 1 (avec exec startxfce4), déjà exécutable :


![Capture de la page 41, image 1](images/page-41-capture-01.png)
![Capture de la page 41, image 2](images/page-41-capture-02.png)

3. Redémarrer la session VNC
Redémarrons le serveur VNC pour appliquer les modifications.

Étape 3 : Lancer noVNC et Configurer le Service Web

1. Lancer Websockify pour le Tunneling
Websockify est nécessaire pour établir la connexion entre le serveur VNC et le navigateur. Le
proxy utilise le websockify installé (/usr/bin/websockify), écoute sur le port 6080 et redirige vers
localhost:5901


![Capture de la page 42, image 1](images/page-42-capture-01.png)
![Capture de la page 42, image 2](images/page-42-capture-02.png)
![Capture de la page 42, image 3](images/page-42-capture-03.png)

ss -tlnp confirme : websockify sur 0.0.0.0:6080, Xtigervnc sur 127.0.0.1:5901

2. Accéder à noVNC via le Navigateur
Une fois noVNC lancé la page noVNC s'affiche. Via http://192.168.64.3:6080/vnc.html

Après avoir appuyer sur « Connect », noVNC demande le mot de passe VNC :

Étape 4 : Sécuriser la Connexion avec un Tunnel SSH (Optionnel)

Pour sécuriser la connexion nous devons creer un tunnel SSH entre le client et le serveur.
1. Sur la machine cliente


![Capture de la page 43, image 1](images/page-43-capture-01.png)
![Capture de la page 43, image 2](images/page-43-capture-02.png)
![Capture de la page 43, image 3](images/page-43-capture-03.png)

2. Accédons à noVNC via un navigateur en utilisant l’adresse suivante :
http://localhost:6080/vnc.html. Après le mot de passe le bureau XFCE s'affiche dans le
navigateur à travers le tunnel chiffré :

Étape 5 : Tests et Vérification

1. Verification


![Capture de la page 44, image 1](images/page-44-capture-01.png)
![Capture de la page 44, image 2](images/page-44-capture-02.png)
![Capture de la page 44, image 3](images/page-44-capture-03.png)

Vérification côté serveur : la chaîne complète est visible avec ss. sshd-session (le tunnel) se
connecte à websockify sur le port 6080 (pid 8857). Ce même websockify est connecté à
Xtigervnc sur le port 5901

Le serveur TigerVNC fonctionne sur la VM Ubuntu 26.10 avec un bureau XFCE. Il est
accessible depuis le Mac avec un client VNC, puis depuis un simple navigateur grâce à noVNC
et Websockify. VNC ne chiffre pas ses échanges : la capture réseau montre le protocole RFB en
clair sur le port 5901. Avec le tunnel SSH, plus rien n'est lisible sur le port 22, et la connexion
VNC n'arrive plus que de 127.0.0.1 par sshd.


![Capture de la page 45, image 1](images/page-45-capture-01.png)
![Capture de la page 45, image 2](images/page-45-capture-02.png)
