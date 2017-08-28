# Bienvenue sur le Wiki ardu_raspW/MrtDuino!
Le but de ce code est remplacer l'IDE Arduino et MBlock pour la programmation des cartes Arduino.
Le plus gros du travail est réalisé dans des fichiers BAT.

**ATTENTION LES SCRIPTS DOIVENT ETRE LANCES DEPUIS LE REPERTOIRE RACINE [QUI CONTIENT LE FICHIER MrtDUINO1.exe]**

**bat\makeCore.bat**

Ce script parcourt la librairie au coeur d'Arduino et la compile puis elle ajoute les librairies courants comme Wire et sofwareSerial. Au passage, il compile la librairie TechnoServices et lie le tout dans une librairie.
Ce travail est le plus long (~ 1 minute !) et le plus fastidieux. Si les librairies ne sont pas modifées, ce code n'a pas vocation à être recompilé.

**bat\compilHEX.bat**

prend le fichier ino\default.ino et le compile en HEX (~ 6 sec.)

**bat\uploadHEX.bat [PORTCOM]**

transfère le fichier dans l'arduino (~ 6 sec.)

A priori on gagne en efficacité et en rapidité. 10 secondes de compilation pour un projet moyen et 5s de flashage de la carte. 

MrT
Technologiquement vôtre.
