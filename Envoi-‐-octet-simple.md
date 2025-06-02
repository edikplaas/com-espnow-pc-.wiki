## Transmission RS485 STM32 (voir envoi1Octet.ino)
On commence simplement avec la transmission d'un seul octet, par exemple le chiffre 5.
Le "loop" se présente de cette manière : 

![image](https://github.com/user-attachments/assets/59d36968-fe13-4e54-8425-041e3685f4bc)

La première ligne `LL_GPIO_SetOutputPin(GPIOB,LL_GPIO_PIN_3);` et la dernière ligne `LL_GPIO_ResetOutputPin(GPIOB,LL_GPIO_PIN_3);` servent à permuter le mode de fonctionnement du convertisseur UART / RS485, pour qu'il reçoive les données en UART pour juste après les envoyer en RS485.
Pour envoyer un octet depuis le STM32, il suffit d'effectuer `Serial.write(5);` suivi d'un `Serial.flush();`.
Si une trame (>1 octet) est envoyée, il est nécessaire de préciser dans le `Serial.write(5)` la taille de la trame.

## Réception RS485 module de com (voir lecture1Octet)
Le code se présente de cette manière :
![image](https://github.com/user-attachments/assets/501a0548-c6f4-4143-ac81-63e031eb14ea)

On utilise l'interface `Serial` pour afficher des éléments à l'écran pour vérifier si on reçoit bien les données.
Cependant l'interface `Serial0` est utilisée pour exploiter les broches RX/TX de l'ESP32C6. La lecture se fait donc sur `Serial0`.
Avant d'effectuer une lecture, on vérifie avec `Serial0.available()>0` qu'il y a bien au moins un octet disponible à la lecture.
On lit simplement l'octet avec `Serial0.read();` pour après l'afficher avec `Serial.print`.

## Vérification à l'oscilloscope
En se branchant à la pin RX de l'ESP32C6, j'obtiens la trame suivante : 

![image](https://github.com/user-attachments/assets/d733ceea-27cd-4e57-ac49-d22e0de2599b)

On lit le nombre binaire `0000 0101` soit 5 en décimal (pas de bit de parité), ainsi la trame arrive jusqu'à l'interface série de l'ESP32C6.
Après avoir eu un problème où je n'arrivais pas à recevoir de données, ce test a permis de me faire réaliser que c'est un problème de code et non électronique, car la trame arrive bien jusqu'à l'ESP32C6. En changeant l'interface série utilisée, j'ai découvert qu'il faut utiliser l'interface `Serial0`.

## Résultats 
Sur le terminal de VSCode, on observe ceci : 

![image](https://github.com/user-attachments/assets/887a9118-a3f2-4104-96f0-623d67fabfed)

On reçoit bien la donnée envoyée.