<div align="center" color="#0094D2">
	<img src="https://raw.githubusercontent.com/RetroBox/RetroBox-Artworks/master/retrobox_logo.png" height="200" alt="W" /><br><br>
    
    
</div>

# Installation de RetroPie sur RetroBox



## Matériels :

* Un ordinateur connecter à Internet

* La RetroBox

* Une carte SD de MINIMUM 4go

* Cable USB micro USB to USB

* Mini HDMI to HDMI

* Chargeur 5V

* Manette (Liste de compatibilité ici :  [https://github.com/RetroPie/RetroPie-Setup/wiki/Controllers](https://github.com/RetroPie/RetroPie-Setup/wiki/Controllers))

* Un réseau wifi WPA

## Fichiers nécessaires :

* RetroPie :[https://retropie.org.uk/download/](https://retropie.org.uk/download/)

* RetroBox files : [http://file.happyblocks.info/retrobox/project/RetroBox%20Files.rar](http://file.happyblocks.info/retrobox/project/RetroBox%20Files.rar)

* Etcher : [https://etcher.io/](https://etcher.io/)

* Putty : [https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

* WinSCP : [https://winscp.net/eng/download.php](https://winscp.net/eng/download.php)

## Préface :

* Soyez patient, cela peut prendre du temps

* Si vous avez le moindre problème contacter nous ! (Sur notre site ou par e-mail : @retrobox. )

## Partie sur ordinateur :

* Graver retropie.img sur la carte sd avec etcher.io

![image alt text](http://retrobox.happyblocks.info/project/Image/manual/RetroPie/FR/image_2.png)

* Ejecter la carte sd et insérez là dans votre RetroBox et patientez pour le premier démarrage

![image alt text](http://retrobox.happyblocks.info/project/Image/manual/RetroPie/FR/http://retrobox.happyblocks.info/project/Image/manual/RetroPie/FR/image_3.png)

## Partie sur télévision :

* Branchez la RetroBox en HDMI sur un écran, Puis démarré la. (En ayant branché la manette)

* Appuyez sur le bouton "start" puis aller dans “Wifi” et configurez votre réseau wifi (Attention WP2 / WPA seulement et le pc doit être sur le même réseau)

* Puis redémarré la.

## Retour sur l’ordinateur :

* Se connecter en ssh sur l’adresse ip de la RetroBox avec le logiciel Putty, puis, tapez ceci :

* **En login :** pi

* **En mot de passe :** raspberry

* Exécutez les commandes suivantes :

![image alt text](http://retrobox.happyblocks.info/project/Image/manual/RetroPie/FR/image_4.png)

[https://retropie.org.uk/forum/topic/295/retropie-and-waveshare-32b/2](https://retropie.org.uk/forum/topic/295/retropie-and-waveshare-32b/2)

dtoverlay=pwm-2chan,pin=19,func=2,pin2=13,func2=4

[https://www.raspberrypi-spy.co.uk/2013/07/how-to-use-a-mcp23017-i2c-port-expander-with-the-raspberry-pi-part-1/](https://www.raspberrypi-spy.co.uk/2013/07/how-to-use-a-mcp23017-i2c-port-expander-with-the-raspberry-pi-part-1/)

[https://retropie.org.uk/forum/post/107204](https://retropie.org.uk/forum/post/107204)  RESET

[https://www.raspberrypi.org/forums/viewtopic.php?t=83317](https://www.raspberrypi.org/forums/viewtopic.php?t=83317)

![image alt text](http://retrobox.happyblocks.info/project/Image/manual/RetroPie/FR/image_5.png)Faîtes CTRL+C pour copier le code ci-dessus, puis dans putty, faîtes clique droit pour coller !

* Puis lancer WinSCP et connecter vous avec les même login que pour Putty, puis, aller dans :

* /RetroPie/system/resources/splash/

* Et glisser dans WinSCP les fichiers de l’archive :

* RetroPieintro.mp4

* logo.png

* logo-version.png

![image alt text](http://retrobox.happyblocks.info/project/Image/manual/RetroPie/FR/image_6.png)

![image alt text](http://retrobox.happyblocks.info/project/Image/manual/RetroPie/FR/image_7.png)( Vous n’avez plus besoin de manette désormais)

## Conclusion :

Et voilà vous avez réussi l’installation de RetroPie sur la raspberry pi ! Pour continuer l’installation, regarder sur l’autre manuel pour installer des jeux. 
