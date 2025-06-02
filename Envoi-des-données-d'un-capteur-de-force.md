## Transmission RS485 STM32 (voir envoiData1Capteur.ino)
Notre trame (frame) fait maintenant 4 octets et se compose de cette manière : 
* Octet 1 : Identifiant (ici 0x35)
* Octet 2 : Compteur `frameCounter` qui s'incrémente à chaque envoi, permet d'observer s'il y a des pertes de données
* Octet 3 : Octet de poids fort du capteur 1
* Octet 4 : Octet de poids faible du capteur 1

Attention : La ligne `uint8_t data_1[2], data_2[2], data_3[2], data_4[2];` prépare l'acquisition des données des 4 capteurs et non d'un seul, ici seul `data_1[2]` est exploité.

L'acquisition des données se fait avec la ligne `int bytesRead_1 = I2CRead_new(0x28, data_1, data_2, data_3, data_4, sizeof(data_1));
`.  
Toutes les données brutes, même les données futures, sont stockées dans une "sous-trame" `data`, c'est avant l'envoi que chaque octet de `data` est inséré dans `frame` à partir du compteur `frameCounter`
## Réception RS485 module de com (voir lectureData1Capteur)
Le principe reste le même, mais cette fois on vérifie qu'il y a au moins 4 octets disponibles à la lecture.
Pour afficher la valeur de la force sur 16 bits, on effectue ceci : 

![image](https://github.com/user-attachments/assets/009982c5-c204-4e13-9a71-f8641bd83854)

Cette méthode sera utilisée pour toutes les données futures qui sont établies sur 16 bits ou bien 32 bits.

## Résultats 
Sur le terminal de VSCode, on observe ceci : 

![image](https://github.com/user-attachments/assets/150eab84-97ba-46b0-b90f-12d354433ac8)

En appuyant sur le capteur avec le pouce : 

![image](https://github.com/user-attachments/assets/75a5c73f-ef93-4df2-b329-73bf132c29fa)

On arrive à observer la valeur renvoyée par le capteur de force. On voit également le compteur qui s'incrémente, il n'y a d'ailleurs apparemment pas de pertes de données pour l'instant.