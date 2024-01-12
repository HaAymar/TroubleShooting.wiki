## Démarrage des services

Avant d'entamer le processus de résolution des problèmes, démarrez tous les
services en utilisant les commandes suivantes :

-   `named -g` : sur les serveurs DNS (Résolveur et SOA)
-   `dhcpd -cf /etc/dhcp/dhcpd.conf` : sur le serveur DHCP Pour stopper les
    services :
-   `service isc-dhcp-server stop`: pour le service DHCP
-   `service named stop`: pour le service SOA et le résolveur

## Description de la situation 1

L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur
Internet depuis la dernière mise à jour du réseau.

### Collecte des symptômes

Les outils pertinents dans cette situation sont :

-   `ping www.google.com` : ne fonctionne pas

Cela signifie que le résolveur n'arrive pas à recevoir les requêtes venant du
client d'après l'analyse du Wireshark que nous avons tirée entre le résolveur et
le client (Donc le résolveur n'a aucune information du client concernant la
demande)

![Alt text](image-1.png)

-   `ping 8.8.8.8` : fonctionne correctement La commande "ping" permet de
    vérifier l'accessibilité IP et la résolution DNS d'une cible.

Ici, on peut confirmer que le serveur DHCP fonctionne bien car le client possède
bien une IP.

-   `nslookup www.google.com` : NOT FOUND: NXDOMAIN

En utilisant la commande "nslookup", il permet d'interroger le résolveur afin
d'obtenir des détails sur la résolution du domaine www.google.com

En lançant cette commande, on peut voir bien que le

-   Capture des traces avec Wireshark sur le "DHCP"

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/d05e85d6-1b22-4745-a392-ce6d18b1378f)

Wireshark permet de capturer le trafic réseau en vue d'une analyse approfondie.

### Description du problème

Après avoir effectué un ping vers 8.8.8.8 et
[www.google.com](http://www.google.com/), on constate que le client possède bien
l'adresse IP et qu'il a accès à Internet. L'analyse des traces Wireshark nous
informe d'un problème de résolution du domaine :
[www.google.com](http://www.google.com/). Le problème se situe au niveau de la
configuration du serveur DHCP, car le résolveur ne parvient pas à recevoir les
requêtes émises par le client lorsqu'on effectue un ping. De plus, après avoir
effectué un ping vers [www.google.com](http://www.google.com/) au niveau du
résolveur, nous obtenons bien le résultat :

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/91ef9893-56af-4975-ba7e-db3388b3de69)

Aussi, on peut bien confirmer que le SOA fonctionne aussi parfaitement car la
résolution du domaine "www.formation.lab" avec un ping sur le serveur du
résolveur fonctionne bien

![Alt text](image-2.png)

Vu que tous les services arrivent à bien pinger www.formation.lab et que les
clients n'arrivent pas, comme les adresses IP sont données par le serveur DHCP,
il faudra préciser dans le fichier de configuration du DHCP que tous les clients
doivent utiliser le service de résolution du domaine dans lequel l'IP est
192.168.0.1

### Proposition de solution

La solution est d'ajouter dans la configuration du DHCP la ligne suivante
`option domain-name-servers 192.168.0.1` pour pouvoir spécifier l'adresse IP du
résolveur à utiliser par les clients DHCP.

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/50b97a2d-4ddc-4b03-9a37-cf69b6c5fe7a)

Après avoir effectué les changements dans le fichier de configuration du DHCP,
il faudra redémarrer tous les services et tester les commandes qui ne
fonctionnaient pas.

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/50201a83-b687-4760-8281-fecfde9842f5)
![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/6771f60b-aeb5-41e5-a774-992a9c13296c)

### Description situation 2

L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut
plus travailler sur le site intranet de l'entreprise.

### Collecte des symptômes

Les outils à utiliser dans cette situation :

-   `ping 8.8.8.8` : Fonctionne bien
-   `ping www.google.com` : Fonctionne bien
-   `ping www.formation.lab` : Ne fonctionne pas

-   `nslookup www.formation.lab`

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/3cb2f17c-0b18-4800-83e3-3f8bc99ec0ea)

La résolution de www.formation.lab ne fonctionne pas.

La commande "nslookup" permet d'interroger le résolveur pour obtenir des
informations sur la résolution du domaine.

-   `dig @192.168.0.2 www.formation.lab`

La commande `dig` est une commande utilisée pour interroger les serveurs DNS et
obtenir des informations sur la résolution DNS.

![Alt text](image-3.png)

Après avoir effectué un ping de `www.google.com`, on voit bien que cela
fonctionne pour cette requête, ce qui signifie que notre résolveur reçoit bien
les requêtes de google.com.

