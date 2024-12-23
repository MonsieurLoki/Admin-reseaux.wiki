#### Procédure
Ce document présente en détail la procédure pour créer une machine virtuelle ubuntu 24.04.

Pour commencer, nous allons dans le disque local et cliquons sur l'onglet **"local (hyp-stu-GID)"**. Nous cliquons sur l'onglet **"CT Templates"** et ensuite le bouton **"Templates"** qui se trouve en haut de l'écran.

![image](https://github.com/user-attachments/assets/b8cf4cc5-cb2e-4b1d-9e64-cac80ebf1960)

Nous allons choisir le package **"ubuntu-24.04-standard"** et cliquer sur **"Download"**.

![image](https://github.com/user-attachments/assets/c492f7f3-6ec9-4df4-ace1-64ed690e841a)

Une fois que nous avons téléchargé notre template, nous allons créé notre container en cliquant sur le bouton **"Create CT"** en haut à droite.

![image](https://github.com/user-attachments/assets/57badee8-cde2-4012-ae01-5cc980513d46)

Nous renseignons ensuite les informations suivantes dans la partie General :

Node : hyp-stu-431 
CT ID : 106
Hostname : libreNms (par exemple)
Et on met un mot de passe.

![image](https://github.com/user-attachments/assets/5fa83388-3c88-4f70-836c-e2d49a2bdb2a)

Dans la section **OS**:
Nous séléctionnons **local** comme espace de stockage pour le champ **"Storage"**.
Ensuite nous choisissons notre template ubuntu comme template.

![image](https://github.com/user-attachments/assets/8260e995-53f3-4718-9fab-289e10b308ae)

Dans la section **Disks**:
Nous choisissons LVM43 pour le stockage et ajustons la taille du disque virtuel à 8 GiB.

![image](https://github.com/user-attachments/assets/2364f933-5359-454a-ae4e-3dd77b612a11)

Dans la section **CPU**:
Nous laissons par défaut 1 pour le champ **"Cores"**.

![image](https://github.com/user-attachments/assets/28be1612-95fe-439b-96a2-8a635272bf36)

Dans la section **Memory**:
Nous ajustons la mémoire à 1000 MiB et laissons 512 MiB pour le champ **"Swap"**.

![image](https://github.com/user-attachments/assets/91c6d7f8-bea0-4897-9b9c-1eba4aeb7933)

Dans la section **Network**:
Nous mettons 431 comme Vlan Tag. Nous avons donné comme adresse ip **10.43.0.5/24** à notre VM et **10.43.0.1** comme gateway qui est la gateway de la VM0.

![image](https://github.com/user-attachments/assets/106f5d66-b290-46ec-9973-e105f8bf06e2)

Dans la section **DNS**:
Nous laissons cette partie partie par défaut.

![image](https://github.com/user-attachments/assets/7a81d5b0-aaba-4048-983e-588ae3699136)

Après avoir configuré tous les paramètres :

Nous vérifions les informations récapitulatives affichées.
Si tout est correct, nous cliquons sur le bouton "Finish" pour finaliser la création de la machine virtuelle.

![image](https://github.com/user-attachments/assets/de12a034-b6cf-41f6-8c7c-cb3318d97fcb)

Voici notre nouvelle machine LibreNms:

![image](https://github.com/user-attachments/assets/41aeef35-6b3a-4132-b0b1-a4390ec861ae)

