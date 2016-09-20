#**1. Intro**
Moonlight est un projet open source de la technologie NVidia's Gamestream. Si votre PC a les caractéristiques requises , vous pouvez steamé la plus part des jeux vers votre recalbox. D'un autre coté, recalbox lit la configuration des manettes depuis Emulationstation et les convertit pour Moonlight.   

## Caractéristiques de Moonlight sur recalboxOS :
- Streamer vos jeux en local ou à travers Internet 
- Jouer jusqu'à 4 joueurs
- Résolution jusqu'à 1080p/60fps
- hardware accelereated H264 decoding sur chaque version de raspberry
- supports clavier et souris
- support GFE 2.11/ GFE 3.0

## Requis
Voici les exigences de recalbox et de votre pc pour profiter de Moonlight :
- Une manette configurée dans EMULATIONSTATION (ES)
- Un compte STEAM (option) OU des jeux indépendants(standalone) supportés par gamesteam.(voir https://shield.nvidia.com/game-stream)
- Une carte graphique NVIDIA supportée (GPU) (voir http://www.geforce.com/geforce-experience/system-requirements)
- Une  connexion Ethernet est vivement recommandé , le wifi n'est pas assez puissant (lag)

Maintenant vous êtes prêt pour configurer votre recalbox pour le steaming des jeux :    


1. Quitter EmulationStation (soit SSH ou en pressant F4) 
2. login comme root
3. `cd /recalbox/scripts/moonlight`
4. Assurez-vous que votre PC est relié au réseau
5. Executer `./Moonlight.sh pair`,et entrer le code digital donné
6. Une fois apparaillé, exécuter `./Moonlight.sh init` pour créer les liens vers les roms dans EmulationStation + scraping data
7. Redémarrer et bon Moonlight !

/!\Attention tous les jeux steam et indépendance

## Steam
Créer votre compte

## Ajouter des jeux non steam ou jeux PC dans moonlight.   
   
Deux possibilités :   
- Gestion dans Geforce Experience (scapping inclus)  
- Gestion dans Steam - Big Picture (non inclus)   
   
**A. Gestion dans Geforce Experience**
    
Votre jeu est compatible avec la liste disponible [ici](https://shield.nvidia.com/game-stream)   
Le jeu sera ajouté automatiquement dans Geforce Experience.
Pour un jeu non géré vous pouvez l'ajouter dans cette façon y compris les jeux steams :   

<a href="http://www.zimagez.com/zimage/geforceexperience.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/geforceexperience.png" alt="Visionner l'image" /></a>

Ouvrir Geforce Experience sur votre PC   
1. Se rendre dans les paramètres   
2. Cliquer Shield   
3. Cliquer sur le bouton ajouter, aller jusqu'à votre executable de jeu.   
4. Sur votre raspberry, fermer emulationstation (en ssh taper : `/etc/init.d/S31emulationstation stop`)      
5. `cd /recalbox/scripts/moonlight`    
6. exécuter `./Moonlight.sh init` pour créer les liens vers les roms dans EmulationStation + scraping data      
7. Redémarrer emulationstation : `/etc/init.d/S31emulationstation restart`      
8. Bon moonlight.  

**B. Gestion dans Steam.**

Attention avec cette méthode il n'y a pas de scrap (gamelist+data) disponible dans emulationstation. Vous bénéficiez de l'interface **Big Picture** qui gère les informations de vos jeux.   
    
Si vous souhaitez gérer vos jeux indépendants dans steam, voici comment les ajouter :    
   
<a href="http://www.zimagez.com/zimage/01steam.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/01steam.png" alt="Visionner l'image" /></a>  

1. Ouvrir Steam   
2. En bas de page cliquer sur le +  
3. Entrer le chemin de votre jeu   
4. Exécuter steam via moonlight   


##Astuces

- Connecter votre clavier et souris sur votre raspberry.
- Editer le fichier : ``

