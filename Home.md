# Le havenet
Le havenet est une petite application de récupération de notices BnF.
En entrée, deux possibilités sont offertes : 
- fichier de notices unimarc, au format unimarc, codé en ISO 2709, encodé en ISO 5426 ou UTF-8,
- liste d'identifiants (EAN, ark, ...)
En sortie, on récupère un fichier unimarc. ISO 2709 encodé en UTF-8.

Attention, l'outil est basé sur le service SRU de la BnF, encore en version bêta.

## Etape 1 : importer des données
### par fichier unimarc
#### Principe : 
On importe un fichier unimarc (par exemple un fichier Electre), l'outil remplace les notices du fichier par les notices BnF quand il le peut, conserve la notice initiale quand il ne trouve pas de correspondance.

### Procédure : 
On sélectionne un encodage (par défaut, ISO 5426, c'est l'encodage utilisé par Electre, GAM, ADAV, etc...). Les notices proposée par les Lisières sont en revanche en UTF-8.

On importe ensuite un fichier unimarc depuis l'ordinateur et on valide.

### Traitements effectuées
 


### par liste d'identifiants
