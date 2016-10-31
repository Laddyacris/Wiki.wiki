Le saviez-vous ?
Avec notepad++ il est possible de configurer un ftp et une console pour accéder à votre recalbox.   
   
###notepad++   
   
- Télécharger [notepad++](https://notepad-plus-plus.org/download/v7.1.html) et installer notepad++   
- Ouvrir notepad++.   
   
###nppFtp plugin   
    
- Menu Compléments > Plugin manager    
- Il va charger les plugins disponible.   
- Dans liste chercher nppftp cocher la case et cliquer sur le bouton install.   
- Fermer notepad++ et relancer-le    
- Aller dans le menu Compléments > nppFtp > show nppFTP    
- La fenêtre nppFTP s'affiche à droite.   
- Cliquer sur l'icone settings > Profile Settings    
- Cliquer sur Add New et entrer les différentes informations de connexion de votre recalbox   
![Profile settings nppFTP](https://github.com/Laddyacris/Wiki/blob/master/notepad%2B%2B/Profile%20settings.png)   
Pour comprendre les différentes icones de nppFTP, je vous laisse le soin de lire ce [tutoriel complet](http://nliautaud.fr/wiki/articles/notepadpp/plugins/nppftp)   

### nppConsole plugin   
   
- Télécharger [nppConsole](https://sourceforge.net/projects/nppconsole/)
- Décompresser l'archive et place le fichier NppConsole.dll       
- Placer le fichier dans %programfiles%\Notepad++\plugins   

### Plink.exe   
- Télécharger [plink.exe](https://the.earth.li/~sgtatham/putty/latest/x86/plink.exe)
- Place plink.exe dans le dossier %programfiles%\notepad++

### ascion.exe   
- Télécharger [asicon](https://github.com/adoxa/ansicon/downloads)   
- Décompresser l'archive et suivant votre system x86 ou x64,placer les fichiers ANSI32.dll ANSI64.dll et asicon.exe dans %programfiles%\notepad++.  
Pourquoi dans le dossier notepad++, parce que la console s'ouvre à la racine de notepad++.    
  
###Utilisation de la console nppConsole   

- Menu Compléments > nppConsole > Show nppConsole (elle apparaît en bas)   
- Saisir cette ligne de commande : `ansicon.exe plink.exe -ssh root@recalbox -pw recalboxroot`   
   
Voici ce que l'on peut obtenir    
   
![nppConsole nppFtp](https://github.com/Laddyacris/Wiki/blob/master/notepad%2B%2B/nppconsole_nppftp.png)

### Bonus  markdown coloration syntaxique dans notepad++   
     
Le langage markdown est celui de github, si comme moi vous rédiger quelques tutoriels pour recalbox sur le wiki de github.
Ce module de langue peut vous intéresser.   
   
- Télécharger l'un des fichiers xml sur le github [markdown](https://github.com/Edditoria/markdown_npp_zenburn)  
  - Zenburn Theme : userDefineLang_markdown_zenburn.xml
  - Default Theme : userDefineLang_markdown.xml
- Dans le menu de Notepad++ , clic sur le menu Langage selectionner Définissez votre langage... .
- Dans la fenêtre langage :  User Defined Language , clic sur le bouton Importer et ouvrir le fichier xml.   
- Redémarrer Notepad++.   
- Ouvrir et test votre fichier md.   