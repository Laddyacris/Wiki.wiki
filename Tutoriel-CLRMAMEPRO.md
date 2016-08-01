L'idée créer des tutos clrmamepro en quelques clics :  
/!\ Tutoriel en cours de rédaction.
  
- Qu'est ce qu'un fichier dat   
- Les bios en arcade
- Introduction rom parent, clone.
- Installer et Configuration CLRMamePro
- Vérifier son romset : scanner
- Mise à jour de son romset : rebuild
- Séparer son romset en fonction d'un système (neogeo)
- Créer un fichier dat.

### Qu'est ce qu'un fichier dat ?   
    
Les fichiers dat sont des fichiers textes avec des informations sur les jeux émulés avec une version spécifique de MAME.   
Dans ses fichiers DAT on trouve les informations pour des sets particuliers comme :   
nom de la rom (name); information de fusion, rom parent ou clone de, CRC pour chaque rom.   
CRC est un algorythme qui permet de vérifier l'intégrité d'un fichier.  
   
Exemple : A mettre    
    
Entête  
```
<datafile>
	<header>
		<name>MAME</name>
		<description>MAME 0.78</description>
		<category>EMULATION</category>
		<version>0.78</version>
		<date>-not specified-</date>
		<author>AntoPISA</author>
		<email>progettosnaps@gmail.com</email>
		<homepage>http://www.progettosnaps.net/</homepage>
		<url>-not specified-</url>
		<comment>-not specified-</comment>
		<clrmamepro/>
	</header>
```   
   
Infomation rom   
```   

```


#####Tableau des versions disponibles sur Recalbox manque la version de RPI j'ai pas parlé de imame4all et piFBA.  

