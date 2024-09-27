#Projet Klavier
## Projet
### Concept
Un clavier est plutôt contraignant au niveau des possibilités d’utilisations (niveau posture)./
Pour répondre à ce problème, notre application qui permet de transformer le téléphone/tablette en clavier connecté Bluetooth à l’aide d’un microcontrôleur.

### Fonctionnalités
* Utilisation d'un microcontrôleur 
* Clavier avec auto complétion et correction
* Color picker
* Macro

### Etat de l'art
Il y a beaucoup d'applications sur le Playstore, celle que j'ai retenues sont : 
* Bluetooth Keyboard and mouse (fonctionnalités basiques gratuites), connecte directement la tablette à l’ordinateur en Bluetooth 
* Remote mouse (nécessite une application sur l’ordinateur)
* Clavier bluetooth VB (manque de personnalisation sur le clavier)

La plupart des applications connecte l'appareil en Bluetooth à la cible en tant que tablette ou téléphone, cela pourrait ne pas fonctionner avec des consoles et rend parfois les connexions capricieuses, c'est là où intervient l'ensemble microcontrôleur/appareil tactile qui fait passer le mobile pour un clavier aux yeux de la cible.

### Public cible
Voici les différents publics ciblés : 
* Journalistes
* Individus qui effectuent beaucoup de réunions
* Gamers

### Flux d'utilisation
Ci-dessous un aperçu de notre flux d'utilisation idéal : 
![diagrammes drawio](https://github.com/user-attachments/assets/76995f53-6aee-4aa7-8c0a-7e63757ac4e4)

### Croquis de l'application
Voici les croquis que nous avons réalisé :
#### Croquis de la page du clavier
| Croquis Style 1  | Croquis Style 2 | Croquis Style 1 Horizontal|
| :---------------: | :---------------:|:---------------:|
|![c_clavier1](https://github.com/user-attachments/assets/c8a038cf-157b-4a4b-996c-d62d6de22644)|![c_clavier2](https://github.com/user-attachments/assets/ee53fcac-c4ae-46af-bce1-f43187bd77e0)|![c_clavierh](https://github.com/user-attachments/assets/4f3a2c2a-a09a-4257-a64a-cb97e894b619)|
#### Croquis de la page des paramètres
| Croquis Style 1  | Croquis Style 2 |
| :---------------: | :---------------:|
|![c_param1](https://github.com/user-attachments/assets/ce39b2fa-ec37-4d5e-a6d4-07d0321af91e)|![c_param2](https://github.com/user-attachments/assets/c23d8d82-efba-4b7d-910b-f8f633b459b6)|
### Fil de fer de l'application
Pour finir voici le fil de fer de notre application :
#### Ecran d'accueil
| Ecran d'accueil si pas de microcontrôleur  | Ecran d'accueil si pas de bluetooth | Ecran d'accueil Clavier|
| :---------------: | :---------------:|:---------------:|
| ![mc](https://github.com/user-attachments/assets/228f86e0-c393-4318-a125-fddca00de376)  |  ![bluetooth](https://github.com/user-attachments/assets/4573d44b-4005-43d2-b0ec-064587e9251d) |![clavier](https://github.com/user-attachments/assets/8acbf6ae-9284-43eb-9e49-9d8c3ae81249)|

#### Ecran d'ajout de macro
![macro](https://github.com/user-attachments/assets/2b0053f8-d6bb-4fbd-aba4-11a74a12ba9d)
#### Ecran de paramètres
![param](https://github.com/user-attachments/assets/07c37693-1bcd-4202-be08-c89d890af546)
