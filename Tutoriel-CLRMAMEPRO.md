L'idée créer des tutos clrmamepro en quelques clics :   
  
- Introduction rom parent, clone.
- Installer et Configuration CLRMamePro
- Vérifier son romset : scanner
- Mise à jour de son romset : rebuild
- Merged (Fusionner son romset) : rebuild
- Séparer son romset en fonction d'un système (neogeo)
- Créer un fichier dat, une gamelist.

#####Tableau des versions disponibles sur Recalbox manque la version de RPI j'ai pas parlé de imame4all et piFBA.  

| Version | Emulateur | Core | Dat Files | Path | Bios | Compatibility list |
| :--------------: | :--------------: | :--------------: |:--------------: |:--------------: |:--------------: |:--------------: |
| 4.0.0 | Libretro | imame4all | [mame 0.37b5](https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/mame/clrmamepro/imame4all/imame4all.dat) | /recalbox/share/roms/mame | neogeo.zip | 
| 4.0.0 | Libretro | Mame2003 | [mame 0.78 dat](https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/mame/clrmamepro/mame2003/mame2003.dat) | /recalbox/share/roms/mame| neogeo.zip |
| 4.0.0 | Libretro | Fba 0.2.9.37| [mame 0.167 dat](https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/fba_libretro/fba_0.2.97.37.dat) | /recalbox/share/roms/fba_libretro |neogeo.zip|
| 4.0.0 | Libretro | FBA 0.2.97.37 neogeo | [mame 0.167 dat](https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/fba_libretro/FBA_libretro_NEOGEO_only.dat) | /recalbox/share/roms/neogeo |neogeo.zip|
| 4.0.0 | Libretro | mame2003 neogeo | mame 0.78 dat | /recalbox/share/roms/neogeo|neogeo.zip|
| 4.0.0 | Standalone | piFBA | [mame 0.114 dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-os/master/wiki/dat/fba_029671_od_release_10_working_roms.dat) | /recalbox/share/roms/neogeo|neogeo.zip|
| 4.1.0 | Libretro | FBA 0.2.97.38 | [mame 0.173 dat](https://github.com/libretro/libretro-fba/blob/master/dats/FB%20Alpha%20v0.2.97.38%20(ClrMame%20Pro%20XML).dat.zip) | /recalbox/share/roms/fba_libretro|neogeo.zip |   


/!\ Une rom arcade au format zip ne doit jamais être décompressé ou renommé. /!\     
Note : D'autres fichiers DATs sont disponible sur ce [site progretto-SNAPS Dats](http://www.progettosnaps.net/dats/) .
    
###ClrmamePro : Installation
1. Télécharger ClrmamePro pour <a href="http://mamedev.emulab.it/clrmamepro/#downloads">windows</a> ou pour <a href="http://www.emulab.it/">MacOS</a>, utiliser Wine sur linux.   
Info : le fichier zip est une version portable.   
2. Installer le.
3. Récupérer le fichier dat de l’émulateur arcade souhaité.
4. Exécuter clrmamepro via un clic droit sur l’icône et choisir exécuter en tant qu'administrateur.   
    
/!\Astuce : Sous Windows, rendez vous sur l'éxecutable cmpro64.exe ou cmpro32.exe , puis clic droit , choisir propriétés et aller dans l'onglet compatibilité puis cocher la case Exécuter en tant qu'administrateur. Valider par Ok. Le programme s’exécutera toujours en administrateur maintenant.
    
##Roms parentes et roms clone.
Il existe des jeux de "2 formats" différents que l'on appelle rom parente et rom clone.
Un rom clone a besoin de la rom parent pour fonctionner.

Exemple : Jeu <a href="http://www.mamedb.com/list.php?fuzzy_name=metal+slug">metal slug 4</a>   
```
Metal Slug 4 (NGH-2630)  (clone of: mslug4) 	 	mslug4h.zip 	
Metal Slug 4 (NGM-2630)  	                        mslug4.zip
```


mslug4.zip est la rom parente, mslug4h.zip est une rom clone. La rom clone  est dépendante de celle.ci.
Les  noms de roms clones sont généralement suivie d'une lettre pour les différencier du nom de la rom parente.

### Différence entre Non-Merged set , Split Set, Merged-Set

- Non-merged sets : Chaque jeu représente une archive comprenant toutes les roms requises par l'émulateur.
- Split-merged sets : Chaque jeu représente une archive, les jeux parents gardent les roms parentes, les clones gardent seulement leurs roms différentes de leur jeu parent.
- Merged sets : Seuls les jeux parents représentent une archive, les archives des jeux clones disparaissent et leurs roms sont fusionnées avec leurs parents respectifs


###Configuration CLRMAMEPRO

<a href="http://www.zimagez.com/zimage/clrmamepro.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/clrmamepro.png" alt="Visionner l'image" /></a>

1. Création du profil.   
Charger le fichier dat en cliquant sur le bouton Add DatFile      
<a href="http://www.zimagez.com/zimage/adddatfile.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/adddatfile.png" alt="Visionner l'image" /></a>          
   
2. Exemple fichier mame0.780.dat pour mame2003, choisir votre fichier dat.   
<a href="http://www.zimagez.com/zimage/datfiles.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/datfiles.png" alt="Visionner l'image" /></a>    
Cliquer sur le bouton Load/update.   

3. Cliquer sur le bouton settings    
Configuration ROM-PATH qui indique le chemin vers le dossier de vos roms (un doute à vérifier). Cliquer sur le bouton ADD.
Une fois fait cliquez sur Set default.    
<a href="http://www.zimagez.com/zimage/settings10.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/settings10.png" alt="Visionner l'image" /></a>   

###Fonction Scanner : Vérification de votre romset.   
    
1. Cliquer sur le bouton Scanner  
2. Choisir l'option correspondant à votre romset non merged, split-merge, merged.
3. Cliquer sur New Scanner.   
    

<a href="http://www.zimagez.com/zimage/scanner9.php" target="_blank" title="scanner"><img src="http://www.zimagez.com/miniature/scanner9.png" alt="scanner" /></a>   
   

###Fonction Rebuild : créer votre romset.

Exemple avec Mslug3 - à faire   
   
En admettant que vous ayez récupérer un romset non-merged c'est à dire qu'il contient les roms parents avec les roms clones.

1. Cliquer sur le bouton scanner, Décocher samples, chd, et choisir Non-Merged Set, fermer la fenêtre en cliquant sur le croix en haut à droite.     
<a href="http://www.zimagez.com/zimage/scanner8.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/scanner8.png" alt="Visionner l'image" /></a>   

2. Cliquer sur Rebuild    
Indiquer la source de vos roms. Vérifier la destination. Choisir Merged Set, décocher remove match source.
Cliquer sur le bouton Rebuid.   
<a href="http://www.zimagez.com/zimage/rebuilder0.php" target="_blank" title="rebuild"><img src="http://www.zimagez.com/miniature/rebuilder0.png" alt="rebuild" /></a>   
Patientez ça peut être long.  

Note :    
déplacer `https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/fba_libretro/FBA_libretro_NEOGEO_only.dat`   
dans le dossier `/recalbox/share_int/roms/neogeo/date file/FBA_libretro_NEOGEO_only.dat`
et ajouter celle de mame2003 neogeo.   
