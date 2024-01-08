## Démarrage des services

Avant d'entamer le processus de résolution des problèmes, démarrez tous les services en utilisant les commandes suivantes :
- `named -g` : sur les serveurs DNS (Résolveur et SOA)
- `dhcpd -cf /etc/dhcp/dhcpd.conf` : sur le serveur DHCP
- `apache2ctl -S` : sur le serveur WEB

Pour arrêter les services :
- `service isc-dhcp-server stop`: pour le service DHCP
- `service named stop`: pour le service SOA et le résolveur
- `service apache2 stop` : pour le service WEB

---

Tout d'abord, vérifiez si les commandes suivantes sont en cours d'exécution et que les répertoires "mods-enabled" et "sites-enabled" existent :

```bash
mkdir /etc/apache2/mods-enabled
mkdir /etc/apache2/sites-enabled
a2enmod mpm_prefork
a2enmod authz_core
a2enmod dir
a2enmod mime
```

## Description de la Première Situation

Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

### Collecte des Symptômes

Les outils pertinents dans cette situation sont :
- `ping www.formation.lab` : Fonctionne Bien 

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/920a0f0b-5d67-452d-8806-6fb4931d683d)

- `links http://www.formation.lab` : Ne fonctionne pas  

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/25a2392a-f63b-4a5f-842b-53b802f5e679)

- Capture Wireshark sur le resolveur 

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/bee8fd6f-09c6-49f9-9eac-a699676687d1)

- Capture Wireshark sur le serveur web 

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/59c0887b-cc51-4fb5-b1fb-66e800c1e791)

- `netstat -nltpu`

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/667f86e8-919f-4125-91aa-197de55400ce)


### Description du Problème

- Le problème se trouve dans le fichier "apache2.conf". En regardant dans les captures de traces Wireshark, on voit que le domaine www.formation.lab existe bien, mais que son site n'est pas joignable. Par défaut, le site est accessible via le lien : http://www.formation.lab. Son protocole "http" utilise le port : 80. En analysant avec la commande "netstat", on voit que le site écoute sur le port 8080, ce qui cause cette erreur.

### Proposition de Solution

Dans le fichier de configuration, pour éviter cette erreur, il faut un changement du port d'écoute du "8080" au "80".

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/70957e7a-8531-48cd-873f-c6328cc23be0)

Le rendu :

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/1a1cdd0c-f91e-4b3e-adac-fbdc85cafe12)

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/9bd8b32f-7d74-4183-a7c3-a55105fa41ad)

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/510d1311-6c79-4f8b-901b-a5e71627b8ca)


## Description de la Deuxième Situation

La page d'accueil du site web interne de l'entreprise qui vous consulte a toujours été accessible depuis www.formation.lab ou encore 192.168.0.4. Aujourd'hui, ce lien ne donne plus de résultats... Étrange car le site reste pourtant accessible via 192.168.0.4/index.html. Qu'a-t-il pu se passer ?

### Collecte des Symptômes

- `ping www.formation.lab` : Fonctionne Bien 

- `links http://www.formation.lab` : Ne fonctionne pas  

- `links http://192.168.0.4/index.html` : Fonctionne Bien

- Capture de trace wireshark sur le serveur web (links http://www.formation.lab) et (links http://192.168.0.4/index.html)
`links http://www.formation.lab`
![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/940bd5e3-6cd4-4c1c-ae65-b7efeb2a2eb0)

Réponse : NOT FOUND : 404

`links http://192.168.0.4/index.html`
![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/bdcca06d-5e40-42ab-b332-9cc935cd711c)

Réponse: OK : 200

### Description du Problème

D'après les captures Wireshark, la réponse après le lancement de la commande "links http://www.formation.lab" est "404 not found", ce qui signifie que la page n'a pas été trouvée. Par conséquent, l'erreur se situe au niveau du répertoire "sites-available", où l'on configure l'hébergement du site dans le virtualhost, afin de permettre l'accessibilité du site en ligne.


L'erreur se trouve dans le fichier "cd /etc/apache2/sites-available", le fichier pour le virtualhost du site n'existe pas

### Proposition de solution

Ajouter le fichier pour le "Virtualhost" et l'activer avec la commande : "a2ensite www-formation-lab" et après, lancer la commande "service apache2 reload" ou "apache2ctl restart"

```
<VirtualHost *:80>
    ServerName www.formation.lab
    DocumentRoot /var/www/html/
    ErrorLog /var/log/apache2/error.log
    CustomLog /var/log/apache2/www/formationLab_access.log combined
</VirtualHost>

```
rendu 

Capture wireshark 

![image](https://github.com/HaAymar/TroubleShooting/assets/71372488/93ce5cf9-6f80-49c4-82f7-2d85f56cb4e0)

links http://www.formation.lab


