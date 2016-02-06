### **Challenge/Succès avec retroarch :**

Le site internet [retroachivements.org](http://www.retroachivements.org) propose des challenges/succès/trophées sur les plateformes tels NES, SNES, GB, GBC, GBA, Megadrive/Genenis, PCengine.  
Cette fonctionnalité de challenge a été ajouté il y a peu à retroarch.

### **Création un compte** :
Vous devez [créer un compte](http://retroachievements.org/createaccount.php) sur le site [retroachivements.org](http://www.retroachivements.org).

Noter votre pseudonyme (Username) et votre mot de passe (password) dans un coin car ils vont servir à configurer retroachivements dans retroarch.

### **Activation du compte dans retroarch sous recalboxOS 4.0.0 uniquement** 

Ouvrir le menu de retroarch (hotkey+B)

Configurer la sauvegarde des modifications dans retroarch  

`Settings > Configuration > save Configuration On Exit > ON`

Attention toutes les modifications seront sauvegardées à partir de ce moment là.

Activation de retroachivements  
settings > retroachievements  
mettre > `enable > on`  

Sortir de retroarch avec hotkey+B.

### **Editer le fichier retroarchcustom.cfg**

via ssh avec putty et le commande nano

`nano /recalbox/share/system/configs/retroarch/retroarchcustom.cfg`  
ou  
[winscp avec l'éditeur Notepad++](https://github.com/recalbox/recalbox-os/wiki/acces-via-WinSCP-%28FR%29)  

Ajout ses 3 lignes en remplaçant pseudonyme et motdepasse par ceux créer lors de votre inscription.  

`cheevos_username = pseudonyme`  
`cheevos_password = motdepasse`  
`cheevos_enable = true`  

Sauvegarder votre retroarchcustom.cfg, rebooter votre recalbox.  


### **Configuration des emulateurs/core compatible avec retroachivements.**

Tous les cores libretro ne sont pas compatibles avec retroachivements. 

Voici la liste des emulateurs/core qui fonctionnent avec retroarch/retoachivements

Afficher le menu d'emulationstation ( bouton start)

Options jeux > advanced >  
NES > EMULATEUR LIBRETRO > CORE QUICKNES  
SNES > EMULATEUR LIBRETRO > CORE SNES9X_NEXT  
GBA > EMULATEUR LIBRETRO > CORE MGBA  
MEGADRIVE > DEFAULT  
PCENGINE >DEFAULT 

Voici à quoi peut ressembler votre page sur retroachivements, ou vous trouvez les challenges à obtenir.

<a href="http://www.zimagez.com/zimage/retroachivement.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/retroachivement.png" alt="Visionner l'image" /></a>


Pour visionner les challenges/trophées dans retroach , il suffit d'activer le menu retroarch (hotkey+B)  
Quick Menu > Achivements list

Vous trouverez la liste des jeux compatibles sur [cette page](http://retroachievements.org/gameList.php) 
