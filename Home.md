**# Bienvenue sur le Wiki de mon sujet de stage ! **

[Description du sujet de stage]

# **Installation**


## Comment configurer le fichier de configuration ? 
**vrpn_Configure.h** se trouve à la racine du dossier du projet. 

> Que modifier?

###  Sur Linux 

### Sur Windows : 

1. On lance Cmake .. dans un dossier BUILD.
1. Puis on ouvre sous Visual Studio le fichier .**sln** qu'on compile en Release et non en Debug.
1. Dans le dossier **BUILD>server_src**. On copie le fichier **vrpn.cfg** dans le dossier Release. 

Ok, le fichier **vrpn.cfg** permet de déterminer quel type de périphériques sera connecté au serveur VRPN.



