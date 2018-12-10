Pour démarrer automatiquement le programme, on utilise le dossier `C:\Users\(Nom_d’utilisateur)\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup` que l’on retrouve sur Windows.
 
En effet, tout ce qui se trouve dans ce dossier se lance au démarrage de Windows. On y met donc **automatiquement** un fichier _VBScript_ exécutant le logiciel lors de démarrage de l’ordinateur. C’est ce que l’on fait dans le programme python “_logger.py_”.

 Le choix d’un fichier _**VBScript**_ est le plus raisonnable parce qu’il **n’affiche aucun terminal** lorsqu’on l’exécute (**comme les fichiers .exe**).