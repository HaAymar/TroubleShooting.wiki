## Démarrage des services

Avant d'entamer le processus de résolution des problèmes, démarrez tous les
services en utilisant les commandes suivantes :

-   `named -g` : sur les serveurs DNS (Résolveur et SOA)
-   `dhcpd -cf /etc/dhcp/dhcpd.conf` : sur le serveur DHCP
-   `apache2ctl -S` : sur le serveur WEB

Pour arrêter les services :

-   `service isc-dhcp-server stop`: pour le service DHCP
-   `service named stop`: pour le service SOA et le résolveur
-   `service apache2 stop` : pour le service WEB

---

Tout d'abord, vérifiez si les commandes suivantes sont en cours d'exécution et
que les répertoires "mods-enabled" et "sites-enabled" existent :

```bash
mkdir /etc/apache2/mods-enabled
mkdir /etc/apache2/sites-enabled
a2enmod mpm_prefork
a2enmod authz_core
a2enmod dir
a2enmod mime
```

## Description de la Première Situation

Le site web interne de l'entreprise qui vous consulte a toujours été accessible
via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus
accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une
solution au problème?

## Collecte des Symptômes

Les outils pertinents dans cette situation sont :

-   `ping www.formation.lab` : Fonctionne Bien

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/920a0f0b-5d67-452d-8806-6fb4931d683d)

-   `links http://www.formation.lab` : Ne fonctionne pas

![Alt text](image-14.png)

-   Capture Wireshark sur le résolveur

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/bee8fd6f-09c6-49f9-9eac-a699676687d1)

-   Capture Wireshark sur le serveur web

Cette capture montre que le site n'est pas accessible, la connexion au site
"www.formation.lab" n'est pas accessible.

Pour cela, on reçoit un flag [RST, ACK] ce qui signifie : RST (Reset): La
réinitialisation immédiate de la connexion

ACK (Acknowledgment) : Il indique que le champ d'accusé de réception dans
l'en-tête TCP est valide

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/59c0887b-cc51-4fb5-b1fb-66e800c1e791)

![Alt text](image-13.png)

![Alt text](image-15.png)

-   `netstat -nltpu`

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/667f86e8-919f-4125-91aa-197de55400ce)

Cette commande nous aide à savoir sur quel port le service tourne - t - il afin
d'être sûr que le port de HTTP qui est ´80´ est actif.

## Description du Problème

Le problème se trouve dans le fichier "apache2.conf". En regardant dans les
captures de traces Wireshark, on voit que le domaine www.formation.lab existe
bien, mais que son site n'est pas joignable. Par défaut, le site est accessible
via le lien : http://www.formation.lab. Son protocole "http" utilise le port
: 80. En analysant avec la commande "netstat", on voit que le site écoute sur le
port 8080, ce qui cause cette erreur.

## Proposition de Solution

Dans le fichier de configuration, pour éviter cette erreur, il faut un
changement du port d'écoute du "8080" au "80".

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/70957e7a-8531-48cd-873f-c6328cc23be0)

Après avoir fait les changements dans le fichier de configuration apache.conf,
il faudra recharger le service en tapant cette commande :
`service apache2 reload` afin que le service puisse prendre en compte des
changements

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/1a1cdd0c-f91e-4b3e-adac-fbdc85cafe12)

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/9bd8b32f-7d74-4183-a7c3-a55105fa41ad)

Dans ces captures, on peut voir la différence entre les résultats d'avant et
ceux-ci. On voit bien que le protocole `HTTP` s'exécute parfaitement et que la
réponse de la requête est : 200 OK et pour le flag on reçoit [PSH, ACK].

Dans PSH qui signifie :

PSH [PSUH] : Indique à la couche TCP de transmettre immédiatement les données
reçues à la couche supérieure

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/510d1311-6c79-4f8b-901b-a5e71627b8ca)
![Alt text](image-18.png) ![Alt text](image-16.png) ![Alt text](image-17.png)

## Description de la Deuxième Situation

La page d'accueil du site web interne de l'entreprise qui vous consulte a
toujours été accessible depuis www.formation.lab ou encore 192.168.0.4.
Aujourd'hui, ce lien ne donne plus de résultats... Étrange car le site reste
pourtant accessible via 192.168.0.4/index.html. Qu'a-t-il pu se passer ?

### Collecte des Symptômes

-   `ping www.formation.lab` : Fonctionne Bien

![Alt text](image-21.png)

-   `links http://www.formation.lab` : Ne fonctionne pas

![Alt text](image-22.png)

-   `links http://192.168.0.4/index.html` : Fonctionne Bien

![Alt text](image-23.png)

-   Capture de trace wireshark sur le serveur web (links
    http://www.formation.lab) et (links http://192.168.0.4/index.html)

On peut voir sur les captures que la page n' a pas été trouvé pour le site avec
une reponse de 404

`links http://www.formation.lab` Réponse : NOT FOUND : 404

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/940bd5e3-6cd4-4c1c-ae65-b7efeb2a2eb0)

![Alt text](image-24.png)

![Alt text](image-25.png)

La page est trouvable via le lien `links http://192.168.0.4/index.html` avec une
réponse de : Réponse: OK : 200

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/bdcca06d-5e40-42ab-b332-9cc935cd711c)

Réponse: OK : 200

### Description du Problème

D'après les captures Wireshark, la réponse après le lancement de la commande
"links http://www.formation.lab" est "404 not found", ce qui signifie que la
page n'a pas été trouvée. Par conséquent, l'erreur se situe au niveau du
répertoire "sites-available", où l'on configure l'hébergement du site dans le
virtualhost, afin de permettre l'accessibilité du site en ligne.

L'erreur se trouve dans la commande "cd /etc/apache2/sites-available", le
fichier pour le virtualhost du site n'existe pas.

Dans le répertoire `etc/apache2/sites-available`, se trouvent ces fichiers :

![Alt text](image-19.png)

![Alt text](image-20.png)

La contenue du fichier de configuration `000-default.conf`

```
<VirtualHost *:80>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.
	#ServerName www.example.com

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet

```

### Proposition de solution

Étant donné que le répertoire `sites-available` ne contient pas le fichier de
configuration pour 'www-formation-lab', il faudra en ajouter un dans le
`VirtualHost` en précisant bien le ' DocumentRoot /var/www/html '.

Ajouter le fichier pour le "VirtualHost" et l'activer avec la commande :

```bash
a2ensite www-formation-lab.conf
```

Ensuite, relancer le service Apache avec la commande :

```
service apache2 reload
```

ou

```
apache2ctl restart
```

```
<VirtualHost *:80>
    ServerName www.formation.lab
    DocumentRoot /var/www/html/
    ErrorLog /var/log/apache2/error.log
    CustomLog /var/log/apache2/www/formationLab_access.log combined
</VirtualHost>
```

Après avoir fait tous ces changements refaire voici ce que l'on optient avec le
capture wireshark du service web

Capture wireshark

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/93ce5cf9-6f80-49c4-82f7-2d85f56cb4e0)

links http://www.formation.lab

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/9bd8b32f-7d74-4183-a7c3-a55105fa41ad)
