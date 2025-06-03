## Transmission RS485 STM32 (voir envoiData4Capteurs.ino)
Il y a une modification : Il y a maintenant 2 octets pour identifier une trame, comme ça il est plus difficile d'avoir par hasard une valeur qui est égale à l'identifiant. Le troisième octet est le compteur.
Ainsi, chaque patch (en tout 8) aura sa "clé" qui sera une paire de 2 octets précis. Cette clé pourra dans le future de savoir de quel patch provient une trame.

Pour cet exemple, le premier identifiant vaut 0x35 et le deuxième vaut 0x40.

Cette fois, on envoie les données des 4 capteurs de forces : il y a donc en tout 3 + 2*4 = 11 octets à envoyer.

-> La sous-trame `data` a une taille de 8 octets

-> La trame `frame` a une taille de 11 octets

L'acquisition des données reste la même.

Attention : Dans le bout de code qui permet d'affecter la sous trame `data` à `frame`, il est nécessaire de bien fixer l'indice maximum dans la boucle FOR. 

![image](https://github.com/user-attachments/assets/28bb9a56-8f06-485c-9521-e64199700d10)

Ici la trame `data` fait 8 octets, donc l'indice maximum EXCLU est 8.

## Réception RS485 module de com (voir lectureData4Capteurs)
On vérifie maintenant qu'il y a au moins 11 octets disponibles à la lecture.

Pour vérifier si la clé de la trame est correcte, il y a 2 méthodes : 
1. Lire un seul octet, si cet octet a la même valeur que le premier identifiant, alors on lit le deuxième octet, et si celui-ci a la même valeur que le deuxième identifiant, alors on lit le reste des octets.
2. Lire 2 octets d'un coup, si cette paire d'octets est la même que la paire d'identifiants, alors on lit le reste des octets.
Pour cet exemple j'ai utilisé la première méthode, mais pour le code final c'est la deuxième méthode que j'ai utilisé :

![image](https://github.com/user-attachments/assets/4e8901da-911f-4ee4-867d-5160932dba61)


## Résultats 
Sur le terminal de VSCode, on observe ceci : 

![image](https://github.com/user-attachments/assets/59208631-b566-49d4-8057-a156836f1223)

Après un appui sur le troisième capteur : 

![image](https://github.com/user-attachments/assets/e0b7f070-40c0-481a-89dc-28e3cdfada75)

On observe donc bien les valeurs des 4 capteurs de force, le compteur montre également qu'il n'y a pas de pertes.
