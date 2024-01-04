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
Tout d'abord on regarde si les commandes suivante tournent et que les repertoire "mods-enabled" et "sites-enabled" existent:

`mkdir /etc/apache2/mods-enabled`

`mkdir /etc/apache2/sites-enabled`

`a2enmod mpm_prefork`

`a2enmod authz_core`

`a2enmod dir`

`a2enmod mime`

## Description première situation

Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

### Collecte des symptômes

Les outils pertinents dans cette situation sont :
- ping www.formation.lab : Fonctionne Bien 

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/920a0f0b-5d67-452d-8806-6fb4931d683d)

- links http://www.formation.lab : Ne fonctionne pas  

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/25a2392a-f63b-4a5f-842b-53b802f5e679)

- Capture wireshark sur le resolveur 

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/bee8fd6f-09c6-49f9-9eac-a699676687d1)

- Capture wireshark sur le serveur web 

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/59c0887b-cc51-4fb5-b1fb-66e800c1e791)

- netstat -nltpu

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/667f86e8-919f-4125-91aa-197de55400ce)


### Description du problème

- Le probleme se trouve dans le fichier "apache2.conf"

### Proposition de solution

Changer dans le fichier de configuration "apache2.cong" le lien avec le port en ajoutant `Listen 80`
![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/70957e7a-8531-48cd-873f-c6328cc23be0)

Le rendu : 

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/1a1cdd0c-f91e-4b3e-adac-fbdc85cafe12)

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/9bd8b32f-7d74-4183-a7c3-a55105fa41ad)

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/510d1311-6c79-4f8b-901b-a5e71627b8ca)

## Description seconde situation

La page d'accueil du site web interne de l'entreprise qui vous consulte a toujours été accessible depuis www.formation.lab ou encore 192.168.0.4. Aujourd'hui, ce lien ne donne plus de résultats.... Étrange car le site reste pourtant accessible via 192.168.0.4/index.html.  Qu'a-t-il pu se passer ?

### Collecte des symptômes

- ping www.formation.lab : Fonctionne Bien 

- links http://www.formation.lab : Ne fonctionne pas  

- links http://192.168.0.4/index.html : Fonctionne Bien

### Description du problème

L'erreur se trouve dans le fichier "cd /etc/apache2/sites-available", le fichier pour le virtualhost n'existe pas

### Proposition de solution

Ajouter le fichier pour le "Virtualhost" et l'activer avec la commande : "a2ensite www-formation-lab"

```
<VirtualHost *:80>
    ServerName www.formation.lab
    DocumentRoot /var/www/html/
    ErrorLog /var/log/apache2/error.log
    CustomLog /var/log/apache2/www/formationLab_access.log combined
</VirtualHost>

```