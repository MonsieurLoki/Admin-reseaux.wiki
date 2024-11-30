# Rapport de laboratoire 2 - Administration des réseaux (Pratique)

**Contributeur : Gaspard Derruine**

## Introduction
Ce rapport explique le déroulement du laboratoire 2 du cours T3012 - Administration des réseaux (Pratique), dans lequel l'objectif était de mettre en place et de configurer un cluster Proxmox. Ce cluster permet de gérer des machines virtuelles réparties sur deux hyperviseurs, d'effectuer des migrations entre ces hyperviseurs et de configurer un stockage partagé via iSCSI.

Le laboratoire s'est divisé en plusieurs étapes : la configuration réseau, la création des bridges, la mise en place du cluster, la configuration du stockage SAN et enfin, la migration des machines virtuelles.

## Prérequis et préparation du laboratoire
Avant de commencer les configurations nécessaires, il était impératif de préparer l'infrastructure de base sur les deux hyperviseurs, *"hyp-stu-431"* et *"hyp-stu-432"*.

*Hyp-stu-431* est notre hyperviseur principal qui héberge déjà plusieurs machines virtuelles et ressources réseau.  
*Hyp-stu-432* a été ajouté en tant que deuxième hyperviseur, avec l'adresse IP `172.16.0.243`.

Les configurations se basent sur celles déjà établies lors du Labo 1. Pour pouvoir utiliser les mises à jour de sécurité sans abonnement payant à Proxmox, nous avons modifié les fichiers de configuration APT des deux hyperviseurs en supprimant les sources payantes et en ajoutant les sources gratuites.

### Modification des sources APT

Nous avons utilisé la commande suivante dans la console de chaque hyperviseur pour vider les sources existantes et remplacer le contenu du fichier `/etc/apt/sources.list` :

```bash
rm /etc/apt/sources.list.d/*
```
Ensuite, nous avons remplacé le contenu du fichier /etc/apt/sources.list par ceci :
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
Voici la configuration des interfaces sur chaque hyperviseur :

### Hyperviseur *"hyp-stu-431"*
| Interface réseau | MAC adresse             | Bridge Linux associé |
|------------------|-------------------------|-----------------------|
| enp6s18          | bc:24:11:a8:07:69       | vmbr0                 |
| enp6s19          | bc:24:11:8f:8f:9a       | migration             |
| enp6s20          | bc:24:11:9f:4a:f3       | san                   |
| enp6s21          | bc:24:11:b1:4e:8f       | lan                   |

### Hyperviseur *"hyp-stu-432"*
| Interface réseau | MAC adresse             | Bridge Linux associé |
|------------------|-------------------------|-----------------------|
| enp6s18          | bc:24:11:8c:ef:28       | vmbr0                 |
| enp6s19          | bc:24:11:03:1e:34       | migration             |
| enp6s20          | bc:24:11:a0:0c:7c       | san                   |
| enp6s21          | bc:24:11:35:c8:b6       | lan                   |

Sur chaque hyperviseur, les interfaces physiques ont été assignées à des bridges spécifiques afin de séparer les réseaux utilisés par les machines virtuelles et le stockage.

## Création des bridges réseau
Les bridges sont des interfaces virtuelles permettant de connecter les machines virtuelles au réseau physique. Pour ce laboratoire, nous avons créé trois bridges Linux sur chaque hyperviseur : *san*, *migration*, et *lan*.

### Création des bridges via l'interface web de Proxmox
1. Connectez-vous à l'interface web de Proxmox en utilisant votre navigateur, en entrant l'adresse IP de votre hyperviseur (par exemple, `https://172.16.0.243:8006` pour *hyp-stu-432*).
2. Allez dans l'onglet **Datacenter** (en haut à gauche) puis sélectionnez le premier hyperviseur (par exemple *hyp-stu-431*) dans le menu à gauche.
3. Allez ensuite dans l'onglet **Network** pour afficher les interfaces réseau.
4. Cliquez sur **Create** (en haut à droite) et sélectionnez **Linux Bridge**.

### Bridge *san*
Le bridge *san* est dédié à la gestion du stockage entre les deux hyperviseurs. Nous avons attribué les adresses IP suivantes :

- *"hyp-stu-431"* : `10.250.4.43`
- *"hyp-stu-432"* : `10.250.4.243`

Un MTU de 9000 a été configuré pour améliorer la performance des transferts de données en réduisant le nombre de paquets traités par le réseau. Dans l'interface Proxmox, après avoir sélectionné "Create Linux Bridge", configurez le MTU dans les options avancées et reliez-le à l'interface physique enp6s20.

