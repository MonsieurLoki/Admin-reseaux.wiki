## Contributeurs :
- **Gaspard Derruine** (MonsieurLoki)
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

1. Sur l'hyperviseur *"hyp-stu-431"* :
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
Voici le lien de la procédure que nous avons suivie : [Lien](https://github.com/MonsieurLoki/Admin-reseaux/wiki/Cr%C3%A9ation-machine-virtuelle-Windows-Server-2022)

### 2. Installation du Système d'Exploitation Windows Server 2022

#### 2.1. Installation du Système d'Exploitation

Voici le lien de la procédure que nous avons suivie pour installer Windows Server 2022 sur les machines virtuelles : [Lien](https://github.com/MonsieurLoki/Admin-reseaux/wiki/Installation-Windows-Server-2022-sur-une-machine-virtuelle)

#### 2.2. Connexion au Compte Administrateur
Une fois l'installation terminée et la machine virtuelle redémarrée, nous arrivons sur l'écran de connexion.

![image](https://github.com/user-attachments/assets/4b9a0666-3e84-483f-96a1-b3bae142def4)

1. Comme le raccourci clavier **"Ctrl+Alt+Delete"** ne fonctionne pas dans la console virtuelle, nous utilisons la barre d'outils située à gauche de l'écran.
2. Nous cliquons sur l'icône correspondante pour envoyer le signal **"Ctrl+Alt+Delete"** à la machine virtuelle.

![image](https://github.com/user-attachments/assets/640cec13-bf70-4713-9ca6-5e7c976ae91a)

3. Nous saisissons le mot de passe de l'administrateur pour nous connecter.

![image](https://github.com/user-attachments/assets/c541acc3-f8fe-43fe-a90f-44479a137327)

### 3. Configurations de Base des Machines Virtuelles
L'application "Server Manager" va automatiquement s'ouvrir après s'être connecté.
Les configurations suivantes faisant partie du point 3 sont à effectuer sur les deux machines, le serveur et le client.

![image](https://github.com/user-attachments/assets/232469ab-7dec-4011-b412-71a294b08f48)

#### 3.1. Installation d'une Carte Réseau
À l'ouverture du **Server Manager**, nous remarquons qu'aucune carte réseau n'est installée.
C'est nécessaire pour attribuer une adresse IP statique à notre machine. Nous allons donc nous rendre sur le driver VirtiO et utiliser le wizard "virtio-win-gt-x64".

![image](https://github.com/user-attachments/assets/a53a6178-630e-46e5-98af-bfdb3419ed9d)

On clique sur **Next**.

![image](https://github.com/user-attachments/assets/840161c8-7fa8-426a-9563-6ec1b27faa5a)

On accepte les termes et on clique sur **Next**.

![image](https://github.com/user-attachments/assets/be63dc38-8d48-47a8-8eec-7f3ab228f10b)

On laisse par défaut et on on clique sur **Next**.

![image](https://github.com/user-attachments/assets/a4add11b-6f5a-44fb-85c2-7ba563f8789c)

On peut cliquer sur **Install** pour installer la carte réseau.

![image](https://github.com/user-attachments/assets/7fe282c8-98d7-413e-bbe9-ec4ba183f9fe)

On clique sur **Finish** pour finir l'installation.

![image](https://github.com/user-attachments/assets/b690d433-962c-40d3-8643-f266a8c4c3b4)

On peut finalement voir un paramètre Ethernet dans l'interface du Server Manager.

![image](https://github.com/user-attachments/assets/70f590a5-bb7a-4117-a428-ffc0879beb50)

#### 3.2. Attribution d'une Adresse IP
Pour configurer une adresse IP statique :

1. Nous cliquons sur le texte bleu à côté de **"Ethernet"** dans le **Server Manager** pour ouvrir les **Network Connections**.

![image](https://github.com/user-attachments/assets/6fadfa61-cc72-491b-b349-829a3e9cec25)

2. Nous faisons un clic droit sur **"Ethernet"** et sélectionnons **Properties**.

![image](https://github.com/user-attachments/assets/b19a613e-75f6-4e0c-9014-099905a2030e)

3. Nous cliquons sur **Internet Protocol Version 4 (TCP/IPv4)** et sélectionnons **Properties**.

![image](https://github.com/user-attachments/assets/d04bc867-ecdf-49c9-865a-c2c098a1ccca)

4. Nous choisissons **"Use the following IP address"** et entrons les informations nécessaires :
   - Adresse IP
   - Masque de sous-réseau
   - Passerelle par défaut
   - Serveur DNS

![image](https://github.com/user-attachments/assets/c70a8efd-55be-4c9c-87e9-95101da8d7d3)

#### 3.3. Modification du Fuseau Horaire
Pour ajuster le fuseau horaire :

1. Dans le **Server Manager**, nous cliquons sur le texte bleu à côté de **"Time zone"**.
2. Nous sélectionnons **"(UTC+01:00) Brussels"** dans la liste des fuseaux horaires.

![image](https://github.com/user-attachments/assets/ecff9cdb-8ee1-41c2-b799-e3a0cc069a62)

#### 3.4. Renommage de la Machine Virtuelle
Pour faciliter l'identification des machines :

1. Nous cliquons sur le texte bleu à côté de **"Computer name"** dans le **Server Manager**.
2. Nous cliquons sur **"Change"** et entrons le nouveau nom de la machine (par exemple, **"WIN-SERVER"** pour le serveur et **"WIN-CLIENT"** pour le client).

![image](https://github.com/user-attachments/assets/1e158d05-e30e-45c3-bf53-fc301e85ba26)
![image](https://github.com/user-attachments/assets/0d4ecce1-e45d-47d8-b7eb-0abe490c4303)

3. Nous appliquons les changements et redémarrons la machine pour que le nouveau nom soit pris en compte.

![image](https://github.com/user-attachments/assets/b938f942-bd7f-4e0b-b6c2-7598a9a6b8c6)

#### 3.5. Vérification
Après le redémarrage :

1. Nous acceptons que la machine soit détectable sur le réseau lorsque le pare-feu nous le demande.
2. Nous constatons que la connexion réseau est active et que nous avons accès à Internet.

![image](https://github.com/user-attachments/assets/19438ab1-c1d8-4dd3-b70b-6e8da3a1ce34)

### 4. Configuration du Contrôleur de Domaine
Les étapes suivantes sont réalisées sur la machine virtuelle qui servira de serveur.

#### 4.1. Ajout des Rôles et Fonctionnalités
Pour transformer notre serveur en contrôleur de domaine :

1. Dans le **Server Manager**, nous cliquons sur **Manage**, puis **Add Roles and Features**.

![image](https://github.com/user-attachments/assets/3ea865a9-28d5-498a-a62b-6af794adac58)

2. Nous cliquons simplement sur **Next**

![image](https://github.com/user-attachments/assets/18c5d348-f965-464f-ac20-be83a77df266)

3. Nous suivons l'assistant en choisissant **Role-based or feature-based installation**.

![image](https://github.com/user-attachments/assets/1667bfee-4e28-4ad5-8368-e153cf33e24e)

4. Nous sélectionnons notre serveur.

![image](https://github.com/user-attachments/assets/80b044f7-fe59-4346-842b-f3ac63bfc918)

5. Dans la liste des rôles, nous cochons :
   - **Active Directory Domain Services**
   - **DHCP Server**
   - **DNS Server**

![image](https://github.com/user-attachments/assets/d4cae656-2905-4ccf-b4d5-94d29fd7f155)

6. À chaque fois, nous cliquons sur **Add Features** lorsque la fenêtre contextuelle apparaît.

![image](https://github.com/user-attachments/assets/18e849d6-d418-4811-958e-37ca46281103)

7. Dans les fonctionnalités, nous ajoutons **Group Policy Management**.

![image](https://github.com/user-attachments/assets/67d313dc-db46-474e-a633-c97158afe630)

8. Nous poursuivons jusqu'à la fin de l'assistant et cliquons sur **Install**.

![image](https://github.com/user-attachments/assets/f2281054-0117-4566-8cd4-f5f74bb39ac5)
![image](https://github.com/user-attachments/assets/24b08720-adb9-45ba-9949-683158c5f0d7)
![image](https://github.com/user-attachments/assets/1968222b-bd1e-408c-81cb-648186ab1c34)
![image](https://github.com/user-attachments/assets/7ab3cdae-6d2e-42e1-9a85-db5d77da3a42)


#### 4.2. Promotion du Serveur en Contrôleur de Domaine
Après l'installation des rôles, une notification apparaît dans le **Server Manager** :

1. Nous cliquons sur **"Promote this server to a domain controller"**.

![image](https://github.com/user-attachments/assets/c4af23f6-728d-4868-ac24-bede70b38278)

2. Comme nous créons un nouveau domaine, nous choisissons **"Add a new forest"** et entrons **"stu43.lab"** comme nom de domaine racine.

![image](https://github.com/user-attachments/assets/56e1501c-b9b9-426e-b692-d58463a42fe4)

3. Nous sélectionnons **Windows Server 2016**, cochons **"Domain Name System (DNS) server"** ainsi que **Global Catalog (GC)** et définissons un mot de passe pour le **"Directory Services Restore Mode (DSRM)"**.

![image](https://github.com/user-attachments/assets/dad1be81-a9e2-4bb2-a041-79d84e025e6a)

4. On peut cliquer sur **Next** car nous ne pouvons pas créer de délégation DNS.

![image](https://github.com/user-attachments/assets/a881f7ed-74b9-4ad1-ad43-d366dc8fb963)

5. On laisse **STU43** comme nom de domaine NetBIOS et on clique sur **Next**.

![image](https://github.com/user-attachments/assets/38610899-c78c-4594-ac04-bdeb73449458)

6. On laisse par défaut et on clique sur **Next**.

![image](https://github.com/user-attachments/assets/b04bacfd-e326-4bc3-b33b-6599c2a15b35)

7. On peut voir les sélections que nous avons effectuées et cliquées sur **Next**.

![image](https://github.com/user-attachments/assets/d754feba-56e2-4535-a37b-11139c5071d1)

8. On peut finalement terminer la configuration du Domain Controller en cliquant sur **Install**.

![image](https://github.com/user-attachments/assets/2bb8c3c0-cc83-4ff3-854f-e2874c344c52)

La machine redémarre automatiquement une fois l'installation terminée.

#### 4.3. Vérification
Après le redémarrage :

1. Nous constatons que le compte administrateur est maintenant associé au domaine **"STU43"**.

![image](https://github.com/user-attachments/assets/ef103f35-ce0f-4e1d-98e4-b93482abfec8)

2. Nous ouvrons une invite de commandes et exécutons les commandes `dcdiag` et `dcdiag /test:DNS` pour vérifier que le contrôleur de domaine fonctionne correctement et que les services DNS sont opérationnels.

![image](https://github.com/user-attachments/assets/1d6053eb-9c83-46b4-9deb-9d1e5ba5cd3c)

## 5. Organizational Units
Pour structurer efficacement notre **Active Directory**, nous allons créer de nouvelles **Organizational Units (OU)**. Les OU que nous avons créées sont les suivantes :

- **utilisateurs**
- **groupes**
- **ordinateurs**

### 5.1. Création d'un Organizational Units
Pour ajouter une nouvelle OU, nous nous rendons dans le menu **"Tools"** et sélectionnons **"Active Directory Users and Computers"**.

![image](https://github.com/user-attachments/assets/a704772e-8fc8-40b0-b5f6-18580e5cc1b1)

1. Dans la console qui s'ouvre, nous effectuons un clic droit sur le nom de notre domaine **stu43.lab**.
2. Dans le menu contextuel, nous choisissons **"New"** puis **"Organizational Unit"**.

![image](https://github.com/user-attachments/assets/1a92f09b-a051-48e9-8229-7e7091cd9181)

3. Une fenêtre s'ouvre alors, nous permettant de nommer notre OU. Nous saisissons le nom souhaité et cliquons sur **"OK"** pour la créer.

![image](https://github.com/user-attachments/assets/eb096b44-55ab-40b7-af7e-a09091217238)

### 5.2. Création d'un Utilisateur
Pour ajouter un nouvel utilisateur, nous naviguons jusqu'à l'OU **"utilisateurs"**, faisons un clic droit dessus, puis sélectionnons **"New"** et **"User"**.

![image](https://github.com/user-attachments/assets/85b88818-2ef9-4fea-bf23-73d5f7e38d2b)

1. Nous remplissons les informations requises, telles que le prénom, le nom et le nom d'utilisateur dans le domaine.

![image](https://github.com/user-attachments/assets/d57374de-bec1-4647-a5ef-55d23e6ab167)

2. Ensuite, nous définissons un mot de passe que l'utilisateur pourra modifier lors de sa première connexion.

![image](https://github.com/user-attachments/assets/32d32eff-0faa-4bfa-9a1d-5d78ecd9f32c)

3. Enfin, nous cliquons sur **"Finish"** pour finaliser la création de l'utilisateur.

![image](https://github.com/user-attachments/assets/402cda8c-1da8-47ad-b259-2885a6529261)

### 5.3. Création d'un Groupe
Pour créer un nouveau groupe, nous faisons un clic droit sur l'OU **"groupes"**, puis nous sélectionnons **"New"** et **"Group"**.

![image](https://github.com/user-attachments/assets/b4d5f797-2337-45b9-a8c1-714119c46c0a)

1. Nous saisissons le nom du groupe et conservons les paramètres par défaut pour le type et la portée du groupe.

![image](https://github.com/user-attachments/assets/c864eb18-803c-4750-b5ba-6a0f5082e4bb)

### 5.4. Ajout d'un Utilisateur à un Groupe
Pour ajouter un utilisateur à un groupe, nous allons dans l'OU **"utilisateurs"**, faisons un clic droit sur l'utilisateur concerné et choisissons **"Add to a group"**.

![image](https://github.com/user-attachments/assets/2a5bbbaf-68f4-4bd2-831b-e08d53c175de)

1. Nous entrons le nom du groupe dans lequel nous souhaitons ajouter l'utilisateur, puis cliquons sur **"Check Names"** pour valider.

![image](https://github.com/user-attachments/assets/c9b616cf-7696-4044-bf66-23dd9d54605c)

2. Pour vérifier que l'utilisateur a bien été ajouté au groupe, nous pouvons consulter l'onglet **"Member Of"** dans les propriétés de l'utilisateur.

![image](https://github.com/user-attachments/assets/d59f1273-7bb3-4d7d-8f66-2ea92060ceee)

## 6. Intégration d'un Ordinateur au Domaine
On va maintenant ajouter notre machine virtuelle cliente au domaine **stu43.lab**.

### 6.1. Configuration du Serveur DNS sur la Machine Client
Pour que la machine cliente puisse rejoindre le domaine, elle doit utiliser le contrôleur de domaine comme serveur DNS principal. Nous modifions donc les paramètres réseau de la machine client en spécifiant l'adresse IP du **WIN-SERVER** comme serveur DNS.

![image](https://github.com/user-attachments/assets/ba733cc0-264a-4d14-96f9-41beda8cf8c0)

### 6.2. Joindre l'Ordinateur au Domaine
Sur la machine cliente, nous accédons au **Server Manager** et cliquons sur le texte bleu à côté de **"Computer Name"**. Dans la fenêtre qui s'ouvre, sous l'onglet **"Member Of"**, nous sélectionnons **"Domain"** et saisissons **stu43.lab**.

![image](https://github.com/user-attachments/assets/b3d2d88f-ff4f-42bf-a6fe-6a013f2fa9e0)

1. Une invite de connexion apparaît, nous demandant des identifiants avec les droits nécessaires pour joindre le domaine. Nous utilisons les informations de l'utilisateur que nous avons créé précédemment.

![image](https://github.com/user-attachments/assets/f8cb6dad-b019-4fe8-8b65-cda223ad0eae)

2. Une fois l'opération terminée, un message nous informe que l'ordinateur a été ajouté avec succès au domaine **stu43.lab**.

![image](https://github.com/user-attachments/assets/f7e5c27d-9684-4f06-a240-e98a4edbbbda)

3. Un message nous informe qu'il faut redémarrer la machine pour appliquer ces changements.

![image](https://github.com/user-attachments/assets/842fec46-1727-4e2f-b341-0999999b6d9d)

### 6.3. Déplacement de l'Ordinateur dans l'OU Appropriée
De retour sur le contrôleur de domaine **WIN-SERVER**, nous ouvrons **"Active Directory Users and Computers"** depuis le menu **"Tools"**. Nous constatons que la machine cliente apparaît désormais dans le domaine. Nous la déplaçons vers l'OU **"ordinateurs"** que nous avions créée.

![image](https://github.com/user-attachments/assets/1db95207-7c35-490f-a7ca-0153ccd064da)

## 7. Gestion des Politiques de Domaine

### 7.1. Création d'un Objet de Stratégie de Groupe (GPO)
Nous allons créer un **GPO** nommé **"Etudiants Policy"** pour définir des droits spécifiques aux utilisateurs du groupe **"etudiants"**. Pour cela, nous ouvrons **"Group Policy Management"** via le menu **"Tools"**.

![image](https://github.com/user-attachments/assets/875db7ae-2176-4da8-a172-27b90cc96b0e)

1. Dans l'arborescence du domaine **stu43.lab**, nous faisons un clic droit sur **"Group Policy Objects"** et choisissons **"New"**.

![image](https://github.com/user-attachments/assets/1d39fc16-f138-4751-9eee-c610744a38cf)

2. Nous saisissons le nom du GPO et cliquons sur **"OK"** pour le créer.

![image](https://github.com/user-attachments/assets/3b4c1751-1346-4334-ad20-610ac0d61026)

3. Pour modifier les paramètres du GPO, nous faisons un clic droit dessus et sélectionnons **"Edit"**.

![image](https://github.com/user-attachments/assets/69abf5c3-9d1d-4112-a8c5-3fc76b2fd31e)

### 7.2. Configuration des Paramètres NTP
Dans le GPO, nous naviguons jusqu'au dossier **"Time Providers"**.
Pour trouver le dossier, il faut aller dans computer configuration->administrative templates->system-windows time service->time providers

![image](https://github.com/user-attachments/assets/79d0ba65-695c-490f-93a2-e8f868812fbc)

1. Nous activons les deux paramètres liés au **Windows NTP Client** en double-cliquant sur chacun d'eux et en sélectionnant **"Enabled"**.

![image](https://github.com/user-attachments/assets/4b11714c-70de-4a06-b649-a41437ca14e0)

2. Après activation, les paramètres apparaissent comme étant activés.

![image](https://github.com/user-attachments/assets/fb80f218-18ab-4cb8-bd39-3e45d4665f13)

### 7.3. Mise en Place d'une Politique de Complexité des Mots de Passe
Nous nous rendons dans le dossier **"Password Policy"** pour accéder aux politiques de mots de passe.
Pour le trouver, il faut aller dans policies->windows settings->security settings->account policies->password policy

![image](https://github.com/user-attachments/assets/ca010e88-0a58-4340-8a0e-9fa751046b88)

1. Nous activons le paramètre **"Password must meet complexity requirements"** en le double-cliquant et en sélectionnant **"Enabled"**.

![image](https://github.com/user-attachments/assets/246a79ae-c630-4a74-86ae-97f15a832d1a)

2. Le paramètre apparaît désormais comme activé.

![image](https://github.com/user-attachments/assets/217482f4-5861-4718-a9d3-216825950308)

### 7.4. Autorisation du Bureau à Distance (RDP) pour les Utilisateurs
Pour permettre aux membres du groupe **"etudiants"** d'utiliser le **Bureau à Distance**, nous modifions le paramètre **"Allow users to connect remotely by using Remote Desktop Services"** situé dans le dossier **"Connections"**.
Pour trouver ce dossier, il faut aller dans policies->administrative templates->windows components->remote desktop services->remote desktop session host->connections

![image](https://github.com/user-attachments/assets/d8613a7c-bf87-4b4d-aa2f-799a0d8f970e)

1. Nous activons le paramètre en sélectionnant **"Enabled"**.

![image](https://github.com/user-attachments/assets/5d1ce92b-d5de-427a-bb00-b77017f37293)

2. Nous confirmons que le paramètre est bien activé.

![image](https://github.com/user-attachments/assets/765f7ac3-d2d2-47fc-9cbe-2ce55ab8977e)

### 7.5. Liaison du GPO au Groupe
Pour que les paramètres du GPO s'appliquent au groupe **"etudiants"**, nous devons lier le GPO à l'OU correspondante.

1. Nous faisons un clic droit sur l'OU **"groupes"** et choisissons **"Link an Existing GPO"**.

![image](https://github.com/user-attachments/assets/ba248f48-69a0-40dc-a591-c0b714ad3b3b)

2. Dans la fenêtre qui s'ouvre, nous sélectionnons notre domaine **stu43.lab** et le GPO **"Etudiants Policy"**.

![image](https://github.com/user-attachments/assets/3d5b1cb0-ceee-415a-9692-dd37fd540e15)

3. Ensuite, nous ajustons le filtrage de sécurité du GPO :
   - Dans les propriétés du GPO **"Etudiants Policy"**, nous allons dans l'onglet **"Security Filtering"**.
   - Nous ajoutons le groupe **"etudiants"** en cliquant sur **"Add"** et vérifions que le groupe a bien été validé en cliquant sur **Check Names**.

![image](https://github.com/user-attachments/assets/7c8455b4-3778-4e70-b5e5-a168d1496d37)

   - Nous retirons **"Authenticated Users"** pour que seuls les membres du groupe **"etudiants"** soient affectés par ce GPO.
   
![image](https://github.com/user-attachments/assets/fa310b3e-7116-47a4-b675-b80702c9c2f1)

Ainsi, les paramètres du GPO **"Etudiants Policy"** s'appliqueront uniquement aux utilisateurs du groupe **"etudiants"**.

![image](https://github.com/user-attachments/assets/a058775b-16b5-45c4-8949-da8401961de5)

## 8. Questions
### 8.1 A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? Expliquez brièvement le concept associé.

L’acronyme FSMO signifie _Flexible Single Master Operations_. Dans un environnement Active Directory, les rôles FSMO garantissent le fonctionnement cohérent et continu du domaine en centralisant certaines fonctions critiques sur un contrôleur de domaine spécifique. L’objectif est d’assurer que l’annuaire continue de fournir authentifications et autorisations aux utilisateurs sans interruption.

Voici les 5 rôles FSMO:
   - **Schema Master**
   - **Domain Naming Master**
   - **RID Master**
   - **PDC Emulator**
   - **Infrastructure Master**

### 8.2 Qu’est-ce qu’une GPO? A quoi ça sert?

Une GPO (Group Policy Object) est un ensemble de paramètres appliqués à des utilisateurs et des ordinateurs d’un domaine Active Directory. Elle permet de centraliser la configuration (sécurité, installation de logiciels, paramètres système) et d’appliquer des règles uniformes (ex. politiques de mot de passe, autorisation du RDP) afin de simplifier la gestion et d’assurer la cohérence dans tout le domaine.

### 8.3 Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope?

Security Group : Permet d’accorder des autorisations d’accès aux ressources (fichiers, imprimantes, etc.) aux membres.
Distribution Group : Conçu uniquement pour la distribution de mails, sans gestion de droits d’accès.

Scopes d’un Security Group :

Domain Local : Autorisations valables dans le domaine local, peut inclure des membres d’autres domaines.
Global : Membres issus du même domaine, autorisations utilisables dans toute la forêt.
Universal : Membres et autorisations à l’échelle de la forêt, idéal pour les environnements multi-domaines.

## 9. Schéma

![image](https://github.com/user-attachments/assets/5d479783-3eb7-410f-975e-06759c3b3d96)

## 10. Conclusion
En résumé, nous avons mis en place une infrastructure Active Directory opérationnelle sur Windows Server 2022. Après avoir ajusté notre environnement, créé les machines virtuelles et effectué les configurations de base, nous avons structuré notre domaine avec des Organizational Units, des utilisateurs, des groupes et des GPO spécifiques. Cela nous a permis de comprendre et d'appliquer les principes essentiels de l'administration réseau sous Windows.

