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

#### Procédure : 
On sélectionne un encodage (par défaut, ISO 5426, c'est l'encodage utilisé par Electre, GAM, ADAV, etc...). Les notices proposée par les Lisières sont en revanche en UTF-8.

On importe ensuite un fichier unimarc depuis l'ordinateur et on valide.

#### Traitements effectués
Une fois le fichier importé :
- on extrait l'EAN (073$a),
- on lance une requête sur cet EAN via le service SRU de la BnF,
- si la BnF renvoie une ou plusieurs notices, on récupère la première d'entre elles, avec les transformations suivantes :
    - on déplace le FRBNF (001) en 035$a,
    - on déplace l'indifiant ark (003) en 033$a,
    - si la notice du fichier d'import comporte un résumé (330$a), on supprime l'éventuel résumé BnF et le remplace par celui de la notice d'import.
- si la BnF ne renvoie pas de notice, on conserve la notice du fichier d'import.


### par liste d'identifiants
