# Installer UBeat localement

## Installer les dépendances

### Installer Git
Suivre le guide d'installation de Git pour votre poste de travail :
* [Windows](http://www.git-scm.com/book/en/Getting-Started-Installing-Git#Installing-on-Windows)
* [Mac](http://www.git-scm.com/book/en/Getting-Started-Installing-Git#Installing-on-Mac)
* [Linux](http://www.git-scm.com/book/en/Getting-Started-Installing-Git#Installing-on-Linux)

### Télécharger le code source
Créer un dossier sur votre machine pour conserver le code (Ex: `C:\Users\wfortin\GLO3102\UBeat`)
Ouvrir un terminal et se déplacer dans ce dossier:
```
cd C:\Users\wfortin\GLO3102\UBeat
```
Cloner le répertoire UBeat
```
git clone https://github.com/GLO3102/UBeat.git
```

### Installer MongoDB
Suivre le guide d'installation officiel pour votre poste de travail :
* [Windows](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/)
* [Mac](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/)
* [Linux](http://docs.mongodb.org/manual/administration/install-on-linux/)


### Installer Node JS
* Windows : https://nodejs.org/en/download/
* Mac : https://nodejs.org/en/download/
* Ubuntu 14.04 (pour autre version linux : [Documentation Node Linux](https://github.com/nodejs/node/wiki))
```
sudo apt-get update
sudo apt-get install nodejs
sudo apt-get install npm
```

Vérifier que Node est installé avec la commande:
```
node -v
```
Vérifier que Node est installé avec la commande:
```
npm -v
```

### Installer les librairies Node
Lancer la commande:
```
npm install
```
Ensuite installer globalement `gulp`, notre outil de compilation:
```
npm install -g gulp
```
## Lancer l'application

### Lancer la base de donnée mongo:
Exécuter la commande suivante:

* Windows:
```
C:\Program Files\MongoDB\Server\XX\bin\mongod.exe (assurez-vous d'avoir créé un dossier C:\data\db avant)
```
Mac:
```
mongod
```
Ubuntu:
```
sudo service mongod start
```

### Compiler et lancer UBeat
Exécuter la commande suivante:
```
gulp
```

### Vérifier que UBeat marche

Ouvrez votre navigateur à `http://localhost:3000/login` et vous devriez voir un interface de login. 