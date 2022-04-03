## Tasca 3
Crear els links entre pàgines ha estat el mateix que vaig fer a la pràctica anterior. Ja tenia el "loadpage" definit i simplement l'he utilitzat.

## Tasca 4
Per fer la tasca 3, al principi he trobat moltíssims problemes, ja que quasi qualsevol canvi que feia em trencava el joc o la pàgina d'opcions. El principal problema era que intentava utilitzar exports.
Finalment el que ha funcionat ha estat simplement crear una funció externa que agafés els valors de dificultat i nº de cartes.
D'aquesta forma ha funcionat tot perfectament i sense cap mena de problema.

## Tasca 5
Per controlar els nivells de dificultat, a la part de la puntuació l'únic que he hagut de fer ha estat canviar el handler de la puntuació per una sèrie de if-else if.
Per altra banda, fer que les cartes es mostréssin durant x temps quan comença el joc ha estat més complicat. He hagut de crear un mètode anomenat "hide" i canviar el for que creava l'array de cartes per fer que les mostrés aixecades.
Després, amb el setTimeout i una sèrie de if-else if he cridat la funció hide.

## Conclusió
En conclusió, la pràctica semblava molt més complicada del que al final ha estat. Moltes coses tenien una solució molt lògica, però complicada d'arribar si no tens prou coneixement.
Trobo que ha estat interessant per aprendre a moure's per scripts amb Vue amb més soltura.