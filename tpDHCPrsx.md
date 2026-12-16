

| Université Cheikh Anta Diop ![](images/dhcp/tp-dhcp-01.png) École supérieure polytechnique Département génie logiciel Année scolaire 2026-2027 Licence en Génie Logiciel et Système d’Information (GLSI B, 3éme année) Services Réseaux Avancés DHCP  |
| :---: |

**Mame Sadio Guissé** 

**Sokhna Salimata Ogo Seck**

1. **Installer kea-dhcp4-server et configurer un subnet avec pool d'adresses et une réservation par adresse MAC**

Avant de procéder à l'installation du serveur DHCP, nous avons vérifié la connectivité entre les deux machines virtuelles à l'aide de la commande ping. Les tests effectués dans les deux sens ont parfaitement marché

![](images/dhcp/tp-dhcp-02.png)![](images/dhcp/tp-dhcp-03.png)

Nous avons commencé par mettre à jour la liste des paquets du système, puis installé le serveur DHCP Kea et ensuite vérifié l'installation

![](images/dhcp/tp-dhcp-04.png)

- ### **Configuration du serveur DHCP**

Le serveur dispose de deux interfaces réseau :

enp0s1 : interface utilisée pour accéder à Internet.

enp0s2 : interface utilisée pour le réseau local du TP.

Nous avons configuré Kea pour écouter uniquement sur l'interface enp0s2, correspondant au réseau 192.168.128.0/24.

![](images/dhcp/tp-dhcp-05.png)

2. **Valider la syntaxe (kea-dhcp4 \-t) puis redémarrer le service**

Après avoir modifié le fichier de configuration, nous avons vérifié sa syntaxe avec sudo kea-dhcp4 \-t /etc/kea/kea-dhcp4.conf 

![](images/dhcp/tp-dhcp-06.png)

Une fois la configuration validée, nous avons redémarré le service vérifié son état:

![](images/dhcp/tp-dhcp-07.png)

3. **⁠Depuis un poste client, provoquer une demande d'adresse et observer le cycle DORA avec Wireshark (filtre bootp)**

Afin de vérifier le fonctionnement du serveur DHCP, nous avons utilisé l'outil tcpdump pour analyser les échanges réseau sur l'interface enp0s2.

La capture a permis d'observer les quatre étapes du processus DORA :

1. Discover : le client diffuse une requête pour rechercher un serveur DHCP.  
2. Offer : le serveur Kea propose une adresse IP au client.  
3. Request : le client demande l'attribution de l'adresse proposée.  
4. ACK : le serveur confirme l'attribution de l'adresse IP.

Le serveur a proposé l'adresse 192.168.128.50, correspondant à la réservation configurée pour l'adresse MAC du client.

![](images/dhcp/tp-dhcp-08.png)  
![](images/dhcp/tp-dhcp-09.png)![](images/dhcp/tp-dhcp-10.png)![](images/dhcp/tp-dhcp-11.png)

Afin d'observer les échanges DHCP entre le serveur et le poste client, nous avons utilisé Wireshark. Nous avons sélectionné l'interface réseau enp0s2, correspondant au réseau local du TP, afin de capturer les paquets échangés

![](images/dhcp/tp-dhcp-12.png)Lors de notre test, nous avons observé deux messages :

* DHCP Request : le client demande à conserver son adresse IP 192.168.128.50.  
* DHCP ACK : le serveur confirme la demande et autorise le client à utiliser cette adresse.

Le serveur DHCP utilise l'adresse 192.168.128.100, tandis que le client possède l'adresse MAC 0e:30:6b:d5:42:a7.

Les messages Discover et Offer n'apparaissent pas dans notre capture, car le client possédait déjà une adresse IP valide. Il effectuait donc un renouvellement de son adresse plutôt qu'une nouvelle demande.

Cette capture montre que le serveur et le client communiquent correctement et que le renouvellement de l'adresse IP fonctionne.

4. **Vérifier que le poste dont le MAC est réservé reçoit systématiquement l'adresse fixée**

Après avoir configuré une réservation DHCP associant l'adresse MAC 0e:30:6b:d5:42:a7 à l'adresse IP 192.168.128.50, nous avons vérifié la configuration réseau du poste client à l'aide de la commande ip \-4 addr show enp0s1.

![](images/dhcp/tp-dhcp-13.png)

Le résultat obtenu montre que le client possède bien l'adresse IP 192.168.128.50/24, attribuée dynamiquement par le serveur Kea.

5. **Basculer le backend vers MySQL (kea-admin db-init) et interroger les baux actifs via l'API REST (lease4-get-all)**

![](images/dhcp/tp-dhcp-14.png)![](images/dhcp/tp-dhcp-15.png)  
Nous avons créé la base de données MySQL kea et utilisé le script dhcpdb\_create.mysql fourni par Kea pour créer les tables nécessaires au stockage des baux DHCP. Nous avons ensuite vérifié leur création avec la commande SHOW TABLES.

![](images/dhcp/tp-dhcp-16.png)![](images/dhcp/tp-dhcp-17.png)

![](images/dhcp/tp-dhcp-18.png)  
Après avoir configuré Kea pour utiliser le backend MySQL et corrigé le port de connexion à la base de données (3307), nous avons redémarré le service DHCP. La commande systemctl status kea-dhcp4-server confirme que le serveur est actif et fonctionne correctement (active (running)).  
![](images/dhcp/tp-dhcp-19.png)![](images/dhcp/tp-dhcp-20.png)

Après avoir configuré le backend MySQL et démarré le service Kea Control Agent, nous avons utilisé l'API REST pour consulter les baux IPv4 enregistrés sur le serveur DHCP.

La commande lease4-get-all a été exécutée à l'aide de curl. La réponse de l'API indique que 1 bail IPv4 a été trouvé.

Les informations retournées confirment que le client possédant l'adresse MAC 0e:30:6b:d5:42:a7 a obtenu l'adresse IP réservée 192.168.128.50. La durée de validité du bail est de 3600 secondes.

Cette vérification confirme le bon fonctionnement de l'API REST et la consultation des informations relatives aux baux DHCP.

![](images/dhcp/tp-dhcp-21.png)
