#**1. Intro**
Moonlight est un projet open source de la technologie NVidia's Gamestream. Si votre PC a les caractéristiques requises , vous pouvez steamé la plus part des jeux vers votre recalbox. D'un autre coté, recalbox lit la configuration des manettes depuis Emulationstation et les convertit pour Moonlight.   

## Moonlight features on Recalbox :
- stream games on your local network or through Internet
- up to 4 players supported
- up to 1080p/60fps
- hardware accelereated H264 decoding on any version of the Raspberry Pi
- supports keyboard and mouse
- up to GFE 2.11

## Requis
Voici les exgigeances de recalbox et de votre pc pour profiter de Moonlight :
- Une manette configurée dans EMULATIONSTATION (ES)
- Un compte STEAM (option) OU des jeux indépendants(standalone) supportés par gamesteam.(voir https://shield.nvidia.com/game-stream)
- Une carte graphique NVIDIA supportée (GPU) (voir http://www.geforce.com/geforce-experience/system-requirements)
- Une  connexion Ethernet est vivement recommandé , le wiki n'est pas assez puissant (lag)

Maintenant vous êtes prêt pour configurer votre recalbox pour le steaming des jeux :    


1. Quitter EmulationStation (soit SSH ou en pressant F4) 
2. login comme root
3. `cd /recalbox/scripts/moonlight`
4. Assurez-vous que votre PC est relié au réseau
5. Executer `./Moonlight.sh pair`,et entrer le code digital donné
6. Une fois apparaillé, exécuter `./Moonlight.sh init` pour créer les liens vers les roms dans EmulationStation + scraping data
7. Redémarrer et bon Moonlight !

## Steam
Créer votre compte