![bridge san](https://github.com/user-attachments/assets/852eb8e0-5cb6-44a3-852a-cdd2fe297321)
Si il y a une erreur qui apparait pour le MTU, il faut aussi aller changer le MTU de l'interface physique à 9000.

![bridge san](https://github.com/user-attachments/assets/8bdf4f96-a6d0-4da1-9e2a-06e138c9fb7f)
### Bridge *migration*
Le bridge *migration* est utilisé pour la migration des machines virtuelles entre les hyperviseurs. Ce bridge est configuré avec les adresses IP suivantes :

- *"hyp-stu-431"* : `10.250.43.43`
- *"hyp-stu-432"* : `10.250.43.243`

### Bridge *lan*
Le bridge *lan* est utilisé pour la communication interne entre les machines virtuelles des deux hyperviseurs. Ce bridge n’a pas d’adresse IP attribuée, mais l’option VLAN aware a été activée pour permettre une gestion avancée des VLANs.

## Création du cluster Proxmox
Après avoir configuré les bridges réseau, nous avons procédé à la création d'un cluster Proxmox sur l'hyperviseur principal *"hyp-stu-431"*. Cette étape centralise la gestion des nœuds et permet une gestion plus flexible des machines virtuelles et des ressources réseau.

### Création du cluster sur *"hyp-stu-431"*
1. Dans l'interface web de Proxmox, allez dans le menu **Datacenter**.
2. Sélectionnez l'hyperviseur *"hyp-stu-431"* dans le menu à gauche.
3. Allez dans l'onglet **Cluster**, puis cliquez sur **Create Cluster**.
4. Entrez un nom pour le cluster, par exemple *Proxmox-Cluster*, et sélectionnez le bridge *migration* pour la communication entre les nœuds.
5. Cliquez sur **Create** pour créer le cluster.

### Rejoindre un cluster sur *"hyp-stu-432"*
1. Connectez-vous à l'interface web de Proxmox de *"hyp-stu-432"*.
2. Allez dans l'onglet **Cluster**, puis cliquez sur **Join Cluster**.
3. Copiez les informations du cluster depuis *"hyp-stu-431"* et collez-les dans les champs appropriés sur *"hyp-stu-432"*.
4. Cliquez sur **Join** pour ajouter ce nœud au cluster.

## Configuration du stockage SAN et iSCSI
La configuration du stockage SAN a permis de partager des ressources de stockage entre les deux hyperviseurs. Nous avons utilisé le protocole iSCSI pour créer un stockage partagé, ce qui permet aux deux nœuds du cluster d’accéder à des volumes partagés.

1. Dans l'interface web de Proxmox, allez dans l'onglet **Datacenter** puis sélectionnez **Storage**.
2. Cliquez sur **Add** et sélectionnez **iSCSI**.
3. Dans la fenêtre contextuelle, configurez les paramètres suivants :
   - **ID** : Entrez un nom pour le stockage, par exemple *iSCSI-Storage*.
   - **Portal** : Entrez l'IP du portail iSCSI, par exemple `10.250.4.1`.
   - **Target** : Entrez la target associée à votre groupe.
4. Cliquez sur **Add** pour ajouter le stockage iSCSI.
5. Ensuite, dans l'onglet **Storage**, créez un volume LVM (Logical Volume Manager) en sélectionnant **LVM** et en associant le volume à l'iSCSI précédemment ajouté.

## Migration des machines virtuelles
Une partie importante du laboratoire consistait à migrer des machines virtuelles entre les hyperviseurs pour tester la répartition des charges.

### Migration de VM2
1. Dans l'interface Proxmox, sélectionnez la machine virtuelle *VM2* sur *"hyp-stu-431"*.
2. Cliquez avec le bouton droit sur la machine virtuelle et sélectionnez **Migrate**.
3. Dans la fenêtre contextuelle, choisissez *"hyp-stu-432"* comme cible pour la migration.
4. Cliquez sur **Migrate** pour lancer le processus.
5. Une fois la migration terminée, vérifiez que *VM2* est toujours fonctionnelle sur *"hyp-stu-432"* et qu’elle peut communiquer avec *VM1* et avec internet.

## Vérification de la migration
Après la migration de *VM2*, nous avons effectué des tests de connectivité pour vérifier que la machine virtuelle était toujours accessible :

- **Ping entre VM1 et VM2** : Vérification de la communication réseau entre les deux machines virtuelles.
- **Ping vers internet depuis VM1 et VM2** : Vérification de l'accès à internet depuis les machines virtuelles pour confirmer la connectivité extérieure.

Les tests ont confirmé que la migration s'était effectuée correctement et que les machines virtuelles pouvaient toujours communiquer entre elles et avec internet.

## Conclusion
Le laboratoire a permis de configurer et de gérer un cluster Proxmox avec succès. Nous avons mis en place des bridges pour gérer les réseaux, créé un cluster pour la gestion centralisée, configuré un stockage SAN via iSCSI et effectué des migrations de machines virtuelles entre les nœuds du cluster. Après la migration, toutes les machines virtuelles ont conservé leur capacité à communiquer et à accéder à internet.
