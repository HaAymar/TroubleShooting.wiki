## Démarrage des services

Avant d'entamer le processus de résolution des problèmes, démarrez tous les services en utilisant les commandes suivantes :
- `named -g` : sur les serveurs DNS (Résolveur et SOA)
- `dhcpd -cf /etc/dhcp/dhcpd.conf` : sur le serveur DHCP
- `apache2ctl -S` : sur le serveur WEB
Pour stoper les services : 
- `service isc-dhcp-server stop`: pour le service DHCP
- `service named stop`: pour service soa et le résolveur
- `service apache2 stop` : pour le service WEB
----------------------------------------------------------------
mkdir /etc/apache2/mods-enabled

mkdir /etc/apache2/sites-enabled

a2enmod mpm_prefork

a2enmod authz_core

a2enmod dir

a2enmod mime

## Description première situation

Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

### Collecte des symptômes

Les outils pertinents dans cette situation sont :
- ping www.formation.lab

- links http://www.formation.lab

- Capture wireshark sur le resolveur 

- apache2ctl -L

### Description du problème

- Le probleme se trouve dans le fichier "apache2.conf"

### Proposition de solution

Changer dans le fichier de configuration "apache2.cong" le lien avec le port en ajoutant `Listen 80`

Le rendu : 
