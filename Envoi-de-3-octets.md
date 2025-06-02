## Transmission RS485 STM32 (voir envoi3Octets.ino)
On n'envoie plus ici un seul octet, mais une trame de 3 octets.
La trame est initialisée avec `uint8_t frame[3];`.
Étant donné que nous avons l'embarras du choix pour les données envoyées, j'ai décidé de diviser la trame de cette manière : 
1. Octet 1 : Identifiant (Header), qui permet au module de com de recevoir la trame dans son bon format
2. Octet 2 : Donnée arbitraire
3. Octet 3 : Donnée arbitraire

L'identifiant choisi est `0xA5;`, il est affecté au premier octet de cette manière : 

![image](https://github.com/user-attachments/assets/6fb8ffe0-0800-4315-97e2-db7bbddf23ef)

Un délai de 1 ms est rajouté pour assurer une fréquence d'envoi régulière et rapide (1000 Hz).

## Réception RS485 module de com (voir lecture3Octets)
Le code de réception se présente maintenant de cette manière : 

![image](https://github.com/user-attachments/assets/93a8b246-a08f-4371-a646-0aec9a2d974c)

On vérifie qu'il y a au moins 3 octets disponibles à la lecture. On lit l'identifiant, ou l'en-tête de la trame avec `byte header = Serial0.read();`. Si ce "header" correspond au header d'envoi, alors c'est la bonne trame et on lit les 2 octets suivants.