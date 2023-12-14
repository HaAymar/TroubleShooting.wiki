## Description situation 1
L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau. 

Les outils intéressants dans cette situation :
•	named -g sur les serveurs DNS (Resolveur et SOA)

•	touch /var/lib/dhcp/dhcpd.leases puis dhcpd -cf /etc/dhcp/dhcpd.conf sur le serveur DHCP.
Après avoir lancer ces commandes, j’ai vérifié si le client possédé un « IP    adresse »
•	ip addr :
 

•	Ping 8.8.8.8 :
 

nslookup [www.google.com](http://www.google.com/) : 
dig [www.google.com](http://www.google.com/) @192.168.0.3 

 

Puisque le serveur DHCP ne peut pas 
Description du problème 

Où se trouve l’erreur 
L’erreur se trouve dans le fichier de configuration avec le chemin : « etc/dhcp/dhcpd.conf »

Quel est le lien entre les symptômes de cette erreur
 A compléter 
Proposition de solution
Pour pouvoir régler le problème, il faut ajouter la ligne suivante dans le fichier de configuration :

=> « option domain-name-servers 192.168.0.1; »
 
=>    service isc-dhcp-server stop

OUTPUT

ping [www.google.com](http://www.google.com/) 
 

dig [www.google.com](http://www.google.com/)
 


## Description situation 2
 L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

Les outils à utiliser dans cette situation :

« dig « ou « nslookup » pour voir si le site intranet de l’entreprise répond bien aux requêtes 

« ping « : pour pinger le site intranet 
Description du problème
 
Cela signifie que le résolveur ne peut pas trouver le SOA qui contient l’adresse de « formation. lab. » pour cela il faudra regarder dans la configuration du résolveur pour pouvoir permettre une redirection 
Proposition de solution
Il faudra voir dans les fichiers de configuration du résolveur 

Chemin : « cd /etc/bind » fichier : « named.conf »

 

## Description situation 3

Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  
 

Le problème se trouve au niveau du « Serveur SOA »
 

 
Il faudra supprimer le «.formation.lab »