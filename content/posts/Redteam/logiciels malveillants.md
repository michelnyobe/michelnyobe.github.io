# structure de fichier PE
### DOS header
La plupart de ses membres ne sont plus utilisés, mais les deux plus importants sont :

e_magie
Il s'agit du premier membre, un mot de 2 octets. Sa valeur est toujours 4D 5A , soit MZ en ASCII. C'est simplement une signature marquant le début du PE

e_lfanew
Il s'agit du dernier membre, de type LONG (4 octets). Il contient un décalage par rapport à la signature PE au début des en-têtes NT. 