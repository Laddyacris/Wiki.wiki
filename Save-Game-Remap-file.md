Salut
juste un pense bête de mes tests matinaux pour ecrire un wiki plus tard.

###FBA LIBRETRO   
   
L'option Save Game Remap file permet de créer un mapping personnalisé pour un jeu dédié. 
Malheurseusement cette option n'est pas disponible pour tous les cores.   
   
Les informations de mapping crée un fichier `/recalbox/share/system/.config/retroarch/remap/system/name_game.rmp`    contenant les informations inputs de chaque joueur :    
   
EXEMPLE 1943KAI sous FBA LIBRETRO : /recalbox/share/system/.config/retroarch/remap/FBA Alpha/1943kai.rmp
```
input_player1_b = "8"
input_player1_y = "0"
input_player1_select = "2"
input_player1_start = "3"
input_player1_up = "4"
input_player1_down = "5"
input_player1_left = "6"
input_player1_right = "7"
input_player1_a = "8"
input_player1_x = "9"
input_player1_l = "10"
input_player1_r = "11"
input_player1_l2 = "12"
input_player1_r2 = "13"
input_player1_l3 = "14"
input_player1_r3 = "15"
input_player1_l_x = "0"
input_player1_l_y = "1"
input_player1_r_x = "2"
input_player1_r_y = "3"
input_player2_b = "0"
input_player2_y = "1"
input_player2_select = "2"
input_player2_start = "3"
input_player2_up = "4"
input_player2_down = "5"
input_player2_left = "6"
input_player2_right = "7"
input_player2_a = "8"
input_player2_x = "9"
input_player2_l = "10"
input_player2_r = "11"
input_player2_l2 = "12"
input_player2_r2 = "13"
input_player2_l3 = "14"
input_player2_r3 = "15"
input_player2_l_x = "0"
input_player2_l_y = "1"
input_player2_r_x = "2"
input_player2_r_y = "3"
input_player3_b = "0"
input_player3_y = "1"
input_player3_select = "2"
input_player3_start = "3"
input_player3_up = "4"
input_player3_down = "5"
input_player3_left = "6"
input_player3_right = "7"
input_player3_a = "8"
input_player3_x = "9"
input_player3_l = "10"
input_player3_r = "11"
input_player3_l2 = "12"
input_player3_r2 = "13"
input_player3_l3 = "14"
input_player3_r3 = "15"
input_player3_l_x = "0"
input_player3_l_y = "1"
input_player3_r_x = "2"
input_player3_r_y = "3"
input_player4_b = "0"
input_player4_y = "1"
input_player4_select = "2"
input_player4_start = "3"
input_player4_up = "4"
input_player4_down = "5"
input_player4_left = "6"
input_player4_right = "7"
input_player4_a = "8"
input_player4_x = "9"
input_player4_l = "10"
input_player4_r = "11"
input_player4_l2 = "12"
input_player4_r2 = "13"
input_player4_l3 = "14"
input_player4_r3 = "15"
input_player4_l_x = "0"
input_player4_l_y = "1"
input_player4_r_x = "2"
input_player4_r_y = "3"
input_player5_b = "0"
input_player5_y = "1"
input_player5_select = "2"
input_player5_start = "3"
input_player5_up = "4"
input_player5_down = "5"
input_player5_left = "6"
input_player5_right = "7"
input_player5_a = "8"
input_player5_x = "9"
input_player5_l = "10"
input_player5_r = "11"
input_player5_l2 = "12"
input_player5_r2 = "13"
input_player5_l3 = "14"
input_player5_r3 = "15"
input_player5_l_x = "0"
input_player5_l_y = "1"
input_player5_r_x = "2"
input_player5_r_y = "3"
```   
   

Pour modifier le mapping :   
Menu retroarch &gt; hotkey+B   
Quick Menu &gt; Core inputs options    
<a href="http://www.zimagez.com/zimage/coreoption.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/coreoption.png" alt="Visionner l'image" /></a>    

Modifier l'attribution des boutons   
Exemple : j'ai attribué user 1 fire sur le bouton B et les bombs sur le bouton A   
<a href="http://www.zimagez.com/zimage/coreinputcoptions.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/coreinputcoptions.png" alt="Visionner l'image" /></a>   
   
   
Utiliser le chargement automatique core option :    

Save ON EXIT > ON   
User per-game core option > ON  
Load Remap file auto > ON   
<a href="http://www.zimagez.com/zimage/configuration4.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/configuration4.png" alt="Visionner l'image" /></a>   

Sortir du menu retroarch   
Pour vérifier que l'option est bien activé, sortir du jeu, et relancer le.   
Le fichier est automatiquement rechargé si il est disponible.   