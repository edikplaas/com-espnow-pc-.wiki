Pour commencer, on étudie la communication complète pour un seul patch
La chaîne de communication est la suivante : 
![chaineDeCom](https://github.com/user-attachments/assets/ebcd262e-452a-453d-9f1f-6874baebd83e)
Il y a donc en tout 3 microcontrôleurs à programmer :
1. Le STM32 du patch : Il récupère les données de tous les capteurs pour les envoyer en une seule trame
2. Le ESP32C6 du module de com : Il récupère toute la trame transmise pour l'envoyer à distance via le protocole ESP-NOW
3. Le ESP32C6 de la réception : Il récupère la trame transmise en ESP-NOW pour l'envoyer en UART vers le PC