| Version | Emulateur | Core | Dat Files | Path | Bios | Compatibility list |
| :--------------: | :--------------: | :--------------: |:--------------: |:--------------: |:--------------: |:--------------: |
| 4.0.0 | Libretro | imame4all | [mame 0.37b5](https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/mame/clrmamepro/imame4all/imame4all.dat) | /recalbox/share/roms/mame | [Liste](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO/_edit#les-bios-en-arcade-) | 
| 4.0.0 | Libretro | Mame2003 | [mame 0.78 dat](https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/mame/clrmamepro/mame2003/mame2003.dat) | /recalbox/share/roms/mame| [Liste](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO/_edit#les-bios-en-arcade-) |
| 4.0.0 | Libretro | Fba 0.2.9.37| [mame 0.167 dat](https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/fba_libretro/fba_0.2.97.37.dat) | /recalbox/share/roms/fba_libretro |[Liste](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO/_edit#les-bios-en-arcade-)|
| 4.0.0 | Libretro | FBA 0.2.97.37 neogeo | [mame 0.167 dat](https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/fba_libretro/FBA_libretro_NEOGEO_only.dat) | /recalbox/share/roms/neogeo |neogeo.zip|
| 4.0.0 | Libretro | mame2003 neogeo | mame 0.78 dat | /recalbox/share/roms/neogeo|neogeo.zip|
| 4.0.0 | Standalone | piFBA | [mame 0.114 dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-os/master/wiki/dat/fba_029671_od_release_10_working_roms.dat) | /recalbox/share/roms/neogeo|[Liste](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO/_edit#les-bios-en-arcade-)|
| 4.1.0 | Libretro | FBA 0.2.97.38 | [mame 0.173 dat](https://github.com/libretro/libretro-fba/blob/master/dats/FB%20Alpha%20v0.2.97.38%20(ClrMame%20Pro%20XML).dat.zip) | /recalbox/share/roms/fba_libretro|[Liste](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO/_edit#les-bios-en-arcade-) |   


/!\ Une rom arcade au format zip ne doit jamais être décompressé ou renommé. /!\     
Note : D'autres fichiers DATs sont disponible sur ce [site progretto-SNAPS Dats](http://www.progettosnaps.net/dats/) .   

###Les bios en arcade :    
Si vous avez récupérer votre romset, les bios pour certains éditeurs de jeux sont disponibles dans celui-ci.
Voici la liste des bios présents dans votre romset qui sont nécessaire au fonctionnement de certaines roms.

| Nom| Editeurs |  Nom bios|
| :--------------: | :--------------: | :--------------: |
|Acclaim PSX       |  	Acclaim  	|acpsx.zip	|
|Arcadia System BIOS  |	Arcadia Systems | 	ar_bios.zip	|
|Atari PSX  	| 	Atari  |	atpsx.zip|
|Atlus PSX  	| 	Atlus  	|atluspsx.zip	|
|Baby Phoenix/GV System  	|  	Konami  	|konamigx.zip |	
|Crystal System BIOS  	|  	BrezzaSoft  	|crysbios.zip|	
|DECO Cassette System  	|  	Data East Corporation | 	decocass.zip|	
| Hyper NeoGeo 64 Bios  	|   	SNK  	| hng64.zip	| 
| Max-A-Flex  	|  	Exidy |  	maxaflex.zip	| 
| Mega Play BIOS  	|	Sega  	|megaplay.zip| 
| Mega-Tech  	|  	Sega  	|megatech.zip	| 
| Multi Amenity Cassette System BIOS  	|  	I'Max |  	macsbios.zip	| 
| Neo-Geo  	|   	SNK  	| **neogeo.zip**	| 
| Nintendo Super System BIOS  	|  	Nintendo  	| nss.zip	| 
| PGM (Polygame Master) System BIOS  	|  	IGS  | 	**pgm.zip**	| 
| PlayChoice-10 BIOS  	|  	Nintendo of America  	| **playch10.zip**| 
| PS Arcade 95  	| 	Eighting / Raizing  	| psarc95.zip| 
| ST-V Bios  	|   	Sega  	| stvbios	| 
| Super Kaneko Nova System BIOS  	|   	Kaneko  	| **skns.zip**| 
| System GX  	|  	Konami  	| **konamigx.zip**| 
| Taito FX1  	|   	Taito  	| taitofx1.zip	| 
| Taito GNET  	|   	Taito  	| taitogn.zip	| 
| TPS  	|  	Tecmo  	|tps.zip	
| ZN1  	|   	Capcom  	| cpzn1.zip	| 
|  ZN2  	|   	Capcom  	| cpzn2.zip	|    
   
Source : [mamedb.com](http://www.mamedb.com/category/BIOS?start=20)   
**en gras : les bios obligatoires à avoir**   
   
###ClrmamePro :   
C'est un logiciel qui vous permet de vérifier, reconstruire vos romsets arcade en fonction d'un fichier  d'information au format xml ou dat.   
   
    
###ClrmamePro : Installation
1. Télécharger ClrmamePro pour <a href="http://mamedev.emulab.it/clrmamepro/#downloads">windows</a> ou pour <a href="http://www.emulab.it/">MacOS</a>, utiliser [Wine](https://doc.ubuntu-fr.org/wine).   
Info : le fichier zip est une version portable.   
2. Installer le.
3. Récupérer le fichier dat de l’émulateur arcade souhaité.
4. Exécuter clrmamepro via un clic droit sur l’icône et choisir exécuter en tant qu'administrateur.   
    
/!\Astuce : Sous Windows, rendez vous sur l’exécutable cmpro64.exe ou cmpro32.exe , puis clic droit , choisir propriétés et aller dans l'onglet compatibilité puis cocher la case Exécuter en tant qu'administrateur. Valider par Ok. Le programme s’exécutera toujours en administrateur maintenant.
    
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

| Mode| Non-Merged |  Split-Merged| Merged |
| :--------------: | :--------------: | :--------------: |:--------------: |
|parent  |  rom 1 nom : abcd crc : 1234	|||
||rom 2 nom : azerty crc : 789|||
|clone 1 |	 | 	| |
|clone 2 | 	  |	||   
* Tableau à compléter.   
Source [tuto Clrmamepro en fr détaillé](http://clrmamepro.free.fr/merger.php)


###Configuration CLRMAMEPRO

<a href="http://www.zimagez.com/zimage/clrmamepro.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/clrmamepro.png" alt="Visionner l'image" /></a>

1. Création du profil.   
Charger le fichier dat en cliquant sur le bouton **Add DatFile**      
<a href="http://www.zimagez.com/zimage/adddatfile.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/adddatfile.png" alt="Visionner l'image" /></a>          
   
2. Exemple fichier mame0.780.dat pour mame2003, choisir votre fichier dat.   
<a href="http://www.zimagez.com/zimage/datfiles.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/datfiles.png" alt="Visionner l'image" /></a>    
Cliquer sur le bouton **Load/update**.   
Puis cliquer sur le bouton **default**, patientez pendant le scan, et une fenêtre s'ouvre cliquer sur OK ALL pour le laisser poursuivre.

Mettre capture d'écran

3. Cliquer sur le bouton settings    
Configuration **ROM-PATH** (1) qui indique le chemin vers la source de vos roms.   
Cliquer sur le bouton **ADD** (2).    
Une fois fait cliquez sur **Set as def** (3)  Valider par ok   
   
<a href="http://www.zimagez.com/zimage/settings11.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/settings11.png" alt="Visionner l'image" /></a>  

Configuration de ADD-PATH qui indique la dossier de destination de vos roms.
Cliquer sur le bouton **ADD**.

<a href="http://www.zimagez.com/zimage/addpath.php" target="_blank" title="add path"><img src="http://www.zimagez.com/miniature/addpath.png" alt="add path" /></a>   
    
Ferme la fenêtre.   
   
Note : vous pouvez ajouter d'autres chemins vers les dossiers samples par exemple.

###Fonction Scanner : Vérification de votre romset.   
    
1. Cliquer sur le bouton Scanner 
2. Cocher set, roms, et samples si vous avez configurer les chemins (1)
3. Choisir l'option correspondant à votre romset non merged, split-merge, merged. (2)
4. Cliquer sur New Scanner.(3)   
    
<a href="http://www.zimagez.com/zimage/scanner10.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/scanner10.png" alt="Visionner l'image" /></a> 
   

###Fonction Rebuild : créer votre romset.
   
Conseil : travailler toujours sur un copie de votre romset avant d'utiliser ce logiciel.   

Exemple avec Mslug3 - à faire   
   
En admettant que vous ayez récupérer un romset non-merged c'est à dire qu'il contient les roms parents avec les roms clones.

1. Cliquer sur le bouton scanner, Décocher samples, chd, et choisir Non-Merged Set, fermer la fenêtre en cliquant sur le croix en haut à droite.     
<a href="http://www.zimagez.com/zimage/scanner9.php" target="_blank" title="scanner"><img src="http://www.zimagez.com/miniature/scanner9.png" alt="scanner" /></a> 

2. Cliquer sur Rebuild    
Indiquer la source de vos roms. 
Vérifier la destination. Choisir Non-Merged Set, décocher remove match source.
Cliquer sur le bouton Rebuid.   
<a href="http://www.zimagez.com/zimage/rebuilder0.php" target="_blank" title="rebuild"><img src="http://www.zimagez.com/miniature/rebuilder0.png" alt="rebuild" /></a>   
Patientez ça peut être long.  
   
### Séparer un romset en fonction de son système (bios) 
   
Dans recalboxOS, nous avons séparé les roms arcade en 3 groupes : mame, fba_libretro et neogeo.   
        
Attention Neogeo par défaut, l'émulateur utilisé est fba_libretro, si vous souhaitez utiliser mame 2003 il vous faudra modifier l'émulateur utilisé par défaut du système.     
Menu Emulationstation (bouton start) puis options jeux > Avanced > neogeo > modifier les options souhaitées.   
   
Pour séparer les roms neogeo contenu dans votre romset mame ou fba_libretro, il suffit de lancer "Merge" puis de cliquer sur le bouton **Systems**.  
   
Le nombre de systèmes peut varier en fonction du fichier dat que vous avez chargé. 

1. Cliquer sur le bouton AutoAssign - les systèmes sont assignés vers votre dossier de roms.   
2. Cliquer sur le bouton None, ça désélectionne tous les systèmes   
3. Cocher uniquement la case [Bios]Neo geo 
   
<a href="http://www.zimagez.com/zimage/systemsassignedsystem-default-paths0.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/systemsassignedsystem-default-paths0.png" alt="Visionner l'image" /></a>  

1. Choisir Non-Merged set
2. Dans la zone Move Set to, indiquer un dossier pour vos roms neogeo.
3. Cliquer sur (Un)Merge   
   
<a href="http://www.zimagez.com/zimage/mergemoveset.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/mergemoveset.png" alt="Visionner l'image" /></a>
   
Vérifier votre dossier.
          

 
### Créer votre fichier dat :    
   
Vous avez vérifier votre romset avec clrmamepro via la fonction Scanner.   
Pour créer un fichier dat personnalisé vous pouvez utiliser le fonction **dir2dat** disponible dans le **Profil**.   
   
<a href="http://www.zimagez.com/zimage/dir2datprofil.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/dir2datprofil.png" alt="Visionner l'image" /></a>
      
Exemple : mame0.78_parent_only.dat, mame0.78_neogeo_only.dat 

1. Indiquer le dossier
2. Choisir le format xml
3. Indiquer des informations
4. Cliquer sur le bouton Create.   
    
<a href="http://www.zimagez.com/zimage/dir2dat0.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/dir2dat0.png" alt="Visionner l'image" /></a> 
    
     
###DatWorkshop Pro   
    
[DatworkShop Pro](http://www.emulab.it/dwp/DWP%202.3.0%20Setup.exe) est une interface graphique utilisant les utilitaires en ligne de commande [datutils, MAMEdiff de Logiqx](http://www.logiqx.com/Tools/). Il permet de gérer vos fichiers DATS mais aussi de travailler dessus pour les convertir en xml ou de créer un romset parent-only et autres.

Tuto à faire  
  

Note :    
déplacer `https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/fba_libretro/FBA_libretro_NEOGEO_only.dat`   
dans le dossier `/recalbox/share_int/roms/neogeo/date file/FBA_libretro_NEOGEO_only.dat`
et ajouter celle de mame2003 neogeo.   


Remerciements : 
Source :    
Consulter :    
 
Prochain tuto : romlister...  

