Ce wiki a pour but de présenter la communication entre les microcontrolleurs, il est surtout dédié au RS485

On étudie la communication complète pour un seul patch.
La chaîne de communication est la suivante : 
![chaineDeCom](https://github.com/user-attachments/assets/ebcd262e-452a-453d-9f1f-6874baebd83e)

Il y a donc en tout 3 microcontrôleurs à programmer :
1. Le STM32 du patch : Il récupère les données de tous les capteurs pour les envoyer en une seule trame
2. Le ESP32C6 du module de com : Il récupère toute la trame transmise pour l'envoyer à distance via le protocole ESP-NOW
3. Le ESP32C6 de la réception : Il récupère la trame transmise en ESP-NOW pour l'envoyer en UART vers le PC

Arborescence et explication des fichiers : 
* TRANSMISSION RS485 STM32 -> Regroupement des fichiers pour la programmation du STM32 du patch
* * envoi1Octet > Test
* * envoi3Octets
* * envoiData1Capteur
* * envoiData4Capteurs
* * envoiData5CapAcc
* * envoiData6CapAccGy
* * envoiData7CapAccGyBaro



On commence simplement avec la transmission d'un octet, par exemple le chiffre 5.




Voici la liste des capteurs avec la taille de leur données pour un seul patch : 
1. 4 capteurs de force uniaxial FX29 (1 capteur = 2 octets, donc 8 octets)
2. 1 IMU BMI323 (12 octets)
3. 1 Baromètre BMP384 (3 octets)
(Le magnétomètre n'est pas utilisé pour l'instant)