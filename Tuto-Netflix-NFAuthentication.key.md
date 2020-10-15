Tutoriel Netflix et NFAuthenfication.key
Requis : 
-	Un compte netflix.
-	Télécharger NF authentification key
-	Windows : https://www.dropbox.com/sh/80zv4umiiyx8ok1/AAABi-vk9CKNNXvpmzkCRTiIa?dl=0
-	Linux : https://www.dropbox.com/sh/ls3veptflvneub1/AABz9Tt3EqKUb90PQXNarNxga?dl=0
-	Navigateur chrome (il prend en charge la navigation privée)
-	Votre manette ou votre télécommande pour naviguer dans Kodi.

Sommaire : 
1.	Créer le fichier NF authentification.key pour activer le compte
2.	Activer Netflix dans Kodi
3.	Se  Connecter pour Netflix.

1.	Création du fichier NFauthenfication.key
Sous Windows : 
-	Télécharger l’archive.
-	Décompresser l’archive.
-	Exécuter le fichier 

Cliquer sur le bouton  

[001]
![](https://github.com/Laddyacris/Wiki/blob/master/001.png)
 
[002]
![](https://github.com/Laddyacris/Wiki/blob/master/002.png)
Patientez, création du fichier en cours, votre navigateur internet va s’ouvrir. Il faudra vous loguer sur votre compte Netflix. 
[003]
![](https://github.com/Laddyacris/Wiki/blob/master/003.png)
 
[004]
![](https://github.com/Laddyacris/Wiki/blob/master/004.png)
Une fois  fait, une fenêtre avec un code pin vous sera donnée.
 
[005]
![](https://github.com/Laddyacris/Wiki/blob/master/006.png)
Le fichier NFAuthentication.key est sauvegardé dans le même dossier que le logiciel.
Il vous faudra le transférer sur votre recalbox, afin de le charger pour l’étape suivante.
N’importe où du moment que vous le retrouvez. C’est un fichier temporaire qui reste actif pendant 5jours. Passez ce délai il faudra refaire la procédure.
![](https://github.com/Laddyacris/Wiki/blob/master/006.png) 
[006]

Sous linux : 
-	Installer les packages suivantes : 
pip install pycryptodomex
pip install websocket-client
-	Exécuter le script : 
python NFAuthenticationKey.py
ou
python3 NFAuthenticationKey.py

2.	Activation Netflix dans Kodi : 
Lancer Kodi via recalbox.
Se rendre dans les options systèmes > Add-Ons 
[007]
![](https://github.com/Laddyacris/Wiki/blob/master/007.png)
Ensuite My Add-ons
 ![](https://github.com/Laddyacris/Wiki/blob/master/008.png)
[008]

Ensuite, Video Add-On
 ![](https://github.com/Laddyacris/Wiki/blob/master/009.png)
[009]

Puis Cliquer sur NETFLIX  
![](https://github.com/Laddyacris/Wiki/blob/master/010.png)
[010]

Cliquer sur le bouton Enable pour activer le plugin.
 ![](https://github.com/Laddyacris/Wiki/blob/master/011.png)
[011]

 ![](https://github.com/Laddyacris/Wiki/blob/master/012.png)
[012]

Cliquer sur le bouton Open. Une fenêtre s’ouvre, cliquer sur YES
 ![](https://github.com/Laddyacris/Wiki/blob/master/013.png)
[013]

3.	Connexion à votre compte Netflix.
Choisir Authentification key - Patientez
 ![](https://github.com/Laddyacris/Wiki/blob/master/014.png)
[014]

Il vous sera demandé de charger le fichier NFAuthenfication.key
 ![](https://github.com/Laddyacris/Wiki/blob/master/015.png)
[015]

Dans la fenêtre suivante, entrer le code Pin donné dans la fenêtre Numeric Pad, valider par DONE.
 ![](https://github.com/Laddyacris/Wiki/blob/master/016.png)
[016]

Saisir votre login/mot de passe
 ![](https://github.com/Laddyacris/Wiki/blob/master/017.png)
[017]

 ![](https://github.com/Laddyacris/Wiki/blob/master/018.png)
[018]

Et voila, vous aurez accès à vos différents profils.
 ![](https://github.com/Laddyacris/Wiki/blob/master/019.png)
[019]

Enjoy !
