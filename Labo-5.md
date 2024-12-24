## Contributeurs :
- **Gaspard Derruine** (MonsieurLoki)
- **Lilian Devroye**
- **Giorgios Doussis**

## Introduction
Ce laboratoire vise à mettre en pratique des concepts liés au monitoring d’infrastructure à l'aide de LibreNMS. LibreNMS est une solution de surveillance réseau open source qui offre une vue d'ensemble des infrastructures informatiques. Dans ce laboratoire, nous installerons LibreNMS sur une infrastructure basée sur Proxmox et ajouterons des hôtes à surveiller. Nous approfondirons également les concepts fondamentaux de SNMP (Simple Network Management Protocol) pour comprendre son rôle clé dans la supervision des systèmes.

## Procédure

### 0. Prérequis
Avant de commencer le Labo 5, il est important d'avoir 2 hyperviseurs qui soient actifs et joignables.

### 1. Création d'une nouvelle machine virtuelle

#### 1.1 Création de la VM ubuntu

On a créé un container proxmox sur base du template d'un ubuntu 24.04. Celui-ci servira de serveur de monitoring LibreNMS. Le système d'exploitation est déjà installé sur la machine. Voici le lien de la procédure à suivre pour créer cette machine : [Lien](https://github.com/MonsieurLoki/Admin-reseaux/wiki/Cr%C3%A9ation-machine-virtuelle-ubuntu-24.04)

### 2. Installer LibreNMS

#### 2.1 Installer les packages requis
Commençons par installer l’ensemble des paquets nécessaire à la configuration d’un serveur de supervision LibreNMS. Exécutez la commande ci-dessous :

```bash
apt install acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-json php-mbstring php-mysql php-snmp php-xml php-zip rrdtool snmp snmpd unzip python3-command-runner python3-pymysql python3-dotenv python3-redis python3-setuptools python3-psutil python3-systemd python3-pip whois traceroute
```

#### 2.2 Ajouter un utilisateur librenms
Nous créons ensuite un utilisateur dédié à LibreNMS :

```bash
useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
```

#### 2.3 Télécharger LibreNMS
Pour installer LibreNMS, nous allons cloner le dépôt officiel dans /opt :

```bash
cd /opt
git clone https://github.com/librenms/librenms.git
```

#### 2.4 Définir les permissions
Nous ajustons les permissions pour que LibreNMS puisse lire et écrire correctement :

```bash
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

#### 2.5 Installer les dépendances PHP
Sous l'utilisateur "libreNMS", nous installons les dépendances PHP requises en exécutant les commandes suivantes:

```bash
su - librenms
./scripts/composer_wrapper.php install --no-dev
exit
```

#### 2.6 Définir le fuseau horaire
Afin d’assurer une cohérence des données liées à la date et à l’heure, on modifie d’abord le fuseau horaire du système en utilisant celui de de Bruxelles.

Pour configurer le fuseau horaire, nous exécutons la commande suivante :

```bash
timedatectl set-timezone Europe/Brussels
```
![image](https://github.com/user-attachments/assets/ede9111e-4a3f-4ae2-bc15-0e5398dc5a77)

Ensuite, nous éditons les fichiers de configuration PHP pour indiquer le même fuseau horaire :

```bash
vi /etc/php/8.3/fpm/php.ini
vi /etc/php/8.3/cli/php.ini
```

Dans la section [Date], on remplace la ligne date.timezone par :

```bash
date.timezone = "Europe/Brussels"
```

![image](https://github.com/user-attachments/assets/e0aeecf1-2427-483b-93c1-e3a2ca198c30)

#### 2.7 Configurer MariaDB
Pour que MariaDB corresponde aux besoins de LibreNMS, nous allons modifier son fichier de configuration comme ceci :

```bash
vi /etc/mysql/mariadb.conf.d/50-server.cnf
```

Nous ajoutons ceci dans la section [mysqld] :

```bash
innodb_file_per_table=1
lower_case_table_names=0
```

![image](https://github.com/user-attachments/assets/22111289-5920-49b2-9e5d-92de5fdf75b8)

Il faut ensuite redémarrer MariaDB pour appliquer les changements :

```bash
systemctl enable mariadb
systemctl restart mariadb
```

On va maintenant se connecter à MariaDb avec l'utilisateur root afin de créer une base de données pour LibreNMS :

```bash
mysql -u root
```

On exécute les requêtes suivantes (n’oubliez pas de remplacer 'password' par un mot de passe sûr) :

```bash
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
exit
```

#### 2.8 Configurer PHP-FPM
On va configurer PHP-FPM pour l’utilisateur et le groupe librenms.

Il faut faire une copie du fichier de base dans un nouveau fichier appelé "librenms.conf" et ouvrir ce fichier :

```bash
cp /etc/php/8.3/fpm/pool.d/www.conf /etc/php/8.3/fpm/pool.d/librenms.conf
vi /etc/php/8.3/fpm/pool.d/librenms.conf
```

Dans le fichier librenms.conf, il faut remplacer [www] par [librenms] et ajouter ou modifier :

```bash
user = librenms
group = librenms
listen = /run/php-fpm-librenms.sock
```

![image](https://github.com/user-attachments/assets/3c0a073d-0ce9-40d9-927a-9574c9610d1b)

![image](https://github.com/user-attachments/assets/9e6a4724-e77b-4a87-ac80-f87f0af13c48)

#### 2.9 Configurer le serveur Web (nginx)
Pour mettre en place l’interface de LibreNMS, créons un Virtual Host dédié :

```bash
vi /etc/nginx/conf.d/librenms.conf
```

On ajoute la configuration suivante :

```bash
server {
 listen      80;
 server_name monitoring.stu43.lab;
 root        /opt/librenms/html;
 index       index.php;

 charset utf-8;
 gzip on;
 gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;
 location / {
  try_files $uri $uri/ /index.php?$query_string;
 }
 location ~ [^/]\.php(/|$) {
  fastcgi_pass unix:/run/php-fpm-librenms.sock;
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  include fastcgi.conf;
 }
 location ~ /\.(?!well-known).* {
  deny all;
 }
}
```

![image](https://github.com/user-attachments/assets/362a269e-54a2-44b9-ad07-bf43ec2c968f)

On peut supprimer la configuration par défaut de nginx :

```bash
rm /etc/nginx/sites-enabled/default /etc/nginx/sites-available/default
```

Et on redémarre nginx et PHP-FPM :

```bash
systemctl restart nginx
systemctl restart php8.3-fpm
```

#### 2.10 Configurer snmpd
Pour permettre la collecte SNMP, éditez le fichier de configuration suivant :

```bash
cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
vi /etc/snmp/snmpd.conf
```

Dans ce fichier, on remplace RANDOMSTRINGGOESHERE par "public".

![image](https://github.com/user-attachments/assets/041816a8-c0e6-4658-b1c0-132effd1d2c9)

Puis, on ajoute le script pour détecter la distribution :

```bash
curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
chmod +x /usr/bin/distro
```

Enfin, on active et on redémarre snmpd :

```bash
systemctl enable snmpd
systemctl restart snmpd
```

#### 2.11 Configurer un Cron job
Pour automatiser les tâches de maintenance LibreNMS, on copie simplement le fichier cron par défaut :

```bash
cp /opt/librenms/dist/librenms.cron /etc/cron.d/librenms
```

#### 2.12 Activer le scheduler
Le scheduler gère les tâches régulières (mises à jour, vérifications…). Pour l’activer :

```bash
cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/
```

Puis on l’active et on le démarre :

```bash
systemctl enable librenms-scheduler.timer
systemctl start librenms-scheduler.timer
```

#### 2.13 Copier la configuration de logrotate
LibreNMS génère des journaux sous /opt/librenms/logs. Pour éviter qu’ils ne grossissent trop, on peut exécuter la commande suivante :

```bash
cp /opt/librenms/misc/librenms.logrotate /etc/logrotate.d/librenms
```

### 3. Installer LibreNMS via son interface graphique

#### 3.1. Accéder à l'interface d'installation
On peut maintenant accéder à l'interace web de LibreNMS sur notre VM de monitoring depuis cette URL : [http://100.69.46.37/install.](http://100.69.46.37/install)

#### 3.2. Vérification des prérequis
On vérifie les dépendances installées, puis on clique sur l’icône de base de données pour poursuivre.

![image](https://github.com/user-attachments/assets/405da2b3-4299-4c34-bc89-665e886d6269)

#### 3.3. Connexion à la base de données
On va connecter LibreNMS à la base de données que nous avons créée. Pour ce faire, on saisit les informations de connexion suivantes :

Host : localhost
Port : 3306
User : librenms
Password : Le mot de passe
Database Name : librenms

![image](https://github.com/user-attachments/assets/58c8244f-61e1-43e9-87d6-5b648d0a1d66)

On clique ensuite sur "build" pour construire la base de données.

![image](https://github.com/user-attachments/assets/1f05e9c0-2bb3-4559-8749-90541b3aec72)

#### 3.4. Création de l'utilisateur administrateur
On crée l’utilisateur administrateur en fournissant un nom, un mot de passe et une adresse e-mail.

![image](https://github.com/user-attachments/assets/acb53ec9-6130-4257-bb86-c7dd262afff2)

#### 3.5. Finalisation de l'installation
Pour terminer :

1. On clique sur l’icône de validation.

2. On conserve les paramètres par défaut et on sélectionne **Finish install**.

![image](https://github.com/user-attachments/assets/2afbe915-9e96-4821-9e40-4021c47110a3)


3. Puis, Validate install pour valider l’installation.

![image](https://github.com/user-attachments/assets/034ecc9a-90a5-43a1-a2dd-620f9944c082)

Une fois terminé, on accède au tableau de bord pour ajouter et superviser nos nodes.
En cas d’erreur, on peut uitilser **Attempt to automatically fix** qui devrait résoudre les problèmes courants.

![image](https://github.com/user-attachments/assets/b57c29ea-a6fc-4e2a-b50c-a3b0976d825e)

### 4. Ajout des nodes à monitorer

#### 4.1 Ajout du service snmp sur des machines linux

Installons snmp d'abord sur le premier hyperviseur.
Pour ajouter le service sur une machine linux, il faut d'abord installer les packages snmp, l'un pour le client, l'autre pour le serveur

```bash
apt install snmp snmpd 
```

![image](https://github.com/user-attachments/assets/740999ea-9768-491b-ad08-f2fb31974c20)

Ensuite on modifie le fichier de configuration pour que le service écoute non seulement sur le port local, mais aussi, dans notre cas, sur tout le réseau, et on s'assure que la "community" par défaut est bien "public":

```bash
vi /etc/snmp/snmpd.conf
```

![image](https://github.com/user-attachments/assets/848e438b-8a65-4eca-8064-409d528e547e)

Et on redémarre le service 

```bash
systemctl restart snmpd
```
Ensuite, avec le client snmp (snmpwalk) on vérifie que la machine est bien en mesure de répondre à des demandes snmp

```bash
snmpwalk -v2c -c public localhost
```
![image](https://github.com/user-attachments/assets/60cc3fb5-62e3-4b02-802a-74d30f1b4595)

On constate que la machine nous renvoie bien un certain nombre d'informations.

On installe snmp de la même façon sur le second hyperviseur, et sur toutes les autres machines linux qu'on veut monitorer.

#### 4.2 ajout du service snmp sur des machines Windows

Installons d'abord snmp sur notre serveur Windows (cfr labo 3).

Pour cela, on va dans Manage -> Add roles and features -> Features -> snmp:

![image](https://github.com/user-attachments/assets/521692e5-6e8e-4e8a-9ee1-36fefd2fbfe1)

Ensuite, on doit configurer le service snmp en ouvrant l'utilitaire de gestion des services:

![image](https://github.com/user-attachments/assets/90933536-1612-4ab4-ac8d-53d88e10448b)

Dans les propriétés, on choisit l'onglet sécurité, de façon à pouvoir indiquer la valeur du "community string" à utiliser, et, comme pour snmp sur les machines linux, de quels serveurs distant on doit servir les requêtes:

![image](https://github.com/user-attachments/assets/aa2c1981-c159-4f16-bb03-3fe4df6aa8ac)

Et ensuite, on rédémarre le service:

![image](https://github.com/user-attachments/assets/faf66409-9578-4382-87a0-5f36676736ad)

Dernière étape, on doit s'assurer que le firewall de la machine Windows permet le passage des requêtes de type snmp (i.e. en ouvrant le port udp 161):

![image](https://github.com/user-attachments/assets/5ed481b5-3af5-4597-bd1f-da65efea035b)

Advanced settings:

![image](https://github.com/user-attachments/assets/d30fae8b-f01a-41ef-8924-18f0b471791c)

Création d'une nouvelle règle "inbound" permettant l'entrée des requêtes sur le port udp/161

![image](https://github.com/user-attachments/assets/372a79d2-d18b-43f4-8abd-68ece35c9795)

On définit le type de règle à activer:

![image](https://github.com/user-attachments/assets/53b47d1e-dd43-4bf9-942f-1801249a8b38)

On détermine sur quels réseaux on veut activer cette règle.  Dans notre cas, aucun problème de le faire sur tous les réseaux, même si pas strictement nécessaire:
![image](https://github.com/user-attachments/assets/4769edf8-0567-41dd-a71f-d89a6ca3d868)

On donne un nom à notre règle et on finalise:
![image](https://github.com/user-attachments/assets/198b753e-c4f0-4294-871e-2906294a8caf)


Pour vérifier que ça marche, on va utiliser le client snmpwalk, cette fois-ci depuis la machine librenms:

![image](https://github.com/user-attachments/assets/1c89d8a6-9c09-4dc3-855b-e16656701439)

On procède de la même façon pour les autres serveurs Windows.

Pour la machine Windows 10 Home, la procédure est légèrement différente pour activer la "feature" snmp vu que snmp n'est pas censé être activé sur ce genre de machine. Il n'y a donc pas d'interface utilisateur graphique (GUI) mais on peut quand même installer le service et le configurer via command line et powershell (in admin mode):

```bash
# install with powsershell
Add-WindowsCapability -Online -Name "SNMP.Client~~~~0.0.1.0"

#check:
Get-WindowsCapability -Online | Where-Object {$_.Name -like "SNMP.Client*"}

# start and make permanent
Start-Service SNMP
Set-Service -Name SNMP -StartupType Automatic

# open firewall for port 161 
New-NetFirewallRule -DisplayName "Allow SNMP Port 161" -Direction Inbound -Protocol UDP -LocalPort 161 -Action Allow

# check:
Get-NetFirewallRule -DisplayName "Allow SNMP Port 161"
netstat -an | findstr ":161"
```
#### 4.3 Ajout de hosts à monitorer dans LibreNMS

Maintenant que nos machines sont en mesure de répondre à des requêtes snmp, on peut les ajouter à notre système de monitoring.
Pour cela, on accède à notre application web LibreNMS, menu Devices -> Add Device

![image](https://github.com/user-attachments/assets/8cbd139f-1f9f-47cd-b349-d46fb05db897)

Ajoutons d'abord notre 1er hyperviseur (172.16.0.43), en précisant la version du protocole snmp à utiliser (v2c) et la "community string", "public" dans notre cas:

![image](https://github.com/user-attachments/assets/36e13cc9-5f0a-4e3a-98ee-e34fbb79e9c6)

Nous procédons de la même façon pour le 2e hyperviseur (172.16.0.243), ainsi que pour notre serveur Windows du labo 3 (10.43.0.101).

Tant qu'on y est, nous ajoutons dans la liste des hosts à monitorer une machine (debian, notre vm0 du labo 1) sur laquelle on n'a pas installé le service snmp, et pour laquelle LibreNMS ne pourra nous donner que des informations basiques (up ou down, durée pour répondre à un ping)

![image](https://github.com/user-attachments/assets/c44071b9-5ccd-4243-9b02-f9f9a716df8c)

Quand on va dans Devices -> All devices, on peut voir tous les appareils que LibreNMS est capable de monitorer:

![image](https://github.com/user-attachments/assets/1cc2742d-efc5-4bef-8508-f8ad6e500217)

Après un certain temps, LibreNMS accumule des informations relativement détaillées, en fonction des configurations snmp respectives des différents appareils monitorés, potentiellement aussi diverses que l'utilisation du cpu, de la mémoire, de l'espace disque, du réseau, la température des cpus, la vitesse de rotation des ventilateurs, etc

![image](https://github.com/user-attachments/assets/f73d5a41-be22-473c-ae0e-24002337f959)

![image](https://github.com/user-attachments/assets/008247da-5f23-4b62-832a-7c2b0d257bc4)

![image](https://github.com/user-attachments/assets/bd0c82de-8ba7-4e5e-94fa-a2d7d5a0c93d)

![image](https://github.com/user-attachments/assets/c0acd511-224e-4d17-b18c-6b9c51d4007b)


#### 4.4 Wireshark captures

Pour mieux comprendre le protocole snmp, nous avons utilisé wireshark.  Dans la capture d'écran ci-dessous, on peut constater plusieurs choses:
- l'interface scannée par wireshark est ens19 de la vm0, qui est sur le même réseau (vlan 431) que les différentes machines monitorées
- le filtre des packets est "snmp"
- on peut remarquer que le LibreNMS serveur envoie des requêtes (get-request) d'un ou plusieurs OID (de la forme 1.3.6.1.2...) aux différents hosts qu'on lui a demandé de monitorer
- les hosts répondent (get-response) avec les valeurs des OID demandés
- dans la sous-fenêtre avec les détails on peut remarquer la présence de la "community string" (public)
- dans cette même sous-fenêtre des détails, pour la ligne surlignée dans l'écran principal, à savoir la réponse de l'hyperviseur proxmox hyp-431 (172.16.0.43), on voit la valeur d'un OID particulier: iso.3.6.1.2.1.25.1.4.0 = STRING: "BOOT_IMAGE=/boot/vmlinuz-6.8.4-2-pve root=/dev/mapper/pve-root ro quiet; dans le contexte SNMP, iso.3.6.1.2.1.25.1.4.0 correspond à l’OID du champ hrSystemInitialLoadParameters issu du Host Resources MIB (HR-MIB); c’est un champ textuel dont l’objectif est d’indiquer les paramètres passés au système d’exploitation (ou au noyau) lors de son démarrage (par exemple, des options ou drapeaux de démarrage)

![image](https://github.com/user-attachments/assets/57bb7783-563b-419c-ad7f-1fd889fea4ba)

### 5. Synthèse

#### Qu'est-ce que le SNMP et à quoi sert-il ?
Le SNMP (Simple Network Management Protocol) est un protocole de la couche application du modèle TCP/IP conçu pour faciliter la gestion et le monitoring des équipements réseau. Il permet de collecter et de transmettre des données entre un gestionnaire (manager) et des dispositifs connectés, comme des routeurs, des switches ou des imprimantes par exemple.

En gros, le SNMP est utilisé pour superviser plusieurs appareils au sein d’un réseau, ce qui offre une vue centralisée sur leur état et leurs performances. Ce protocole repose sur plusieurs composants essentiels :

Superviseur (manager) : responsable de la gestion des équipements.
Nœuds (nodes) : dispositifs connectés au réseau.
Agents SNMP : logiciels intégrés dans les équipements pour transmettre les données.
MIB (Management Information Base) : base de données des informations disponibles.
OID (Object Identifier) : identifiants uniques pour accéder aux informations spécifiques.
Community strings : méthode d’authentification utilisée dans les anciennes versions.

####  MIB et OID

La MIB est une base de données qui regroupe tout ce qu’un équipement peut surveiller. Elle se divise en deux types d’objets :

Objets scalaires : surveillent une seule donnée, comme la température d’un appareil.
Objets tabulaires : suivent des données organisées sous forme de tableau, comme les statistiques de chaque interface réseau d’un switch.
Les OID, ou Object Identifiers, sont des adresses uniques qui pointent vers des éléments précis dans la MIB. Par exemple :

Sur une imprimante : l’OID peut identifier l’état de la cartouche d’encre.
Sur un switch : il peut indiquer le trafic sur une interface réseau.

####  Les versions de SNMP

SNMPv1/v2c
Ces versions utilisent un système d’authentification simplifié basé sur les community strings. Ces "clés", comme "public", agissent comme des mots de passe mais ne garantissent pas la sécurité, car les communications ne sont pas chiffrées.

SNMPv3
La version 3 améliore considérablement la sécurité :

Utilisation de noms d’utilisateur et de mots de passe spécifiques à chaque appareil.
Chiffrement des communications pour garantir la confidentialité.
Intégrité des données : vérification qu’elles n’ont pas été modifiées en transit.
Authentification de la source pour confirmer l’identité de l’expéditeur.
Protection contre les attaques de type "Man-In-The-Middle" (MIM).
Avec USM (User-Based Security Model), chaque utilisateur possède une clé qui génère un hash pour vérifier l’intégrité des messages échangés.

#### SNMP Traps

Les SNMP Traps sont des notifications automatiques envoyées par un équipement à son manager pour signaler des événements critiques, comme une panne ou le dépassement d’un seuil critique. Contrairement aux requêtes classiques, les traps sont envoyés de manière asynchrone, sans demande préalable.

Il existe deux types de traps :

Standard/génériques : définis par le RFC 1215, avec des événements tels que :
coldStart : redémarrage complet.
linkDown/linkUp : état des interfaces réseau.
Spécifiques à l’entreprise : personnalisables pour répondre à des besoins particuliers.
En résumé, le SNMP est un outil essentiel pour superviser les réseaux, fournissant des mécanismes simples mais efficaces pour collecter, analyser et sécuriser les données des équipements connectés.

### Bibliographie

[https://fr.wikipedia.org/wiki/Simple_Network_Management_Protocol](https://fr.wikipedia.org/wiki/Simple_Network_Management_Protocol)
[https://docs.librenms.org/Installation/Install-LibreNMS/#enable-lnms-command-completion](https://docs.librenms.org/Installation/Install-LibreNMS/#enable-lnms-command-completion)
[https://www.paessler.com/it-explained/what-is-an-snmp-community-string](https://www.paessler.com/it-explained/what-is-an-snmp-community-string)
[https://www.fortinet.com/fr/resources/cyberglossary/simple-network-management-protocol#:~:text=SNMP%20permet%20aux%20administrateurs%20de,plus%20efficacement%20dans%20le%20r%C3%A9seau.](https://www.fortinet.com/fr/resources/cyberglossary/simple-network-management-protocol#:~:text=SNMP%20permet%20aux%20administrateurs%20de,plus%20efficacement%20dans%20le%20r%C3%A9seau)