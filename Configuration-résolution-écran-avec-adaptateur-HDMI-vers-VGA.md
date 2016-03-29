Voici quelques astuces pour régler votre écran avec le format souhaité.

**### Si vous obtenez un écran noir :    **

éditez le fichier /boot/config.txt, et commentez la ligne
`hdmi_drive=2`   
avec un # :   
`#hdmi_drive=2`   


[Connectez-vous en ssh via Putty](https://github.com/recalbox/recalbox-os/wiki/acces-via-WinSCP-%28FR%29)



### **Trouver la résolution de votre écran avec la commande suivante : **

`tvservice -m DMT`

il va renvoyer différentes valeurs de ce genre , exemple sur le mien la réponse est :

`(prefer) mode 35: 1280x1024 @ 60Hz 5:4, clock:108MHz progressive`

ensuite editer recalbox.conf et modifier le paramètre suivant avec nano :

`nano /recalbox/share/system/recalbox.conf`

Entrer la valeur de votre écran :    
`;global.videomode=CEA 4 HDMI`   
`global.videomode=DMT 35 HDMI`  


et enfin toujours dans recalbox.conf, régler la résolution de chaque emulateur : 4/3 ou 5/4

`## Set ratio for all emulators (auto,4/3,16/9,16/10,custom)`   
`global.ratio=custom`   