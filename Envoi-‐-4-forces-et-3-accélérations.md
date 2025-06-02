## Transmission RS485 STM32 (voir envoiData5CapAcc.ino)
En plus des 4 capteurs de force, on ajoute maintenant la partie accéléromètre de l'IMU. Il y a donc en plus 6 octets (2 octets pour chaque accélération)
-> La sous-trame `data` a une taille de 14 octets
-> La trame `frame` a une taille de 17 octets

L'acquisition des accélérations brutes se fait de cette manière : 

![image](https://github.com/user-attachments/assets/69405ea6-ba8a-4cde-aab8-c6b3d9ab9651)

Rappel : Dans le `Serial.write(frame);` à l'envoi, il devrait y avoir écrit 17 après frame : 

![image](https://github.com/user-attachments/assets/0b31c789-6b4d-4350-956d-7a472916834d)

## Réception RS485 module de com (voir lectureData5CapAcc)

On vérifie maintenant qu'il y a au moins 17 octets disponibles à la lecture.

La récupération des vraies valeurs des accélérations se fait de cette manière : 

![image](https://github.com/user-attachments/assets/18f57fb1-8a30-4895-bad3-e1145b3407ad)

Il est important que ces accélérations soient du type `int16_t` et non `uint16_t`.

## Résultats 
Sur le terminal de VSCode, avec le circuit posé à plat sur la table, on observe ceci : 

![image](https://github.com/user-attachments/assets/3e7cdafb-dcf3-46a8-9410-fe44696c994b)

Les valeurs des accélérations sont logiques, avec l'IMU posé à plat, on devrait avoir AccelX = 0, AccelY = 0, AccelZ = 4096 (environ)

![image](https://github.com/user-attachments/assets/a439e634-46d6-4196-b86e-11ed981f1b11)

Avec le circuit posé "à l'envers" à plat sur la table : 

![image](https://github.com/user-attachments/assets/189a8543-40ac-4960-aea3-e4be9374eb73)

Nous avons bien environ -4096 sur l'accélération Z et environ 0 sur les autres.

On observe donc bien les valeurs des 4 capteurs de force, le compteur montre également qu'il n'y a pas de pertes.
