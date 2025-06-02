## Transmission RS485 STM32 (voir envoiData6CapAccGy.ino)
En plus des 4 capteurs de force et des 3 accélérations, on ajoute maintenant la partie gyroscope de l'IMU. Il y a donc en plus 6 octets (2 octets pour chaque axe).

-> La sous-trame `data` a une taille de 20 octets.

-> La trame `frame` a une taille de 23 octets.

L'acquisition des valeurs gyroscopiques se fait de cette manière : 

![image](https://github.com/user-attachments/assets/ea492768-c59f-4619-b847-e7992cc53043)

## Réception RS485 module de com (voir lectureData6CapAccGy)

On vérifie maintenant qu'il y a au moins 17 octets disponibles à la lecture.

Attention : Précédemment, nous faisions des `Serial0.read()` consécutifs, cela rend le code moche et épais. On utilise maintenant `Serial.readBytes(rawData,21)` qui permet de lire N octets en une seule ligne. Ici rawData est un ensemble d'octets, sa taille est fixée à 21 (données des capteurs + compteur).

La vérification des identifiants se fait maintenant de cette manière : 

![image](https://github.com/user-attachments/assets/1dcc018a-4305-4466-a2f4-513e0f8ded12)

Cela facilitera l'implémentation des autres patchs.

Les données brutes sont maintenant stockées dans l'ensemble suivant : 

![image](https://github.com/user-attachments/assets/10b39138-9b09-43b4-8277-61650a96060b)

(Cela n'est que pour l'affichage, mais il sera supprimmé pour le code final)

La récupération des données pour l'affichage se fait maintenant de cette manière : 

![image](https://github.com/user-attachments/assets/706425f1-8ce7-4a4a-9b29-3086d3116254)

Il est important que ces valeurs gyroscopiques soient du type `int16_t` et non `uint16_t`.

## Résultats 
Sur le terminal de VSCode, on observe ceci : 

![image](https://github.com/user-attachments/assets/d4ff51e9-c3b8-43a3-a4c3-e699a7fcbee5)


