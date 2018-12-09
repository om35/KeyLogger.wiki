**Rappel:**

_**Objectif du projet :**_
* Programmation **simple** et **_discrète_** d'un keylogger en **python** implémentant un **_démarrage automatique_**.
* La trace écrite des touches saisies au clavier est stockée dans un fichier texte en local dans le dossier du keylogger. 
* Le logiciel envoie un mail comportant ce fichier à une fréquence en secondes facilement paramétrable.


Dans l’ensemble du projet, nous utilisons :
1.    3 fichiers python : “**_initialisation.py_**”, “**_logger.py_**” et “**_send_email.py_**”
1.    2 fichiers VBScript : “**_FirstBoot.vbs_**” et “**_StopALL.vbs_**”
1.    4 fichiers batch : “**_FirstBoot.bat_**”, “**_StopALL.bat_**”, “**_log.bat_**” et “**_mail.bat_**”
1.    1 fichier “**_key_log.txt_**”
Et ces fichiers suivent une structure de cette forme :
* “**initialisation.py**” -> ce programme crée deux fichiers .vbs (“_FirstBoot.vbs_” et “_StopALL.vbs_”) dans le `dossier principal` et deux fichiers .bat (“_FirstBoot.bat_” et “_StopALL.bat_”) dans le dossier `system`.

**Initialement, le dossier principal contient que ces fichiers:**

![sxs](https://user-images.githubusercontent.com/45729715/49702368-b8292c00-fbf7-11e8-8bc3-13e17ecd3c01.png)

**Lorsque on effectue un double-clic sur _initialisation.py_:**

![dz](https://user-images.githubusercontent.com/45729715/49702371-b95a5900-fbf7-11e8-8622-dfe791a799e6.png)


* **“_FirstBoot.vbs_”** permet de **lancer** le fichier “_FirstBoot.bat_” situé dans `system`
* **“_StopALL.vbs_”** permet de **lancer** le fichier “_StopALL.bat_” situé dans `system`


* L’ensemble de ce mécanisme mélangeant fichiers batch et fichiers VBScript permet de **masquer** l’exécution du programme. Rien ne s’affiche à l’écran, mis à part lors de l’initialisation par l’intermédiaire de “_**initialisation.py**_” qui se fait qu’une seule fois lors de la première utilisation du logiciel.

* **Remarque:** _si vous avez utilisé le logiciel et vous voulez changer de machine et l’exécuter dans un autre ordinateur , il faut obligatoirement ré-exécuter “initialisation.py” pour mettre à jour les chemins des fichiers et des dossiers ._ 



**Dans le dossier `system` on trouve :** 

* “_**logger.py**_” -> ce programme s’occupe de la lecture et de la retranscription des touches saisies au clavier dans un fichier “_**key_log.txt**_”, qu’il crée s’il n’existe pas ou qu’il complète s’il existe. De plus, le programme implémente le démarrage automatique du logiciel.

**Exemple d'un fichier _key_log.txt_**

![des](https://user-images.githubusercontent.com/45729715/49702497-f541ee00-fbf8-11e8-8cab-3bcd36f630dd.png)

* “_**send_email.py**_” -> ce programme s’occupe de l’envoi d’un mail contenant en pièce jointe le fichier “_key_log.txt_” avec une fréquence de trente minutes(ou plus). Le fichier “_key_log.txt_” ne contiendra que les touches entrées au clavier qui ont été lues après le dernier mail envoyé. L’utilisateur du logiciel pourra paramétrer l’adresse mail sur laquelle il veut recevoir le mail s’il le souhaite, en entrant son adresse dans la variable “toaddr”, Sinon , vous allez trouvez dans le `Readme` une adresse email avec le mot de passe où vous allez trouvez le fichier _**Key_log.txt**_.

* **_log.bat_** -> permet de lancer _logger.py_.
* **_mail.bat_** -> permet de lancer _send_email.py_.
* **_FirstBoot.bat_** -> fichier crée à partir d'un double-clic sur _initialisation.py_ (situé dans le dossier principal). _FirstBoot.bat_ permet de lancer deux autres fichiers batch relatifs à nos deux programmes python qui sont “log.bat” et “mail.bat”.
* **_StopALL.bat_** -> fichier crée à partir d'un double-clic sur _initialisation.py_ (situé dans le dossier principal). _StopALL.bat_ permet d'arrêter l’exécution des deux programmes pythons, supprime le démarrage automatique du logiciel, supprime la trace écrite des touches entrées au clavier.