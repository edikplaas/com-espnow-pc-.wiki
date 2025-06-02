Ce wiki a pour but de présenter la communication entre les microcontrolleurs, il est surtout dédié au RS485

# Étude de la communication complète pour un seul patch
La chaîne de communication est la suivante : 
![image](https://github.com/user-attachments/assets/a01998c3-16b6-47db-9119-0d26fa6ea18b)

# Il y a 3 microcontrôleurs à programmer :
1. Le STM32 du patch : Il récupère les données de tous les capteurs pour les envoyer en une seule trame
2. Le ESP32C6 du module de com : Il récupère toute la trame transmise pour l'envoyer à distance via le protocole ESP-NOW
3. Le ESP32C6 de la réception : Il récupère la trame transmise en ESP-NOW pour l'envoyer en UART vers le PC

# Arborescence et explication des fichiers
* TRANSMISSION RS485 STM32 -> Regroupement des fichiers pour la programmation du STM32 du patch
* * envoi1Octet -> Code pour l'envoi RS485 d'un octet simple
* * envoi3Octets -> Code pour l'envoi RS485 de 3 octets
* * envoiData1Capteur -> Code pour l'envoi RS485 des données d'un capteur de force
* * envoiData4Capteurs -> Code pour l'envoi RS485 des données des 4 capteurs de force
* * envoiData5CapAcc -> Code pour l'envoi RS485 des données 4 capteurs de force + l'accéléromètre
* * envoiData6CapAccGy -> Code pour l'envoi RS485 des données 4 capteurs de force + l'accéléromètre + gyroscope
* * envoiData7CapAccGyBaro -> Code "final" pour l'envoi RS485 des données 4 capteurs de force + l'accéléromètre + gyroscope + baromètre
* LECTURE RS485 MODULE COM -> Regroupement des fichiers pour la programmation de l'ESP32C6 du module de com
* * lecture1Octet -> Code pour la réception RS485 d'un octet simple
* * lecture3Octets -> Code pour la réception RS485 de 3 octets
* * lectureData1Capteur -> Code pour la réception RS485 des données d'un capteur de force
* * lectureData4Capteurs -> Code pour la réception RS485 des données des 4 capteurs de force
* * lectureData5CapAcc -> Code pour la réception RS485 des données 4 capteurs de force + l'accéléromètre
* * lectureData6CapAccGy -> Code pour la réception RS485 des données 4 capteurs de force + l'accéléromètre + gyroscope
* * lectureData7CapAccGyBaro -> Code pour la réception RS485 des données 4 capteurs de force + l'accéléromètre + gyroscope + baromètre

# Liste des capteurs avec la taille de leur données pour un seul patch 
1. 4 capteurs de force uniaxial FX29 (1 capteur = 2 octets, donc 8 octets)
2. 1 IMU BMI323 (Accéléromètre = 6 octets et gyroscope = 6 octets, donc 12 octets)
3. 1 Baromètre BMP384 (3 octets)

(Le magnétomètre n'est pas utilisé pour l'instant)

# Comment débugguer sur la carte électronique
A l'aide d'un oscilloscope, on peut vérifier les trames d'envoi RS485 et également UART.
On peut se brancher sur ses broches : 

![image](https://github.com/user-attachments/assets/b09b0a4c-25a7-4559-8cb6-9b52cad55c01)

Mais également celles-là :

![image](https://github.com/user-attachments/assets/ef504d6c-47d3-4cca-8499-15145dcf019f)

Précision : Le signal B n'est que le signal A mais inversé

# 1. Envoi d'un octet simple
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

