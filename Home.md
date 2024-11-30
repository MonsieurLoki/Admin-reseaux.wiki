# Rapport de laboratoire 2 - Administration des réseaux (Pratique)

**Contributeur : Gaspard Derruine**

## Introduction
Ce rapport explique le déroulement du laboratoire 2 du cours T3012 - Administration des réseaux (Pratique), dans lequel l'objectif était de mettre en place et de configurer un cluster Proxmox. Ce cluster permet de gérer des machines virtuelles réparties sur deux hyperviseurs, d'effectuer des migrations entre ces hyperviseurs et de configurer un stockage partagé via iSCSI.

Le laboratoire s'est divisé en plusieurs étapes : la configuration réseau, la création des bridges, la mise en place du cluster, la configuration du stockage SAN et enfin, la migration des machines virtuelles.

## Prérequis et préparation du laboratoire
Avant de commencer les configurations nécessaires, il était impératif de préparer l'infrastructure de base sur les deux hyperviseurs, *"hyp-stu-241"* et *"hyp-stu-242"*.

*Hyp-stu-241* est notre hyperviseur principal qui héberge déjà plusieurs machines virtuelles et ressources réseau.  
*Hyp-stu-242* a été ajouté en tant que deuxième hyperviseur, avec l'adresse IP `172.16.0.224`.

Les configurations se basent sur celles déjà établies lors du Labo 1. Pour pouvoir utiliser les mises à jour de sécurité sans abonnement payant à Proxmox, nous avons modifié les fichiers de configuration APT des deux hyperviseurs en supprimant les sources payantes et en ajoutant les sources gratuites.

Nous avons utilisé la commande suivante dans la console de chacun de nos hyperviseurs pour vider les sources existantes et remplacer le contenu du fichier `/etc/apt/sources.list` :

```bash
rm /etc/apt/sources.list.d/*
```
On a ensuite remplacer le contenu du fichier `/etc/apt/sources.list` par ceci:
```bash
deb http://ftp.debian.org/debian bookworm main contrib
deb http://ftp.debian.org/debian bookworm-updates main contrib
# Proxmox VE pve-no-subscription repository provided by proxmox.com,
# NOT recommended for production use
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
# security updates
deb http://security.debian.org/debian-security bookworm-security main contrib
```

## Configuration des interfaces réseau
Les interfaces réseau sont cruciales pour assurer la communication entre les hyperviseurs, ainsi qu'avec les machines virtuelles. Voici la configuration des interfaces sur chaque hyperviseur :

### Hyperviseur *"hyp-stu-241"*
| Interface réseau | MAC adresse             | Bridge Linux associé |
|------------------|-------------------------|-----------------------|
| enp6s18          | bc:24:11:5e:la:6a       | vmbr0                 |
| enp6s19          | bc:24:11:52:25:3c       | migration             |
| enp6s20          | bc:24:11:bf:77:a6       | san                   |
| enp6s21          | bc:24:11:5e:la:6a       | lan                   |

### Hyperviseur *"hyp-stu-242"*
| Interface réseau | MAC adresse             | Bridge Linux associé |
|------------------|-------------------------|-----------------------|
| enp6s18          | bc:24:11:e4:8e:b9       | vmbr0                 |
| enp6s19          | bc:24:11:63:e5:5c       | migration             |
| enp6s20          | bc:24:11:70:0a:61       | san                   |
| enp6s21          | bc:24:11:cd:35:24       | lan                   |

Sur chaque hyperviseur, les interfaces physiques ont été assignées à des bridges spécifiques afin de séparer les réseaux utilisés par les machines virtuelles et le stockage.

## Création des bridges réseau
Les bridges sont des interfaces virtuelles permettant de connecter les machines virtuelles au réseau physique. Pour ce laboratoire, nous avons créé trois bridges Linux sur chaque hyperviseur : *san*, *migration*, et *lan*.

### Bridge *san*
Le bridge *san* est dédié à la gestion du stockage entre les deux hyperviseurs. Nous avons attribué les adresses IP suivantes :

