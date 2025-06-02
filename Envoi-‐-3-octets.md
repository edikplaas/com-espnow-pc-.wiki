## Transmission RS485 STM32 (voir envoi3Octets.ino)
On n'envoie plus ici un seul octet, mais une trame de 3 octets.
La trame est initialisée avec `uint8_t frame[3];`.
Étant donné que nous avons l'embarras du choix pour les données envoyées, j'ai décidé de diviser la trame de cette manière : 
1. Octet 1 : Identifiant (Header), qui permet au module de com de recevoir la trame dans son bon format
2. Octet 2 : Donnée arbitraire
3. Octet 3 : Donnée arbitraire

L'identifiant choisi est `0x35;`, il est affecté au premier octet de cette manière : 

![image](https://github.com/user-attachments/assets/1008462f-9a16-4c5a-917b-12b931f84e75)

Un délai de 1 ms est rajouté pour assurer une fréquence d'envoi régulière et rapide (1000 Hz).

## Réception RS485 module de com (voir lecture3Octets)
Le code de réception se présente maintenant de cette manière : 

![image](https://github.com/user-attachments/assets/2b9c48e5-ef91-4549-9677-8b047bd9ce9f)

On vérifie qu'il y a au moins 3 octets disponibles à la lecture. On lit l'identifiant, ou l'en-tête de la trame avec `byte header = Serial0.read();`. Si ce "header" correspond au header d'envoi, alors c'est la bonne trame et on lit les 2 octets suivants.

## Résultats 
Sur le terminal de VSCode, on observe ceci : 

![image](https://github.com/user-attachments/assets/a37c018e-713d-492b-8084-fffe84c119c2)

On reçoit donc bien les données envoyées avec le bon identifiant.