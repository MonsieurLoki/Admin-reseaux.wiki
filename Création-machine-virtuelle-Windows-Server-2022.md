## Procédure

Ce document présente en détail la procédure pour créer une machine virtuelle **Windows Server 2022**.

Pour commencer, nous allons dans l'onglet **"Virtual Machine"** et cliquons sur **"Create VM"**.

Nous renseignons ensuite les informations suivantes pour la machine virtuelle :

- **Node** : *hyp-stu-431* (le nœud où la VM sera hébergée)
- **VM ID** : 103 (identifiant unique de la VM)
- **Name** : win-server (nom de la machine virtuelle)

![create vm](https://github.com/user-attachments/assets/6d91cbd1-6696-491b-94dd-b061fe6a5127)

### Système d'Exploitation (OS)
Dans la section **"OS"** :

1. Nous sélectionnons **DIR-431** comme espace de stockage pour le champ **"Storage"**.
2. Nous choisissons l'image ISO nommée **"SERVER"**, qui correspond à **Windows Server 2022** stockée sur ce disque.
3. Pour ajouter les **drivers VirtIO**, nous cochons la case **"Add additional drive for VirtIO drivers"** et sélectionnons l'ISO correspondante également présente sur **DIR-431**.

![os](https://github.com/user-attachments/assets/1063a9ea-65da-4f08-93d0-4c1fe08aa831)

### Système
Dans la section **"System"** :

1. Nous optons pour **SPICE** en tant que carte graphique.
2. Nous choisissons **LVM43** pour le stockage des données **EFI** et **TPM**.

![system](https://github.com/user-attachments/assets/d80f49cd-fd63-4987-9b3e-57029238d1ed)

### Disques
Dans l'onglet **"Disks"** :

1. Nous ajustons la taille du disque virtuel à **40 GiB** maximum.
2. Nous choisissons **LVM43** pour le stockage.
3. Les autres paramètres sont laissés par défaut.

![disk](https://github.com/user-attachments/assets/13ebd6d8-73f9-4596-8af6-3f45bf89ad8e)

### Processeur (CPU)
Dans la section **"CPU"** :

1. Nous conservons les paramètres par défaut proposés.

![cpu](https://github.com/user-attachments/assets/f1a38245-e65f-4265-bf41-29077fbf02de)

### Mémoire
Dans l'onglet **"Memory"** :

1. Nous attribuons **3 GiB** de RAM à la machine virtuelle.

![memory](https://github.com/user-attachments/assets/176ba7cc-8991-4a47-bdd1-94cf4531774a)

### Réseau
Dans la section **"Network"** :

1. Nous sélectionnons le **Bridge Lan**.
2. Nous choisissons le **Vlan 431** pour la configuration réseau.

![network](https://github.com/user-attachments/assets/735c7718-d60d-42a8-b01d-e4afc68c3dd0)

### Finalisation
Après avoir configuré tous les paramètres :

1. Nous vérifions les informations récapitulatives affichées.
2. Si tout est correct, nous cliquons sur le bouton **"Finish"** pour finaliser la création de la machine virtuelle.

![final](https://github.com/user-attachments/assets/aa8c590d-97e4-4210-bb8e-0ce3b5edcc85)
