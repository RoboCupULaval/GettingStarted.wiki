Pour les nouveaux membres du projet, cet article explique les éléments à installer et déployer afin d'avoir en main un environnement de travail minimal.

Le tutoriel va surtout montrer la démarche d'installation pour un utilisateur Windows ou Linux qui souhaite utiliser Pycharm.

# Dépendances du projet

Le projet est écrit en 🐍 Python 3.5+. La distribution [Anaconda](https://www.continuum.io/downloads) est suggérée.

L'environnement de développement utilisé par la majorité des programmeurs de l'équipe est [PyCharm](https://www.jetbrains.com/pycharm/download/#section=linux). 

Git est utilisé pour le versionnement du code source. Les interfaces graphiques font un excellent travail, cependant la documentation réfère aux commandes directement.

GrSim est actuellement le simulateur du projet. 

# Si vous êtes sous Windows [aller ici](https://github.com/RoboCupULaval/GettingStarted/wiki/Installer-l'ia-sur-Windows-avec-WSL)
# Les étapes suivante du tutoriel sont obsolète, suiver [la nouvelle version ici](https://github.com/RoboCupULaval/StrategyAI)










# Démarche d'installation
- Si vous êtes sous Windows, [téléchargez](https://git-scm.com/download/win) et installez Git for Windows.
- Si vous êtes sous Linux, ouvrez un terminal et installez les paquets avec la commande suivante suivant:
```shell
sudo apt-get install git python-virtualenv
```
- Il y a deux versions de Pycharm: Community Edition et Professional Edition. Vous pouvez utiliser l'un ou l'autre pour travailler sur l'IA. Si vous êtes étudiant, vous avez accès à la version professionnelle des logiciels de JetBrain. Pour y avoir accès inscrivez-vous [ici](https://www.jetbrains.com/shop/eform/students). 
- Vous pouvez télécharger [Pycharm ici](https://www.jetbrains.com/pycharm/download/). Procédez à l'installation du logiciel.
- Ouvrez Pycharm et cliquez sur _Check out from Version Control_ -> GIT
![](https://raw.githubusercontent.com/RoboCupULaval/GettingStarted/master/img/pycharm_menu.png)
- Entrez `https://github.com/RoboCupULaval/StrategyIA` dans le champs _Git Repository URL_. Notez bien le _Parent Directory_ , vos projets Pycharm seront copiés dans ce dossier. Sous Linux la location est `/home/USERNAME/PycharmProjects`, sous Windows `C:\Users\USERNAME\Documents\PycharmProjects`.
- File -> Close Project . Répétez les deux précédentes étapes, mais avec `https://github.com/RoboCupULaval/UI-Debug` comme  _Git Repository URL_. Vous devriez avoir maintenant deux projets Pycharm: StrategyIA et UIDebug.
- Sous Linux, il est conseillé de créer un environnement virtuel python. Dans Pycharm allez dans *File->Settings->Project StrategyIA->Project Interpreter*. Ensuite, cliquez sur l'icone d'engrenage->Create VirtualEnv, donnez un nom à votre VirtualEnv et choisissez comme Base interpreter Python 3.5+. Répétez cette étape pour **StrategyIA ET UI-Debug**.
![](https://raw.githubusercontent.com/RoboCupULaval/GettingStarted/master/img/virutal_env.png)

- Sous Linux, ouvrez un terminal. Entrez les commandes suivantes:
```
source ~/NOM_DE_VOTRE_ENVIRONNEMENT_VIRTUEL/bin/activate
cd ~/PycharmProjects/StrategyIA
pip install -r requirements.txt
cd ../UI-Debug
pip install -r requirements.txt
```
- Sous Windows, ouvrez Git Bash. Entrez les commandes suivantes:
```
cd PycharmProjects/StrategyIA
pip install -r requirements.txt
cd ../UI-Debug
pip install -r requirements.txt
```
- Sous Windows, une version précompilé de GrSim [est disponible](https://github.com/roboime/grSim/downloads). 
- Sous Linux, suivez la démarche présenté ici pour installer [GrSim(Legacy)](https://github.com/RoboCupULaval/grSim/blob/master/INSTALL.md) ou [GrSim(Nouveau)](https://github.com/RoboCup-SSL/grSim/blob/master/INSTALL.md).
- Ouvrez Grsim et changez le port de vision pour 10227.

- Pour exécuter l'IA, il faut rajouté des run configurations. Vous devriez avoir besoin de deux runs configurations: un pour la simulation et une pour la vraie vie.
  - **StrategyIA sim blue**
    - script: `StrategyIA/main.py`
    - paramètres: `config/sim.cfg`
  - **StrategyIA real yellow**
    - script: `StrategyIA/main.py`
    - paramètres: `config/real.cfg`
- Même chose pour UIdebug:
  - **Uidebug sim blue**
    - script: `UIdebug/main.py`
    - paramètres: `../StrategyIA/config/field/sim.cfg blue`
  - **Uidebug real yellow**
    - script: `UIdebug/main.py`
    - paramètres: `../StrategyIA/config/field/ulaval_field.cfg yellow`


# Organisation des dépôts

Le projet utilise ces dépôts:

* StrategyIA: Intelligence artificiel
* UI-Debug: Interface graphique pour commander l'IA
* grSim: Simulateur

# Étape pour lancer l'IA une première fois

- Lancer GrSim
- Lancer main.py dans le dépôt UI-Debug: ceci ouvrira l'interface de débogage graphique
- Lancer main.py de StrategyIA

## Vérification
Si tout a fonctionné, le simulateur devrait être lancé, l'interface de débogage devrait afficher les robots et l'IA devrait envoyer des logs à l'interface de débogage.
Pour valider:

- Vérifier si GrSim log des erreurs dans son interface (en bas, message en rouge)
- Vérifier si le UI-Debug reçoit bien les frames de vision de la part de GrSim: les robots devraient apparaitre et si un robot est déplacé dans GrSim (clic droit, _locate current robot here_) il devrait être déplacé dans le UI-Debug
- Vérifier si le UI-Debug reçoit des ticks de l'IA (outil -> loggeur)

## Tests plus avancés

Si tout fonctionne, ouvrir l'interface pour manipuler les *Tactique*: outil -> Contrôleur de Stratégie
Changer à l'onglet *Tactique*.
Les tactiques:

- Get Ball
- Go To Position