### Netplay

Apparu dans la version 2018.06.27 de recalbox.   
Le netplay est une fonctionnalité de retroarch, il ne sera donc disponible uniquement pour les cores libretro.
Les émulateurs standalones ne sont pas compatibles : Dreamcast, Moonlight, N64 mupen64plus, Amiga. 

### Bien commencer   

- Utilisation des fullromsets no-intro pour consoles conseillés   
  - Définition no-intro : no-intro.org   

### Trier les romsets   

- Trier vos romsets inutiles de conserver la même version d'un même dans différentes langues

  - Utilisation de logiciel de tri :   
    - [Universal Rom Cleaner](https://github.com/Universal-Rom-Tools/Universal-ROM-Cleaner/releases)
    - Trier manuellement
    - Trier avec clrmamepro ou RomCenter à l'aide d'un fichier dat   
   
Note : certains roms USA sont requises pour valider les retroachievements.   

### Vérifier vos romsets à l'aide d'un fichier dat.

- Fichiers dat
  - Télécharger les fichiers dat de votre console sur : datomatic.no-intro.org

- Logiciels d'audit :   
  - [Romulus Rom Manager](http://romulus.net63.net/#downloads)
  - [Clrmamepro](https://mamedev.emulab.it/clrmamepro/)
  - [RomCenter](http://www.romcenter.com/)

### Scraper vos romsets 

- Scrapper vos roms avec des logiciels dédiés : 
 Conserver  plus d'information dans le titre de vos jeux (Metadata exemple : Hack Region traduction )
   - [Skraper](https://www.skraper.net/) compatible windows/Linux et bientôt Mac.   
   - [Universal XML Scraper](https://github.com/Universal-Rom-Tools/Universal-XML-Scraper) compatible windows [Tuto video](https://www.youtube.com/watch?v=vV8DxtdOCaU&index=15&list=PL2oNQ0AT7fx2ExiSNrfHUzga5GnogI4sh)
   - Scrapper avec l'outil à intégrer de recalbox.

### Hasher vos roms

Le HASH est une empreinte numérique unique pour une meilleure reconnaissance lors du choix d’une partie.  
- Menu Emulationsation >  Options des jeux / Options netplay > HASH   

### Compatibilité Netplay :  
  
- Arcades : 
  - Fba_libretro (core fba_libretro 0.2.97.43)
  - mame 2003 (core mame_078)
  - neogeo (core fba libretro 0.2.97.43)

- Consoles : 
  - mastersystem (picodrive)
  - megadrive (picodrive)
  - nes
  - snes (snes9x - enable multitap)
  - pcengine 
  - sega32x
  - sg1000 
  - supergrafx

### Netplay requis test de la part de la communauté

- Atari 2006
- Thomson 08
- Lynx
- VirtualBoy
- Sinclair - ZX 81
- Neo Geo Pocket / COLOR

- Pour activer le netplay : 
   
Editer le fichier recalbox.conf et ajouter le nom du core dans cette ligne : 
```
global.netplay.systems=fba_libretro,mame,mastersystem,megadrive,neogeo,nes,pcengine,sega32x,sg1000,snes,supergrafx
```


### Netplay Non compatible   
   
- Consoles :   
   - gb/gba/gbc/psx/n64/psp/prboom/nxengine/scummvm/dosbox/3DS
   - atari7800/atarist/amstradCPC(Caprice)/vectrex/game and Watch/odyssey/ZSpectrum/ 

- Emulateurs standalones :   
  - reicast,N64 MupenPlus, Amiga.

### Rejoindre : 
 - [Le forum recalbox](https://forum.recalbox.com/)
 - Le discord netplay

### Tutoriels : 
- [Tutoriel Netplay](https://www.youtube.com/watch?v=cC8_64SiE_0&index=20&list=PL2oNQ0AT7fx2ExiSNrfHUzga5GnogI4sh)

### Sources :    
- [Docs Core Libretro](https://docs.libretro.com/)
- [Tech Netplay](https://docs.libretro.com/tech/netplay/)
- [F.A.Q Netplay](https://docs.libretro.com/guides/netplay-faq/)