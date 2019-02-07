Il est maintenant possible d'installer des applications linux native sur linux à l'aide de [Windows Subsystem for Linux (WSL)](https://docs.microsoft.com/en-us/windows/wsl/faq).
Ce système est en quelques sortes de la virtualisation, sauf avec une pénalité en performance moindre.
Grâce à cela notre ia peut être installé dans un environnement Windows.

## Installer un environnement Ubuntu
Voici les étapes pour installer tous cela:
 - Installer Ubuntu 18.04 for Windows  en suivant [les instructions ici](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
 - Après avoir installer la distribution, initialisé la en appelant Ubuntu1804.exe. Vous pouvez accèder à ubuntu1804.exe en appuyant sur la touche  <kbd>Windows</kbd> -> tapez `ubuntu1804.exe`.
Lors de l'initialisation vous allez entré votre nom d'utilisateur et mot de passe pour ubuntu.
 - Une fois l'initialisation complété installez les packets de dépendance avec la commande suivante: `sudo apt update && sudo apt upgrade && sudo apt install xfce4-terminal`
 - Ensuite, tapez la commande suivante `echo 'export DISPLAY=:0.0' >> ~/.bashrc
 - Ensuite dans Windows, téléchargez et installez [VcXrv](https://sourceforge.net/projects/vcxsrv/). 
 - Pour pouvoir démarrer VcXrv avec la bonne configuration à chaque redémarrage de Windows, il est préférable de créer un raccourci dans le dossier `C:\Startup`. L'exécutable du raccourci est `"C:\Program Files\VcXsrv\vcxsrv.exe" :0 -ac -terminate -lesspointer -multiwindow -clipboard -wgl -dpi auto`.
 - Exécuté le raccourci que vous venez de créer. Ensuite, il faut créer un fichier `linux-terminal.vbs` dans le dossier ` C:\apps\appLinks\linux-terminal.vbs`. Copier le code suivant dans ce fichier:
```
args = "-c" & " -l " & """DISPLAY=:0 xfce4-terminal"""
WScript.CreateObject("Shell.Application").ShellExecute "bash", args, "", "open", 0
```
 - Ensuite créer un raccourci vers notre ce fichier, ce raccourci va avoir comme "Target" : `C:\Windows\System32\wscript.exe C:\apps\appLinks\linux-terminal.vbs` et comme "Start In" : `%USERPROFILE%`

## Install l'IA
Si les précédentes étapes ont marché, vous devriez être capable d'ouvrir un terminal linux en appelant `linux-terminal`.  Maintenant, vous pouvez installer l'IA.
 - Ouvrez un terminal linux et installer Pycharm dans linux avec `sudo snap install pycharm-professional --classic`.
 - [TODO] Expliquez comment créer un raccourci qui lance pycharm à partir de Windows
 - Suivre [les instructions pour installer l'IA ici et sur comment configurer PyCharm](https://github.com/RoboCupULaval/StrategyAI).
