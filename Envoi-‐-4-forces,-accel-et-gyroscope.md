## Transmission RS485 STM32 (voir envoiData6CapAccGy.ino)
En plus des 4 capteurs de force et des 3 accélérations, on ajoute maintenant la partie gyroscope de l'IMU. Il y a donc en plus 6 octets (2 octets pour chaque axe)
-> La sous-trame `data` a une taille de 20 octets
-> La trame `frame` a une taille de 23 octets

L'acquisition des valeurs gyroscopiques se fait de cette manière : 

![image](https://github.com/user-attachments/assets/ea492768-c59f-4619-b847-e7992cc53043)

## Réception RS485 module de com (voir lectureData6CapAccGy)

On vérifie maintenant qu'il y a au moins 17 octets disponibles à la lecture.

La récupération des valeurs gyroscopiques se fait de cette manière : 



Il est important que ces valeurs gyroscopiques soient du type `int16_t` et non `uint16_t`.

## Résultats 
Sur le terminal de VSCode, on observe ceci : 


