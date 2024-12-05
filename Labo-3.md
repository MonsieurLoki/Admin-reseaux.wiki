## Contributeurs :
- **Gaspard Derruine** 
- **Lilian Devroye**
- **Giorgios Doussis**

## Introduction
Ce rapport décrit le déroulement du laboratoire 3 du cours T3012 - Administration des réseaux (Pratique), dont l'objectif était de mettre en place et de configurer une infrastructure Active Directory sous Windows Server 2022. Cette configuration permet de gérer efficacement les utilisateurs, les groupes, les ordinateurs et les stratégies de groupe au sein d'un domaine.

Le laboratoire s'est divisé en plusieurs étapes clés : la préparation de l'environnement, la création des machines virtuelles, l'installation du système d'exploitation, la promotion du serveur en contrôleur de domaine, la gestion des Unités Organisationnelles et enfin, la mise en place de stratégies de groupe (GPO) pour appliquer des politiques de sécurité spécifiques.

## Procédure

### 0. Prérequis
Avant de commencer le Labo 3, il est important d'avoir complété les configurations du **Labo 2**, car nous allons les utiliser comme base.

### Modifications Préliminaires
Pour ce laboratoire, nous devons effectuer quelques ajustements sur l'infrastructure existante.

#### Suppression de l'Espace de Stockage ZFS
Nous commençons par supprimer l'espace de stockage **ZFS** que nous avions créé sur les disques locaux de nos hyperviseurs. Cette suppression est nécessaire pour le remplacer par un nouvel espace de stockage de type "Directory", mieux adapté pour stocker les images ISO volumineuses de **Windows Server 2022**.

