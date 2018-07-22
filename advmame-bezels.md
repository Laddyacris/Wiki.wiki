### Ajouter des bezels sur advance mame , émulateur standalone, pour recalbox.   
   

Editer le fichier `/system/configs/advancemame/advmame.rc.origin`   
   
Ajouter ses différentes lignes :    
   
```
dir_artwork /recalbox/share/system/.advmame/artwork
display_artwork_backdrop yes
display_artwork_bezel yes
display_artwork_crop no
display_artwork_overlay yes
```