- *"hyp-stu-241"* : `10.250.2.24`
- *"hyp-stu-242"* : `10.250.2.224`

Un MTU de 9000 a été configuré pour améliorer la performance des transferts de données en réduisant le nombre de paquets traités par le réseau.

### Bridge *migration*
Le bridge *migration* est utilisé pour la migration des machines virtuelles entre les hyperviseurs. Ce bridge est configuré avec les adresses IP suivantes :

- *"hyp-stu-241"* : `10.250.24.24`
- *"hyp-stu-242"* : `10.250.24.224`

### Bridge *lan*
Le bridge *lan* est utilisé pour la communication interne entre les machines virtuelles des deux hyperviseurs. Ce bridge n’a pas d’adresse IP attribuée, mais l’option VLAN aware a été activée pour permettre une gestion avancée des VLANs.

## Création du cluster Proxmox
Après avoir configuré les bridges réseau, nous avons procédé à la création d'un cluster Proxmox sur l'hyperviseur principal *"hyp-stu-241"*. Cette étape centralise la gestion des nœuds et permet une gestion plus flexible des machines virtuelles et des ressources réseau.

Nous avons créé un cluster en sélectionnant le Datacenter, puis en choisissant l'hyperviseur *"hyp-stu-241"*. Nous avons sélectionné le bridge *migration* pour interconnecter les nœuds du cluster.  
Après la création du cluster, nous avons copié les informations nécessaires pour permettre à l'hyperviseur *"hyp-stu-242"* de rejoindre le cluster.

Sur *"hyp-stu-242"*, nous avons ajouté ce nœud au cluster en utilisant les informations copiées précédemment.

## Configuration du stockage SAN et iSCSI
La configuration du stockage SAN a permis de partager des ressources de stockage entre les deux hyperviseurs. Nous avons utilisé le protocole iSCSI pour créer un stockage partagé, ce qui permet aux deux nœuds du cluster d’accéder à des volumes partagés.

Le portail iSCSI a été configuré avec l'IP `10.250.2.1` et la target associée à notre groupe a été spécifiée. Ensuite, nous avons créé un LVM (Logical Volume Manager) pour héberger les disques virtuels des machines migrées.

## Migration des machines virtuelles
Une partie importante du laboratoire consistait à migrer des machines virtuelles entre les hyperviseurs pour tester la répartition des charges.

Nous avons choisi de migrer la machine virtuelle *VM2* de *"hyp-stu-241"* vers *"hyp-stu-242"*. Cependant, une erreur a été rencontrée en raison de l’utilisation d’un périphérique CD/DVD local qui bloquait la migration. Pour résoudre ce problème, nous avons désactivé ce périphérique dans la configuration de la machine virtuelle.

Une fois la machine virtuelle prête, nous avons lancé la migration en cliquant sur *"Migrate"* et en sélectionnant *"hyp-stu-242"* comme cible de la migration. Une fois le processus terminé, nous avons vérifié que la machine virtuelle était toujours fonctionnelle sur le second hyperviseur et qu’elle était en mesure de communiquer avec *VM1* et avec internet.

## Vérification de la migration
Après la migration de *VM2*, nous avons effectué des tests de connectivité pour vérifier que la machine virtuelle était toujours accessible :

- **Ping entre VM1 et VM2** : Vérification de la communication réseau entre les deux machines virtuelles.
- **Ping vers internet depuis VM1 et VM2** : Vérification de l'accès à internet depuis les machines virtuelles pour confirmer la connectivité extérieure.

Les tests ont confirmé que la migration s'était effectuée correctement et que les machines virtuelles pouvaient toujours communiquer entre elles et avec internet.

## Conclusion
Le laboratoire a permis de configurer et de gérer un cluster Proxmox avec succès. Nous avons mis en place des bridges pour gérer les réseaux, créé un cluster pour la gestion centralisée, configuré un stockage SAN via iSCSI et effectué des migrations de machines virtuelles entre les nœuds du cluster. Après la migration, toutes les machines virtuelles ont conservé leur capacité à communiquer et à accéder à internet.