1. Nous allons dans l'onglet **ZFS** de l'un de nos hyperviseurs.
2. Nous cliquons sur **More**, puis sélectionnons **Destroy**.
3. Un message de confirmation apparaît, on entre le nom du volume ZFS et confirmons en cliquant sur **Remove**.
![zfs](https://github.com/user-attachments/assets/7453e183-a4b6-454e-8050-32bab7238414)
![zfs](https://github.com/user-attachments/assets/4cc42875-2448-470b-85ea-db3e587a0445)
4. Ensuite, nous supprimons également cet espace de stockage dans l'onglet **Storage** de notre cluster **Datacenter**.

#### Création d'un Nouvel Espace de Stockage de Type Directory
Nous créons ensuite deux espaces de stockage de type **"Directory"** pour remplacer le ZFS.

1. Sur l'hyperviseur *"hyp-stu-241"* :
   - Nous allons dans **Disks**, puis **Directory**.
   - Nous cliquons sur **Create: Directory** et choisissons le premier disque disponible pour le stockage.
   
![directory](https://github.com/user-attachments/assets/cdae5c06-77e8-4e52-ab22-57a77b3a69a1)

2. Sur le cluster :
   - Dans l'onglet **Storage**, nous cliquons sur **Add** et sélectionnons **Directory**.
   - Nous choisissons les deux hyperviseurs dans **Node** pour que les deux puissent accéder à cet espace de stockage.
   - Pour le **Content**, nous sélectionnons **ISO image**, car cet espace servira à stocker les images ISO des machines virtuelles.

![directory](https://github.com/user-attachments/assets/de536879-98b3-48fc-b32b-36974e7bfa9d)

### 1. Création des Machines Virtuelles Windows Server 2022

#### 1.1. Téléchargement des Images ISO
Pour créer nos machines virtuelles **Windows Server 2022**, nous avons besoin de deux images ISO :

- Image de **Windows Server 2022** : [https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US)
- Image des **drivers VirtIO** : [https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)

Pour télécharger ces images :

1. Nous allons dans **Storage** sous notre hyperviseur, puis dans l'espace de stockage **Directory** que nous venons de créer.
2. On va dans l'onglet **ISO Images** et cliquons sur **Download from URL**.
3. Nous entrons l'URL correspondante pour chaque image et lançons le téléchargement.

![iso](https://github.com/user-attachments/assets/3bb7c104-49d4-432c-aff6-d76a4c224173)
![iso](https://github.com/user-attachments/assets/d4f0487a-9851-4bb6-829b-05767dd07aec)

#### 1.2. Création des Machines Virtuelles
Dans le cadre de la mise en place de l'**Active Directory**, nous créons deux machines virtuelles **Windows Server 2022** :

- **Le serveur** : qui jouera le rôle de contrôleur de domaine.
- **Le client** : qui sera membre du domaine.

Nous suivons la procédure standard pour créer ces machines virtuelles, en nous assurant de bien configurer les ressources (**CPU**, **RAM**, **stockage**) et de sélectionner les images ISO que nous avons téléchargées.
Voici le lien de la procédure que nous avons suivis : 

### 2. Installation du Système d'Exploitation Windows Server 2022

#### 2.1. Installation du Système d'Exploitation
Nous procédons à l'installation de **Windows Server 2022** sur les deux machines virtuelles en suivant les étapes habituelles :

1. Démarrage de la machine virtuelle avec l'image ISO de **Windows Server 2022** montée.
2. Suivi des étapes de l'assistant d'installation de Windows, en choisissant les options par défaut ou celles qui conviennent à notre environnement.

#### 2.2. Connexion au Compte Administrateur
Une fois l'installation terminée et la machine virtuelle redémarrée, nous arrivons sur l'écran de connexion.

1. Comme le raccourci clavier **"Ctrl+Alt+Delete"** ne fonctionne pas dans la console virtuelle, nous utilisons la barre d'outils située à gauche de l'écran.
2. Nous cliquons sur l'icône correspondante pour envoyer le signal **"Ctrl+Alt+Delete"** à la machine virtuelle.
3. Nous saisissons le mot de passe de l'administrateur pour nous connecter.

### 3. Configurations de Base des Machines Virtuelles
Nous effectuons les configurations suivantes sur les deux machines, le serveur et le client.

#### 3.1. Installation d'une Carte Réseau
À l'ouverture du **Server Manager**, nous remarquons qu'aucune carte réseau n'est installée.

1. Nous montons l'image ISO des **drivers VirtIO** sur la machine virtuelle.
2. Nous naviguons jusqu'au dossier contenant le programme d'installation, par exemple **virtio-win-gt-x64**.
3. Nous lançons l'assistant d'installation et suivons les étapes pour installer les drivers réseau.
4. Une fois l'installation terminée, une carte réseau **"Ethernet"** apparaît dans le **Server Manager**.

#### 3.2. Attribution d'une Adresse IP
Pour configurer une adresse IP statique :

1. Nous cliquons sur le texte bleu à côté de **"Ethernet"** dans le **Server Manager** pour ouvrir les **Network Connections**.
2. Nous faisons un clic droit sur **"Ethernet"** et sélectionnons **Properties**.
3. Nous double-cliquons sur **Internet Protocol Version 4 (TCP/IPv4)**.
4. Nous choisissons **"Use the following IP address"** et entrons les informations nécessaires :
   - Adresse IP
   - Masque de sous-réseau
   - Passerelle par défaut
   - Serveur DNS

#### 3.3. Modification du Fuseau Horaire
Pour ajuster le fuseau horaire :

1. Dans le **Server Manager**, nous cliquons sur le texte bleu à côté de **"Time zone"**.
2. Nous sélectionnons **"(UTC+01:00) Brussels"** dans la liste des fuseaux horaires.

#### 3.4. Renommage de la Machine Virtuelle
Pour faciliter l'identification des machines :

1. Nous cliquons sur le texte bleu à côté de **"Computer name"** dans le **Server Manager**.
2. Nous cliquons sur **"Change"** et entrons le nouveau nom de la machine (par exemple, **"ServeurAD"** pour le serveur et **"Client1"** pour le client).
3. Nous appliquons les changements et redémarrons la machine pour que le nouveau nom soit pris en compte.

#### 3.5. Vérification
Après le redémarrage :

1. Nous acceptons que la machine soit détectable sur le réseau lorsque le pare-feu nous le demande.
2. Nous vérifions que la connexion réseau est active et que nous avons accès à Internet en ouvrant un navigateur ou en utilisant la commande `ping`.

### 4. Configuration du Contrôleur de Domaine
Les étapes suivantes sont réalisées sur la machine virtuelle qui servira de serveur.

#### 4.1. Ajout des Rôles et Fonctionnalités
Pour transformer notre serveur en contrôleur de domaine :

1. Dans le **Server Manager**, nous cliquons sur **Manage**, puis **Add Roles and Features**.
2. Nous suivons l'assistant en choisissant une **Installation basée sur un rôle ou une fonctionnalité**.
3. Nous sélectionnons notre serveur comme destination.
4. Dans la liste des rôles, nous cochons :
   - **Active Directory Domain Services**
   - **DHCP Server**
   - **DNS Server**
5. À chaque fois, nous cliquons sur **Add Features** lorsque la fenêtre contextuelle apparaît.
6. Dans les fonctionnalités, nous ajoutons **Group Policy Management**.
7. Nous poursuivons jusqu'à la fin de l'assistant et cliquons sur **Install**.

#### 4.2. Promotion du Serveur en Contrôleur de Domaine
Après l'installation des rôles, une notification apparaît dans le **Server Manager** :

1. Nous cliquons sur **"Promote this server to a domain controller"**.
2. Comme nous créons un nouveau domaine, nous choisissons **"Add a new forest"** et entrons **"stu24.lab"** comme nom de domaine racine.
3. Nous laissons les options par défaut, cochons **"Domain Name System (DNS) server"** et définissons un mot de passe pour le **"Directory Services Restore Mode (DSRM)"**.
4. Nous passons les étapes suivantes en acceptant les valeurs par défaut ou en ajustant si nécessaire.
5. Nous lançons l'installation en cliquant sur **Install**.
6. La machine redémarre automatiquement une fois l'installation terminée.

#### 4.3. Vérification
Après le redémarrage :

1. Nous constatons que le compte administrateur est maintenant associé au domaine **"STU24"**.
2. Nous ouvrons une invite de commandes et exécutons `dcdiag` pour vérifier que le contrôleur de domaine fonctionne correctement et que les services DNS sont opérationnels.

## 5. Organisation des Unités
Pour structurer efficacement notre **Active Directory**, nous avons décidé de créer de nouvelles **Unités Organisationnelles (OU)**. Les OU que nous avons créées sont les suivantes :

- **utilisateurs**
- **groupes**
- **ordinateurs**

### 5.1. Création d'une Unité Organisationnelle
Pour ajouter une nouvelle OU, nous nous rendons dans le menu **"Tools"** et sélectionnons **"Active Directory Users and Computers"**.

1. Dans la console qui s'ouvre, nous effectuons un clic droit sur le nom de notre domaine **stu24.lab**.
2. Dans le menu contextuel, nous choisissons **"New"** puis **"Organizational Unit"**.
3. Une fenêtre s'ouvre alors, nous permettant de nommer notre OU. Nous saisissons le nom souhaité et cliquons sur **"OK"** pour la créer.

### 5.2. Création d'un Utilisateur
Pour ajouter un nouvel utilisateur, nous naviguons jusqu'à l'OU **"utilisateurs"**, faisons un clic droit dessus, puis sélectionnons **"New"** et **"User"**.

1. Nous remplissons les informations requises, telles que le prénom, le nom et le nom d'utilisateur dans le domaine.
2. Ensuite, nous définissons un mot de passe que l'utilisateur pourra modifier lors de sa première connexion.
3. Enfin, nous cliquons sur **"Finish"** pour finaliser la création de l'utilisateur.

### 5.3. Création d'un Groupe
Pour créer un nouveau groupe, nous faisons un clic droit sur l'OU **"groupes"**, puis nous sélectionnons **"New"** et **"Group"**.

1. Nous saisissons le nom du groupe et conservons les paramètres par défaut pour le type et la portée du groupe.

### 5.4. Ajout d'un Utilisateur à un Groupe
Pour ajouter un utilisateur à un groupe, nous allons dans l'OU **"utilisateurs"**, faisons un clic droit sur l'utilisateur concerné et choisissons **"Add to a group"**.

1. Nous entrons le nom du groupe dans lequel nous souhaitons ajouter l'utilisateur, puis cliquons sur **"Check Names"** pour valider.
2. Pour vérifier que l'utilisateur a bien été ajouté au groupe, nous pouvons consulter l'onglet **"Member Of"** dans les propriétés de l'utilisateur.

## 6. Intégration d'un Ordinateur au Domaine
Nous allons maintenant ajouter notre machine virtuelle cliente au domaine **stu24.lab**.

### 6.1. Configuration du Serveur DNS sur la Machine Client
Pour que la machine cliente puisse rejoindre le domaine, elle doit utiliser le contrôleur de domaine comme serveur DNS principal. Nous modifions donc les paramètres réseau de la machine client en spécifiant l'adresse IP du **WIN-SERVER** comme serveur DNS.

### 6.2. Joindre l'Ordinateur au Domaine
Sur la machine cliente, nous accédons au **Server Manager** et cliquons sur le texte bleu à côté de **"Computer Name"**. Dans la fenêtre qui s'ouvre, sous l'onglet **"Member Of"**, nous sélectionnons **"Domain"** et saisissons **stu24.lab**.

1. Une invite de connexion apparaît, nous demandant des identifiants avec les droits nécessaires pour joindre le domaine. Nous utilisons les informations de l'utilisateur que nous avons créé précédemment.
2. Une fois l'opération terminée, un message nous informe que l'ordinateur a été ajouté avec succès au domaine **stu24.lab**.

### 6.3. Déplacement de l'Ordinateur dans l'OU Appropriée
De retour sur le contrôleur de domaine **WIN-SERVER**, nous ouvrons **"Active Directory Users and Computers"** depuis le menu **"Tools"**. Nous constatons que la machine cliente apparaît désormais dans le domaine. Nous la déplaçons vers l'OU **"ordinateurs"** que nous avions créée.

## 7. Gestion des Politiques de Domaine

### 7.1. Création d'un Objet de Stratégie de Groupe (GPO)
Nous allons créer un **GPO** nommé **"Etudiants Policy"** pour définir des droits spécifiques aux utilisateurs du groupe **"etudiants"**. Pour cela, nous ouvrons **"Group Policy Management"** via le menu **"Tools"**.

1. Dans l'arborescence du domaine **stu24.lab**, nous faisons un clic droit sur **"Group Policy Objects"** et choisissons **"New"**.
2. Nous saisissons le nom du GPO et cliquons sur **"OK"** pour le créer.
3. Pour modifier les paramètres du GPO, nous faisons un clic droit dessus et sélectionnons **"Edit"**.
4. Dans l'éditeur de stratégie de groupe, nous pouvons configurer les paramètres souhaités.

### 7.2. Configuration des Paramètres NTP
Dans l'éditeur de stratégie de groupe, nous naviguons jusqu'au dossier **"Time Providers"**.

1. Nous activons les deux paramètres liés au **Windows NTP Client** en double-cliquant sur chacun d'eux et en sélectionnant **"Enabled"**.
2. Après activation, les paramètres apparaissent comme étant activés.

### 7.3. Mise en Place d'une Politique de Complexité des Mots de Passe
Nous nous rendons dans **"Account Policies"** puis **"Password Policy"** pour accéder aux politiques de mots de passe.

1. Nous activons le paramètre **"Password must meet complexity requirements"** en le double-cliquant et en sélectionnant **"Enabled"**.
2. Le paramètre apparaît désormais comme activé.

### 7.4. Autorisation du Bureau à Distance (RDP) pour les Utilisateurs
Pour permettre aux membres du groupe **"etudiants"** d'utiliser le **Bureau à Distance**, nous modifions le paramètre **"Allow users to connect remotely by using Remote Desktop Services"** situé dans **"Connections"** sous **"Remote Desktop Sessions"**.

1. Nous activons le paramètre en sélectionnant **"Enabled"**.
2. Nous confirmons que le paramètre est bien activé.

### 7.5. Liaison du GPO au Groupe
Pour que les paramètres du GPO s'appliquent au groupe **"etudiants"**, nous devons lier le GPO à l'OU correspondante.

1. Nous faisons un clic droit sur l'OU **"groupes"** et choisissons **"Link an Existing GPO"**.
2. Dans la fenêtre qui s'ouvre, nous sélectionnons notre domaine **stu24.lab** et le GPO **"Etudiants Policy"**.
3. Ensuite, nous ajustons le filtrage de sécurité du GPO :
   - Dans les propriétés du GPO **"Etudiants Policy"**, nous allons dans l'onglet **"Security Filtering"**.
   - Nous ajoutons le groupe **"etudiants"** en cliquant sur **"Add"**.
   - Nous retirons **"Authenticated Users"** pour que seuls les membres du groupe **"etudiants"** soient affectés par ce GPO.
   
Ainsi, les paramètres du GPO **"Etudiants Policy"** s'appliqueront uniquement aux utilisateurs du groupe **"etudiants"**.

## Conclusion
En résumé, nous avons mis en place une infrastructure **Active Directory** opérationnelle sur **Windows Server 2022**. Après avoir ajusté notre environnement, créé les machines virtuelles et effectué les configurations de base, nous avons structuré notre domaine avec des **Unités Organisationnelles**, des **utilisateurs**, des **groupes** et des **GPO spécifiques**. Cela nous a permis de comprendre et d'appliquer les principes essentiels de l'administration réseau sous Windows.

