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
Nous allons installer les packages nécessaires pour créer et configurer un serveur de monitoring LibreNMS en exécutant la commande suivante :

```bash
apt install acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-json php-mbstring php-mysql php-snmp php-xml php-zip rrdtool snmp snmpd unzip python3-command-runner python3-pymysql python3-dotenv python3-redis python3-setuptools python3-psutil python3-systemd python3-pip whois traceroute
```

#### 2.1 Installer les packages requis

#### 2.2 Ajouter un utilisateur librenms

#### 2.3 Télécharger LibreNMS

#### 2.4 Définir les permissions

#### 2.5 Installer les dépendances PHP

#### 2.6 Définir le fuseau horaire

#### 2.7 Configurer MariaDB

#### 2.8 Configurer PHP-FPM

#### 2.9 Configurer le serveur Web (nginx)

#### 2.10 Configurer snmpd

#### 2.11 Configurer un Cron job

#### 2.12 Activer le scheduler

#### 2.13 Copier la configuration de logrotate

#### 2.14 Installateur Web


