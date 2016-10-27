L'idée créer des tutos clrmamepro en quelques clics :  
/!\ Tutoriel en cours de rédaction.
  
- [Définition des mots set; rom; romset; clone](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO/_edit#d%C3%A9finitions)   
- [Qu'est ce qu'un fichier dat](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#quest-ce-quun-fichier-dat-)  
- [Tableau des fichiers dat disponible pour les émulateurs arcade de recalboxOS](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#tableau-des-versions-disponibles-sur-recalbox-manque-la-version-de-rpi-jai-pas-parl%C3%A9-de-imame4all-et-pifba) 
- [Les bios en arcade](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#les-bios-en-arcade-)  
- [Installer et Configuration CLRMamePro](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#clrmamepro-)   
- [Introduction rom parent, clone.](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#roms-parentes-et-roms-clone)
- [Explications non-merged set; split set; merged set](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#diff%C3%A9rence-entre-non-merged-set--split-set-merged-set)
- [Vérifier son romset : scanner](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#fonction-scanner--v%C3%A9rification-de-votre-romset)
- [Mise à jour de son romset : rebuild](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#fonction-rebuild--cr%C3%A9er-votre-romset)
- [Séparer son romset en fonction d'un système (neogeo)](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#s%C3%A9parer-un-romset-en-fonction-de-son-syst%C3%A8me-bios)
- [Créer un fichier dat à partir d'un dossier](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#cr%C3%A9er-votre-fichier-dat-)   
- [Datworkshop Pro : manipuler les fichiers dat](https://github.com/Laddyacris/Wiki/wiki/Tutoriel-CLRMAMEPRO#datworkshop-pro)
-[Mettre à jour votre romset]()
    
### Définitions    
- jeu (game) : indique le nom du jeu    
- set : chacun de versions de jeux   
- clone : version d'un jeu différent de l'original  
- rom : fichier contenu dans un set.
- rom set : ensemble de fichiers (roms) contenu dans un set   

Exemple :  
    
### Qu'est ce qu'un fichier dat ?   
    
Les fichiers dat sont des fichiers textes avec des informations sur les jeux émulés avec une version spécifique de MAME.   
Dans ses fichiers dat, on trouve les informations pour des sets particuliers comme :   
nom de la rom (name), année (year), fabricant (manufacturer), information de fusion (merge), rom parent (romof) ou clone de (cloneof), taille de la rom (size), CRC pour chaque rom.   
CRC est un algorithme qui permet de vérifier l'intégrité d'un fichier, clrmamepro l'utilise pour vérifier vos rom-sets.
  
Exemple : A mettre    
    
Entête indique des informations comme le nom de l'émulateur avec une description, la version et des informations sur l'auteur.   
   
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
<game name="1942">
		<description>1942 (set 1)</description>
		<year>1984</year>
		<manufacturer>Capcom</manufacturer>
		<rom name="01d_sb-2.bin" size="256" crc="8bb8b3df" sha1="49de2819c4c92057fedcb20425282515d85829aa"/>
		<rom name="01m_sb-9.bin" size="256" crc="4921635c" sha1="aee37d6cdc36acf0f11ff5f93e7b16e4b12f6c39"/>
		<rom name="02d_sb-3.bin" size="256" crc="3b0c99af" sha1="38f30ac1e48632634e409f328ee3051b987de7ad"/>
		<rom name="03k_sb-8.bin" size="256" crc="f6fad943" sha1="b0a24ea7805272e8ebf72a99b08907bc00d5f82f"/>
		<rom name="06d_sb-4.bin" size="256" crc="4858968d" sha1="20b5dbcaa1a4081b3139e7e2332d8fe3c9e55ed6"/>
		<rom name="08e_sb-5.bin" size="256" crc="93ab8153" sha1="a792f24e5c0c3c4a6b436102e7a98199f878ece1"/>
		<rom name="09e_sb-6.bin" size="256" crc="8ab44f7d" sha1="f74680a6a987d74b3acb32e6396f20e127874149"/>
		<rom name="1-c11.bin" size="16384" crc="bd87f06b" sha1="821f85cf157f81117eeaba0c3cf0337eac357e58"/>
		<rom name="1-f2.bin" size="8192" crc="6ebca191" sha1="0dbddadde54a0ab66994c4a8726be05c6ca88a0e"/>
		<rom name="1-n3a.bin" size="16384" crc="40201bab" sha1="4886c07a4602223c21419118e10aadce9c99fa5a"/>
		<rom name="1-n4.bin" size="16384" crc="a60ac644" sha1="f37862db3cf5e6cc9ab3276f3bc45fd629fd70dd"/>
		<rom name="1-n5.bin" size="16384" crc="835f7b24" sha1="24b66827f08c43fbf5b9517d638acdfc38e1b1e7"/>
		<rom name="1-n6.bin" size="8192" crc="821c6481" sha1="06becb6bf8b4bde3a458098498eecad566a87711"/>
		<rom name="1-n7.bin" size="16384" crc="5df525e1" sha1="70cd2910e2945db76bd6ebfa0ff09a5efadc2d0b"/>
		<rom name="10e_sb-7.bin" size="256" crc="f4ade9a4" sha1="62ad31d31d183cce213b03168daa035083b2f28e"/>
		<rom name="2-a1.bin" size="8192" crc="3884d9eb" sha1="5cbd9215fa5ba5a61208b383700adc4428521aed"/>
		<rom name="2-a2.bin" size="8192" crc="999cf6e0" sha1="5b8b685038ec98b781908b92eb7fb9506db68544"/>
		<rom name="2-a3.bin" size="8192" crc="8edb273a" sha1="85fdd4c690ed31e6396e3c16aa02140ee7ea2d61"/>
		<rom name="2-a4.bin" size="8192" crc="3a2726c3" sha1="187c92ef591febdcbd1d42ab850e0cbb62c00873"/>
		<rom name="2-a5.bin" size="8192" crc="1bd3d8bb" sha1="ef4dce605eb4dc8035985a415315ec61c21419c6"/>
		<rom name="2-a6.bin" size="8192" crc="658f02c4" sha1="f087d69e49e38cf3107350cde18fcf85a8fa04f0"/>
		<rom name="2-l1.bin" size="16384" crc="2528bec6" sha1="29f7719f18faad6bd1ec6735cc24e69168361470"/>
		<rom name="2-l2.bin" size="16384" crc="f89287aa" sha1="136fff6d2a4f48a488fc7c620213761459c3ada0"/>
		<rom name="2-n1.bin" size="16384" crc="024418f8" sha1="145b8d5d6c8654cd090955a98f6dd8c8dbafe7c1"/>
		<rom name="2-n2.bin" size="16384" crc="e2c7e489" sha1="d4b5d575c021f58f6966df189df94e08c5b3621c"/>
		<rom name="f01_sb-0.bin" size="256" crc="6047d91b" sha1="1ce025f9524c1033e48c5294ee7d360f8bfebe8d"/>
		<rom name="k06_sb-1.bin" size="256" crc="712ac508" sha1="5349d722ab6733afdda65f6e0a98322f0d515e86"/>
	</game>   
```   
   
```
<game name="1942a" cloneof="1942" romof="1942">
		<description>1942 (set 2)</description>
		<year>1984</year>
		<manufacturer>Capcom</manufacturer>
		<rom name="01d_sb-2.bin" merge="01d_sb-2.bin" size="256" crc="8bb8b3df" sha1="49de2819c4c92057fedcb20425282515d85829aa"/>
		<rom name="01m_sb-9.bin" merge="01m_sb-9.bin" size="256" crc="4921635c" sha1="aee37d6cdc36acf0f11ff5f93e7b16e4b12f6c39"/>
		<rom name="02d_sb-3.bin" merge="02d_sb-3.bin" size="256" crc="3b0c99af" sha1="38f30ac1e48632634e409f328ee3051b987de7ad"/>
		<rom name="03k_sb-8.bin" merge="03k_sb-8.bin" size="256" crc="f6fad943" sha1="b0a24ea7805272e8ebf72a99b08907bc00d5f82f"/>
		<rom name="06d_sb-4.bin" merge="06d_sb-4.bin" size="256" crc="4858968d" sha1="20b5dbcaa1a4081b3139e7e2332d8fe3c9e55ed6"/>
		<rom name="08e_sb-5.bin" merge="08e_sb-5.bin" size="256" crc="93ab8153" sha1="a792f24e5c0c3c4a6b436102e7a98199f878ece1"/>
		<rom name="09e_sb-6.bin" merge="09e_sb-6.bin" size="256" crc="8ab44f7d" sha1="f74680a6a987d74b3acb32e6396f20e127874149"/>
		<rom name="1-c11.bin" merge="1-c11.bin" size="16384" crc="bd87f06b" sha1="821f85cf157f81117eeaba0c3cf0337eac357e58"/>
		<rom name="1-f2.bin" merge="1-f2.bin" size="8192" crc="6ebca191" sha1="0dbddadde54a0ab66994c4a8726be05c6ca88a0e"/>
		<rom name="1-n3.bin" size="16384" crc="612975f2" sha1="f3744335862dd4c53925cc32792badd4a378c837"/>
		<rom name="1-n4.bin" merge="1-n4.bin" size="16384" crc="a60ac644" sha1="f37862db3cf5e6cc9ab3276f3bc45fd629fd70dd"/>
		<rom name="1-n5.bin" merge="1-n5.bin" size="16384" crc="835f7b24" sha1="24b66827f08c43fbf5b9517d638acdfc38e1b1e7"/>
		<rom name="1-n6.bin" merge="1-n6.bin" size="8192" crc="821c6481" sha1="06becb6bf8b4bde3a458098498eecad566a87711"/>
		<rom name="1-n7.bin" merge="1-n7.bin" size="16384" crc="5df525e1" sha1="70cd2910e2945db76bd6ebfa0ff09a5efadc2d0b"/>
		<rom name="10e_sb-7.bin" merge="10e_sb-7.bin" size="256" crc="f4ade9a4" sha1="62ad31d31d183cce213b03168daa035083b2f28e"/>
		<rom name="2-a1.bin" merge="2-a1.bin" size="8192" crc="3884d9eb" sha1="5cbd9215fa5ba5a61208b383700adc4428521aed"/>
		<rom name="2-a2.bin" merge="2-a2.bin" size="8192" crc="999cf6e0" sha1="5b8b685038ec98b781908b92eb7fb9506db68544"/>
		<rom name="2-a3.bin" merge="2-a3.bin" size="8192" crc="8edb273a" sha1="85fdd4c690ed31e6396e3c16aa02140ee7ea2d61"/>
		<rom name="2-a4.bin" merge="2-a4.bin" size="8192" crc="3a2726c3" sha1="187c92ef591febdcbd1d42ab850e0cbb62c00873"/>
		<rom name="2-a5.bin" merge="2-a5.bin" size="8192" crc="1bd3d8bb" sha1="ef4dce605eb4dc8035985a415315ec61c21419c6"/>
		<rom name="2-a6.bin" merge="2-a6.bin" size="8192" crc="658f02c4" sha1="f087d69e49e38cf3107350cde18fcf85a8fa04f0"/>
		<rom name="2-l1.bin" merge="2-l1.bin" size="16384" crc="2528bec6" sha1="29f7719f18faad6bd1ec6735cc24e69168361470"/>
		<rom name="2-l2.bin" merge="2-l2.bin" size="16384" crc="f89287aa" sha1="136fff6d2a4f48a488fc7c620213761459c3ada0"/>
		<rom name="2-n1.bin" merge="2-n1.bin" size="16384" crc="024418f8" sha1="145b8d5d6c8654cd090955a98f6dd8c8dbafe7c1"/>
		<rom name="2-n2.bin" merge="2-n2.bin" size="16384" crc="e2c7e489" sha1="d4b5d575c021f58f6966df189df94e08c5b3621c"/>
		<rom name="f01_sb-0.bin" merge="f01_sb-0.bin" size="256" crc="6047d91b" sha1="1ce025f9524c1033e48c5294ee7d360f8bfebe8d"/>
		<rom name="k06_sb-1.bin" merge="k06_sb-1.bin" size="256" crc="712ac508" sha1="5349d722ab6733afdda65f6e0a98322f0d515e86"/>
	</game>
```   


###Tableau des versions disponibles sur Recalbox manque la version de RPI j'ai pas parlé de imame4all et piFBA.  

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
| TPS  	|  	Tecmo  	|tps.zip	|
| ZN1  	|   	Capcom  	| cpzn1.zip	| 
| ZN2  	|   	Capcom  	| cpzn2.zip	|    
   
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

### Différence entre Non-Merged set , Split Set, Merged-Set.

Il existe 3 méthodes de répartition de roms pour gérer ces différentes versions d'un jeu :   
- Not Merged Sets : chaque parent et chaque clone auront un zip à part entière contenant toutes les roms dont il a besoin. C'est de loin la méthode qui prend le plus d'espace sur le disque dur, mais vous n'avez plus à vous posez la question de savoir si les clones sont bien avec leurs parents lorsque vous gravez vos roms par exemple.    
- Split Sets : le set parent a un zip contenant toutes les roms dont il a besoin. Le(s) set(s) clone(s) a un zip qui ne contient que les roms différentes de celle du set parent. Toutefois, les sets clones auront besoin de certaines roms communes, contenues dans le zip parent, pour pouvoir fonctionner. Cette solution est celle qui prend le moins de place sur le disque dur, mais si les sets clones ne sont pas dans le même répertoire que celui des sets parents, ils ne fonctionneront pas.   
- Merged Sets : parents et clones d'un jeu seront contenus dans un seul gros zip. C'est une solution intermédiaire niveau place. Plus grosse qu'en split et moins qu'en not merged. Le problème de séparation parent/clone est aussi résolu. Le seul inconvénient reste pour mettre à jour ses roms si les clone ne vous intéressent pas.    

| Mode| Non-Merged |  Split-Merged| Merged |
| :--------------: | :--------------: | :--------------: |:--------------: |
|parent  |  rom 1 nom : abcd crc : 1234	|||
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
   
En admettant que vous ayez récupérer un romset **non-merged** c'est à dire qu'il contient les roms parents avec les roms clones.

1. Cliquer sur le bouton scanner, Décocher samples, chd, et choisir Non-Merged Set, fermer la fenêtre en cliquant sur le croix en haut à droite.     
<a href="http://www.zimagez.com/zimage/scanner9.php" target="_blank" title="scanner"><img src="http://www.zimagez.com/miniature/scanner9.png" alt="scanner" /></a> 

2. Cliquer sur Rebuild    
Indiquer la source de vos roms. 
Vérifier la destination. Choisir Non-Merged Set, décocher remove match source.
Cliquer sur le bouton Rebuid.   
<a href="http://www.zimagez.com/zimage/rebuilder0.php" target="_blank" title="rebuild"><img src="http://www.zimagez.com/miniature/rebuilder0.png" alt="rebuild" /></a>   
Patientez ça peut être long.  
   
### Séparer un romset en fonction de son système (bios) à partir d'un romset complet 
   
Dans recalboxOS, nous avons séparé les roms arcade en 3 groupes : mame, fba_libretro et neogeo.   
        
Attention pour Neogeo par défaut, l'émulateur utilisé est fba_libretro, si vous souhaitez utiliser mame 2003 il vous faudra modifier l'émulateur utilisé par défaut du système.     
Menu Emulationstation (bouton start) puis options jeux > Avanced > neogeo > modifier les options souhaitées.   
   
Pour séparer les roms neogeo contenu dans votre romset mame ou fba_libretro, il suffit de lancer "Scanner" puis de cliquer sur le bouton **Systems**.  
   
Le nombre de systèmes peut varier en fonction du fichier dat que vous avez chargé. 

1. Cliquer sur le bouton AutoAssign - les systèmes sont assignés vers votre dossier de roms.   
2. Cliquer sur le bouton None, ça désélectionne tous les systèmes   
3. Cocher uniquement la case [Bios]Neo geo et choisir un dossier pour neogeo.   
   
<a href="http://www.zimagez.com/zimage/systemsassignedsystem-default-paths0.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/systemsassignedsystem-default-paths0.png" alt="Visionner l'image" /></a>  

1. Choisir Non-Merged set
2. Dans la zone Move Set to, indiquer un dossier pour vos roms neogeo.
  
Vérifier votre dossier.   
    
###Séparer un romset contenu les roms parents uniquement.   
   
Il vous suffit de créer un profil avec le fichier dat souhaité. Dans ce cas, mame2003_parent_only.dat (avec ou sans neogeo à vous de voir) .   
- rom-path (dossier contenant toutes vos roms)   
- add-path (dossier de destination)   
- add samples-path (si vous le souhaitez)   
- Cocher la case backup et indiquer un dossier de backup.   
- Bouton systems cocher auto-assign.  
   
Une fois fait, cliquer sur scan. Et voila, consulter votre dossier source (rom-path) vous verrez que les roms non indiqués dans votre fichier dat, ont été déplacé dans votre dossier backup.   
    


          

 
### Créer votre fichier dat :    
   
Vous avez vérifier votre romset avec clrmamepro via la fonction Scanner.   
Pour créer un fichier dat personnalisé vous pouvez utiliser le fonction **dir2dat** disponible dans le **Profil**.   
   
<a href="http://www.zimagez.com/zimage/dir2datprofil.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/dir2datprofil.png" alt="Visionner l'image" /></a>
      
Exemple : mame0.78_neogeo_only.dat 

1. Indiquer le dossier (1)
2. Choisir le format xml (2)
3. Indiquer des informations (3)
4. Cliquer sur le bouton Create.(4)   
    
<a href="http://www.zimagez.com/zimage/dir2dat0.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/dir2dat0.png" alt="Visionner l'image" /></a> 

###Mise à jour de votre romset.   
    
A. Prérequis :   
- Multiples versions de romsets complets   
- Mame update pack 
- Télécharger le fichier dat adéquate   
- Créer un nouveau profil avec le fichier dat téléchargé précédemment.    

B. Configuration
- rom-path (le dossier source de vos roms) (1)   
- add-path (ajouter tous les dossiers de romsets que vous possèdez, plus il y en a mieux c'est. (2)   
- sample-path (ajouter le dossier samples de vos romsets) (3)   
- Configurer un dossier de backup (4)   
   
C. Scanner votre romset   
- Cocher les options suivantes : (mettre capture)
   
D. Analyse des statistics.   
     
Ce qui nous intéresse ici est la partie en haut **Missing**.   
Cette partie **Missing** vous indique les sets, roms, samples manquants.  
Je vous laisse relire les définitions plus haut.   
Valider par Ok pour fermer la fenêtre, oui mais quelles sont les sets manquants.   
Il suffit de cliquer sur le bouton **Miss list** qui vous indiquera les sets manquants.   
   
**Comment faire pour combler les sets manquants:**  
     
Avec le nom indiqué dans le fichier vous pouvez rechercher les sets manquants sur différents moteurs de recherche avec les mots clés suivants : mame nomdufichier.zip       
Il y a fort à parier que vous tombiez sur des sites proposants les archives manquantes.   
Récupérer les et placer dans un dossier nommé missing par exemple.   
Une fois tous les sets manquants récupérés , ajouter le dossier dans la partie settings > add-path.
Relancer un scan. Si tout va bien vous aurez diminuer vos sets manquants.  
Recommencer autant de fois que nécessaire si il vous en manque.

**Combler les roms manquantes :**   
   
C'est la partie la plus longue et fastidieuse pour reconstituer vos romsets complets.
Pour plus de facilité, exporter la liste des roms manquantes.

Analyse d'une rom manquante
```
Burger Time (Data East USA) [graphics issues, use parent romset!] [folder: btime3 - parent: btime - size: 56kb]
missing rom: ab03-3.6b [size: 2048] [CRC32: f699d797]
missing rom: ab04-3.9b [size: 4096] [CRC32: 5d90c696]
missing rom: ab05-3.10b [size: 4096] [CRC32: c2b44b7f]
missing rom: ab05a-3.12b [size: 4096] [CRC32: 12e9f58c]
missing rom: ab06-3.13b [size: 4096] [CRC32: e0b993ad]
missing rom: ab07-3.15b [size: 4096] [CRC32: 91986594]
```
    
Burger Time (Data East USA) : nom du set    
[graphics issues, use parent romset!] : il s'agit d'un clone btime3.zip avec des problèmes graphiques, il est conseillé d'utiliser la rom parent btime.zip.   
[folder: btime3 - parent: btime - size: 56kb] :  rappelez vous  plus haut je vous disais que les roms clone étaient toujours accompagnées d'un chiffre ou lettre.   
Ici il s'agit d un clone btime3.zip. et sa rom parente est btime.zip


missing rom: ab03-3.6b : information sur le fichier (rom) manquant dans l'archive
[size: 2048] [CRC32: f699d797] : information sur la taille/poids de ce fichier avec la signature CRC pour identifier.   
En utilisant les informations suivantes dans votre moteur de recherche préféré : ab03-3.6b CRC32: f699d797   
Il est fort possible que vous trouviez votre rom manquante, il suffit de refaire la recherche sur les autres fichiers. Ils peuvent ou non être contenu déjà dans l'archive récupérée.
Récupérer vos fichiers manquants que vous placerez dans un dossier missing comme précédemment.  
Une fois terminée , ne pas oublier d'ajouter le dossier dans settings > add-path.  
Relancer une nouvelle fois votre scan.
    

    
     
###DatWorkshop Pro   
    
[DatworkShop Pro](http://www.emulab.it/dwp/DWP%202.3.0%20Setup.exe) est une interface graphique utilisant les utilitaires en ligne de commande [datutils, MAMEdiff de Logiqx](http://www.logiqx.com/Tools/). Il permet de gérer vos fichiers DATS mais aussi de travailler dessus pour les convertir en xml ou de créer un romset parent-only et autres.

Tuto à faire 

####Configuration datworkshop Pro avec clrmamepro   
Menu Tools > Options > onglet Ext Tools   
Indiquer le chemin de l'exécutalble de clrmamepro : cmpro64.exe   
Cette configuration permet d'exporter votre fichier dat vers un nouveau profil de clrmamepro.   
   
Pour une meilleure confort de gestion de vos fichiers dat; je vous conseille de les placer dans le dossier du logiciel 7 `%programfiles%\Dat Workshop Pro\DatFiles`   
   
Les fichiers Dat apparaîtront directement dans l'interface du logiciel

#### Dat Explorer   

Permet d'importer votre fichier dat et de l’éditer.   
1. Sélectionner votre fichier dat.   
2. Cliquer sur le bouton dat explorer.   
3. Dat info donne des renseignements sur l'auteur du fichier dat, la version de mame. Vous pouvez éditer ses informations en double cliquant sur les informations. Utile lorsque vous créez votre fichier dat personnalisé.   
4. ressource set indique les listes des bios systèmes référencés par votre fichier Dat et qui logiquement doivent se trouver dans votre romset. N'hésitez pas à vérifier.   
5. Gameset et description : liste des noms des sets (gameset) avec le nom du jeu (description).    
6.Set info : donne des informations complètes sur le set (nom, description, éditeur, année de sortie du jeu, cloneof indique si le set est un clone d'un jeu; romof indique la rom parente; sampleof si il existe un sample audio pour le clone.   
7. Liste du contenu du set du jeu.    
    
<a href="http://www.zimagez.com/zimage/datworkshopdatexplorer.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/datworkshopdatexplorer.png" alt="Visionner l'image" /></a>   
      

#### Custom DAT File   
  
1. Indiquer la source de votre fichier dat   
2. Cliquer sur le bouton select all  
3. Indiquer le destination de votre nouveau fichier dat.   
4. Cocher les informations que vous ne souhaitez pas conservés, dans l'exemple je souhaite créer un fichier dat contenant uniquement les roms parentes sans les clones.   
5. Cliquez sur le bouton create. Patientez. Une fois terminée; charger votre nouveau fichier dat et editer les informations (dat info).   
   
<a href="http://www.zimagez.com/zimage/customdatfile.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/customdatfile.png" alt="Visionner l'image" /></a>   
   
#### Wish list find file finder     
    
1. Charger le fichier dat précédemment créé (1)
2. Charger le dossier source de vos roms (2)  
3. Charger le dossier de destination pour vos roms(3)
4. Dans la zone action il y a plusieurs possibilités :    (4)    
a. scan source folder      
b. scan dest folder   
c. copy to destination   
d. move to destination     
Personnellement; j'ai choisi **copy to destination**.   
5. Cliquer sur Start   (5)     
    
<a href="http://www.zimagez.com/zimage/wishlist.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/wishlist.png" alt="Visionner l'image" /></a>   


  

Note :    
déplacer `https://github.com/recalbox/recalbox-buildroot/blob/rb-4.0.X/board/recalbox/fsoverlay/recalbox/share_init/roms/fba_libretro/FBA_libretro_NEOGEO_only.dat`   
dans le dossier `/recalbox/share_int/roms/neogeo/date file/FBA_libretro_NEOGEO_only.dat`
et ajouter celle de mame2003 neogeo.   


Remerciements : 
Source :    
Consulter :    



###Travaux : Option set informations    
Après configuration de clrmamepro, lancer le scan de votre romset.   
Une fenêtre nommé set information apparaît.   
Cliquer sur le bouton set information   
Pour créer un fichier dat contenant uniquement les roms parentes    
Cliquer sur le bouton avail.sets   
Décocher les cases clones et parent si cochées   
Entrer les informations suivantes: `%c=?*`    
Vous remarquerez que seuls les clones sont sélectionnés      
Cliquez sur le bouton invert ; la sélection est inversée et maintenant les roms parentes sont sélectionnées      
Cliquez sur le bouton export ; donner un nom à votre fichier dat (mame2003_parent_only)   
 
Prochain tuto : romlister...  


