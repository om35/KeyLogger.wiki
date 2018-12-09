* Nous avons rencontré des difficultés pour exécuter notre logiciel de sorte qu’aucune trace ne soit visible par l’utilisateur. Effectivement, nous avons d’abord pensé à rendre exécutable nos deux programmes python _logger.py_ et _send_email.py_. On a alors essayé d’utiliser l’outil python `py2exe`, puis l’outil `cx_Freeze` qui permettent de transformer un fichier d’extension `.py` en fichier d’extension `.exe`. Mais la conversion était mise en échec à cause d’un problème lié aux bibliothèques que l’on utilise dans nos deux programmes. 

* On a donc ensuite pensé à utiliser des fichiers _batch_ disponibles sur Windows, mais cela n’était pas suffisant pour cacher complètement le terminal. Ce dernier s’affichait puis se fermait une seconde plus tard. 

**Solution !**

* La solution que nous avons alors retenu est celle de l’utilisation de fichiers **VBScript** qui exécutent nos fichiers _batch_ sans que l’utilisateur de l’ordinateur ne puisse se douter de l’exécution d’un programme malveillant.  
