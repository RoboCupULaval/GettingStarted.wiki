Il est maintenant possible d'installer des applications linux native sur linux à l'aide de [Windows Subsystem for Linux (WSL)](https://docs.microsoft.com/en-us/windows/wsl/faq).
Ce système est en quelques sortes de la virtualisation, sauf avec une pénalité en performance moindre.
Grâce à cela notre ia peut être installé dans un environnement Windows.

## Installer un environnement Ubuntu
Voici les étapes pour installer tous cela:
 - Installer Ubuntu 18.04 for Windows  en suivant [les instructions ici](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
 - Après avoir installer la distribution, initialisé la en appelant Ubuntu1804.exe. Vous pouvez accèder à ubuntu1804.exe en appuyant sur la touche  <kbd>Windows</kbd> -> tapez `ubuntu1804.exe`.
Lors de l'initialisation vous allez entré votre nom d'utilisateur et mot de passe pour ubuntu.
 - Une fois l'initialisation complété installez les packets de dépendance avec la commande suivante: `sudo apt update && sudo apt upgrade && sudo apt install xfce4-terminal`
 - Ensuite, tapez la commande suivante `echo 'export DISPLAY=:0.0' >> ~/.bashrc`
 - Ensuite dans Windows, téléchargez et installez [VcXrv](https://sourceforge.net/projects/vcxsrv/). 
 - Créer le dossier `C:\robocup`
 - Ensuite, il faut créer un fichier `launch_windows_less.js` dans le dossier `C:\robocup`. Copier le code suivant dans ce fichier:
```
WScript.CreateObject("WScript.Shell").run('bash.exe -l -c "DISPLAY=:0.0 ' +  WScript.Arguments(0) + '"', 0, false);
```
 - Ensuite, télécharger [les shortcuts ici](https://github.com/RoboCupULaval/GettingStarted/raw/master/scripts.zip). Il faut extraire tous les raccourcies *sauf* `launch_VcXsrv` dans le dossier `C:\ProgramData\Microsoft\Windows\Start Menu\Programs`. 
 - Le fichier `launch_VcXsrv` doit être extrait dans le dossier `%USERPROFILE%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`.
 - Pour pouvoir utiliser une application linux, ne jamais oublier de lancer `launch_VcXsrv` en premier. Normalement, lorsque vous redémarrez il devrait être lancer automatiquement. Pour savoir si VcXsrv est en train de rouler, regarder si un 'X' est visible dans la barre en bas à droite.  

## Install l'IA
Si les précédentes étapes ont marché, vous devriez être capable d'ouvrir un terminal linux en appelant `launch_terminal`.  Maintenant, vous pouvez installer l'IA.
 - Ouvrez un terminal linux et installer Pycharm dans linux avec `cd ~ && wget -c https://download.jetbrains.com/python/pycharm-professional-2018.3.4.tar.gz && tar xvzf pycharm-professional-20*.tar.gz && mv pycharm-20* pycharm-professional`.
 - Il y a deux versions de Pycharm: Community Edition et Professional Edition. Vous pouvez utiliser l'un ou l'autre pour travailler sur l'IA. Si vous êtes étudiant, vous avez accès à la version professionnelle des logiciels de JetBrain. Pour y avoir accès inscrivez-vous [ici](https://www.jetbrains.com/shop/eform/students).
 - Vous pouvez maintenant lancer Pycharm avec le raccourcie `launch_pycharm_linux`.
 - Suivre [les instructions pour installer l'IA ici et sur comment configurer PyCharm](https://github.com/RoboCupULaval/StrategyAI).

## Explication sur les raccourcies:
 - `launch_terminal` -> lance un terminal linux
 - `launch_grsim` `launch_grsim_headless` -> lance le simulateur GrSim, `launch_grsim_headless` ne lance pas d'interface graphique, il est donc beaucoup plus rapide que `launch_grsim`
 - `launch_pycharm_linux` -> lance pycharm sous linux
