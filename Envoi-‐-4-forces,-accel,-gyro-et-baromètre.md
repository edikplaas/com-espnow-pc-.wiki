## Transmission RS485 STM32 (voir envoiData7CapAccGyBaro.ino)
En plus des 4 capteurs de force et de l'IMU, on ajoute maintenant le baromètre. Il y a donc en plus 3 octets (La pression atmosphérique est calculée sur 3 octets).

-> La sous-trame `data` a une taille de 23 octets.

-> La trame `frame` a une taille de 26 octets.

L'acquisition de la pression atmosphérique se fait de cette manière : 

![image](https://github.com/user-attachments/assets/f88f42f2-222d-4e1d-affb-2d3a5aa4d2a5)

## Réception RS485 module de com (voir lectureData7CapAccGyBaro)

On vérifie maintenant qu'il y a au moins 26 octets disponibles à la lecture.


La récupération de la pression atmosphérique pour l'affichage se fait maintenant de cette manière : 

![image](https://github.com/user-attachments/assets/12a31c0b-b386-4105-bc4a-66df7237c130)

## Résultats 
Sur le terminal de VSCode, avec le patch posé sur le sol on observe ceci : 

![image](https://github.com/user-attachments/assets/315a1701-8cd5-4507-860b-2176d81cacf9)

La valeur brute renvoyée par le baromètre en environ 49500.

