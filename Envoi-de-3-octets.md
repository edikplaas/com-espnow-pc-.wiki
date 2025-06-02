## Transmission RS485 STM32 (voir envoi3Octets.ino)
On n'envoie plus ici un seul octet, mais une trame de 3 octets.
La trame est initialisée avec `uint8_t frame[3];`.
Étant donnée que nous avons l'embarras du choix pour les données envoyées, j'ai décidé de diviser la trame de cette manière : 
1. Octet 1 : Identifiant (Header), qui permet au module de com de recevoir la trame dans son bon format
2. Octet 2 : Donnée arbitraire
3. Octet 3 : Donnée arbitraire

L'identifiant choisi est `0xA5;`, il est affecté au premier octet de cette manière : `frame[0] = 0xA5;`
Un délai de 1ms est rajouté pour assurer une fréquence d'envoi régulière (1000Hz).
