## Transmission RS485 STM32 (voir envoiData7CapAccGyBaro.ino)
En plus des 4 capteurs de force et de l'IMU, on ajoute maintenant le baromètre. Il y a donc en plus 3 octets (La pression atmosphérique est calculée sur 3 octets).

-> La sous-trame `data` a une taille de 23 octets.

-> La trame `frame` a une taille de 26 octets.

L'acquisition de la pression atmosphérique se fait de cette manière : 

![image](https://github.com/user-attachments/assets/88337902-0fe1-496d-93ad-46aa9620cf94)

## Réception RS485 module de com (voir lectureData7CapAccGyBaro)

On vérifie maintenant qu'il y a au moins 26 octets disponibles à la lecture.


La récupération de la pression atmosphérique pour l'affichage se fait maintenant de cette manière : 

![image](https://github.com/user-attachments/assets/12a31c0b-b386-4105-bc4a-66df7237c130)

## Résultats 
Sur le terminal de VSCode, on observe ceci : 

![image](https://github.com/user-attachments/assets/21a60efd-d00d-402a-ae4d-33e7b35cdfda)

La valeur brute renvoyée par le baromètre est d'environ 7056896.
Après des tests avec un code qui fournit la pression calculée à partir de la valeur brute, 7056896 avec une température de 25°C correspond à environ 1060hPa selon le programme.