![Alt text](image-4.png)

Par contre, après avoir effectué un dig @192.168.0.1 www.formation.lab sur notre
résolveur, on voit bien qu'il ne trouve pas le nom de domaine
`www.formation.lab`.

![Alt text](image-6.png)

-   Capture Wireshark sur le résolveur

En faisant l'analyse Wireshark sur le résolveur, on peut voir la réponse qu'on
obtient qui nous indique que le résolveur ne connaît pas le nom du domaine
`www.formation.lab`.

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/4b17b2bc-5aa7-4308-aac0-01b44a52653d)

![Alt text](image-5.png)

### Description du problème

Le résolveur fonctionne bien mais ne connaît pas l'adresse du domaine
"[www.formation.lab](http://www.formation.lab/)". De plus, la configuration du
SOA est correcte. Comme le résolveur ne connaît pas l'adresse du domaine
"[www.formation.lab](http://www.formation.lab/)", l'erreur est située dans le
fichier de configuration "named.conf". Il faudra vérifier s'il y a une
configuration pour l'adresse de ce domaine. Afin de permettre au résolveur de
trouver le domaine `www.formation.lab` qui est configuré dans le service SOA.

Chemin : « cd /etc/bind » fichier : « named.conf »

### Proposition de solution

Pour résoudre ce problème, il faudra ajouter les lignes suivantes dans le
fichier de configuration du résolveur :
![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/32a42a1f-8f06-40c5-8a0d-72eacc0d9678)

Celles-ci permettront au résolveur de chercher l'adresse du domaine en le
"Forwardant" vers le serveur SOA où il est configuré.

Après avoir ajouté ces lignes dans le fichier de zone, il faudra redémarrer tous
les services pour voir les changements et tester les commandes qui ne
fonctionnaient pas.

![Alt text](image-7.png)

### Description de la situation 3

Tout comme dans la situation 2, l'employé utilisant le poste "Client-1" a un
accès normal à Internet, mais il ne peut plus accéder au site intranet de
l'entreprise.

### Collecte des symptômes

Les outils pertinents dans cette situation sont :

-   `ping "adresse_ip_web"` : fonctionne correctement

![Alt text](image-9.png)

-   `ping www.google.com` : fonctionne correctement

![Alt text](image-8.png)

-   `ping www.formation.lab` : ne fonctionne pas

![Alt text](image-10.png)

La commande "ping" permet de vérifier l'accessibilité IP et la résolution DNS
d'une cible.

-   `nslookup www.formation.lab` : NOT FOUND: NXDOMAIN

![Alt text](image-11.png) La commande "nslookup" permet d'interroger le
résolveur pour obtenir des informations sur la résolution du domaine.

-   Capture des traces avec Wireshark sur le "résolveur"

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/b75b9887-2925-4dc3-b2ea-e31ce2786340)

![Alt text](image-12.png)

Wireshark permet de capturer le trafic réseau en vue d'une analyse approfondie.

Sur ces captures prises, on peut voir que le SOA n'arrive pas à connaître le
domaine `www.formation.lab`. Dans ce cas, il faudra vérifier dans les fichiers
de zone sur le service SOA car c'est lui qui enregistre les RRs pour le domaine
`www.formation.lab`

-   Vérification dans les fichiers des logs : L'erreur dans le fichier de log
    indique que : `Query failed (zone not loaded) `

-   Dans le fichier misc.log, ça indique une mauvaise configuration des RRs :
    `soa.formation.lab.formation.lab has no address record`

### Description du problème

L'erreur se trouve dans le fichier de zone pour les enregistrements de
ressources (Resources Record) sur le serveur SOA. Le FQDN (Fully Qualified
Domain Name) n'est pas correctement formaté. Dans cette situation, il sera
nécessaire de le corriger en ajoutant un point "." à la fin du FQDN dans le
fichier de configuration.

Le lien avec les symptômes réside dans le fait que lorsqu'un ping est effectué
sur www.formation.lab, le fichier de zone SOA interprète incorrectement le nom
du FQDN. Celui-ci est interprété comme étant "soa.formation.lab.formation.lab",
alors que ce nom n'existe pas.

### Proposition de solution

Corrigez le fichier de zone en ajoutant les points manquants sur la ligne dans
le fichier de zone "@ IN SOA soa.formation.lab." et sur la ligne "@ IN NS
soa.formation.lab."

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/728ff967-f5f8-4117-a5b0-eeb94ba51384)

Après avoir effectué les changements, il faudra redémarrer tous les services et
verifier les commandes qui ne fonctionnaient pas

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/c07f3402-03f4-46f1-b78c-f768c5fbd80b)
