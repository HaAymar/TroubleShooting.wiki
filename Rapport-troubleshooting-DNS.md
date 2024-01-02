## Démarrage des services

Avant d'entamer le processus de résolution des problèmes, démarrez tous les services en utilisant les commandes suivantes :
- `named -g` : sur les serveurs DNS (Résolveur et SOA)
- `dhcpd -cf /etc/dhcp/dhcpd.conf` : sur le serveur DHCP

## Description de la situation 1

L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.  

### Collecte des symptômes

Les outils pertinents dans cette situation sont :
- `ping www.google.com` : ne fonctionne pas
- `ping 8.8.8.8`: fonctionne correctement

La commande "ping" permet de vérifier l'accessibilité IP et la résolution DNS d'une cible.

- `nslookup www.google.com` : NOT FOUND: NXDOMAIN

La commande "nslookup" permet d'interroger le résolveur pour obtenir des informations sur la résolution du domaine.

- Capture des traces avec Wireshark sur le "dhcp"

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/253e4cab-1130-438a-846e-a5467923d773)

Wireshark permet de capturer le trafic réseau en vue d'une analyse approfondie.

### Description du problème

Après avoir effectué un ping vers 8.8.8.8 et [www.google.com](http://www.google.com/), on constate que le client possède bien l'adresse IP et qu'il a accès à Internet. L'analyse des traces Wireshark nous informe d'un problème de résolution du domaine : [www.google.com](http://www.google.com/). Le problème se situe au niveau de la configuration du serveur DHCP, car le résolveur ne parvient pas à recevoir les requêtes émises par le client lorsqu'on effectue un ping. De plus, après avoir effectué un ping vers [www.google.com](http://www.google.com/) au niveau du résolveur, nous obtenons bien le résultat:

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/ca3bad0d-3259-4a33-b3fd-39afccfa9ad7)

### Proposition de solution

La solution est d'ajouter dans le configuration du dhcp la ligne suivante `option domain-name-servers 192.168.0.1` pour pouvoir specifier l'adresse IP du résolveur à utiliser par les clients DHCP

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/ff96af98-e948-41e4-847c-cfb80926f47c)

 ![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/50201a83-b687-4760-8281-fecfde9842f5)

Le rendu:

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/50201a83-b687-4760-8281-fecfde9842f5)## Description de la situation 3
![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/6771f60b-aeb5-41e5-a774-992a9c13296c)

## Description de la situation 3
Tout comme dans la situation 2, l'employé utilisant le poste "Client-1" a un accès normal à Internet, mais il ne peut plus accéder au site intranet de l'entreprise.

### Collecte des symptômes

Les outils pertinents dans cette situation sont :
- `ping www.google.com` : fonctionne correctement
- `ping "adresse_ip_web"` : fonctionne correctement
- `ping www.formation.lab` : ne fonctionne pas

La commande "ping" permet de vérifier l'accessibilité IP et la résolution DNS d'une cible.

- `nslookup www.formation.lab` : NOT FOUND: NXDOMAIN

La commande "nslookup" permet d'interroger le résolveur pour obtenir des informations sur la résolution du domaine.

- Capture des traces avec Wireshark sur le "résolveur"

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/b75b9887-2925-4dc3-b2ea-e31ce2786340)

Wireshark permet de capturer le trafic réseau en vue d'une analyse approfondie.

### Description du problème

L'erreur se trouve dans le fichier de zone pour les enregistrements de ressources (Resources Record) sur le serveur SOA. Le FQDN (Fully Qualified Domain Name) n'est pas correctement formaté. Dans cette situation, il sera nécessaire de le corriger en ajoutant un point "." à la fin du FQDN dans le fichier de configuration.

Le lien avec les symptômes réside dans le fait que lorsqu'un ping est effectué sur www.formation.lab, le fichier de zone SOA interprète incorrectement le nom du FQDN. Celui-ci est interprété comme étant "soa.formation.lab.formation.lab", alors que ce nom n'existe pas.

### Proposition de solution

Corrigez le fichier de zone en ajoutant les points manquants sur la ligne dans le fichier de zone "@ IN SOA soa.formation.lab." et sur la ligne "@ IN NS soa.formation.lab."

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/728ff967-f5f8-4117-a5b0-eeb94ba51384)

Le rendu:
![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/c07f3402-03f4-46f1-b78c-f768c5fbd80b)
------------------------------------------------------------------------------------------
Le ping facilite la vérification de l'accessibilité IP et de la résolution DNS d'une cible
Liste des outils : ping, traceroute, ip a, dig/nslookup, nmap, netstat, links, mutt, affichage de fichiers systèmes, affichage de logs, ... 
### Identification avec Trace Wireshark
- A Mettre Ici
Les outils intéressants dans cette situation :
- Listé les et ajouter les descriptions

•	named -g sur les serveurs DNS (Resolveur et SOA)

•	touch /var/lib/dhcp/dhcpd.leases puis dhcpd -cf /etc/dhcp/dhcpd.conf sur le serveur DHCP.

Après avoir lancer ces commandes, j’ai vérifié si le client possédé un « IP    adresse »

•	ip addr :

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/50627e26-5cde-4dec-8fd8-725971de7e8f)

•	Ping 8.8.8.8 :

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/377bfc60-dab2-444d-8ca1-aad82c6210cc)

nslookup [www.google.com](http://www.google.com/) : 
dig [www.google.com](http://www.google.com/) @192.168.0.3 

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/d9d6225d-2f61-4778-bf76-9703c88b8155)

Puisque le serveur DHCP ne peut pas 
### Description du problème 

- Où se trouve l’erreur 
L’erreur se trouve dans le fichier de configuration avec le chemin : « etc/dhcp/dhcpd.conf »

- Quel est le lien entre les symptômes de cette erreur
 A compléter 
### Proposition de solution
Pour pouvoir régler le problème, il faut ajouter la ligne suivante dans le fichier de configuration :

=> « option domain-name-servers 192.168.0.1; »

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/3b50ae76-2150-4360-b0fd-9f23c99594fc)

=>    service isc-dhcp-server stop

OUTPUT

ping [www.google.com](http://www.google.com/) 
 
![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/d3987206-e8f8-4d09-bbbd-f97de45d0aad)

dig [www.google.com](http://www.google.com/)
 

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/0e705649-f9af-48a1-89af-3972f62b3d5d)


## Description situation 2

 L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

Les outils à utiliser dans cette situation :

« dig « ou « nslookup » pour voir si le site intranet de l’entreprise répond bien aux requêtes 

« ping « : pour pinger le site intranet 
Description du problème

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/4b17b2bc-5aa7-4308-aac0-01b44a52653d)

Cela signifie que le résolveur ne peut pas trouver le SOA qui contient l’adresse de « formation. lab. » pour cela il faudra regarder dans la configuration du résolveur pour pouvoir permettre une redirection 
Proposition de solution
Il faudra voir dans les fichiers de configuration du résolveur 

Chemin : « cd /etc/bind » fichier : « named.conf »

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/32a42a1f-8f06-40c5-8a0d-72eacc0d9678)

 

## Description situation 3

Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/b75b9887-2925-4dc3-b2ea-e31ce2786340)

Le problème se trouve au niveau du « Serveur SOA »

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/ac66ca00-d398-4c31-b611-a5c7ab8cde3a)

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/dc0cdf1b-5b87-48e5-a812-e829512d9282)

Il faudra supprimer le «.formation.lab »

![image](https://github.com/HaAymar/TroubleShouting/assets/71372488/ffafd714-21d2-4cf7-9770-9959256e3b1d)
