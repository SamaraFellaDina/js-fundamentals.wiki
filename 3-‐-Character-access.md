Je kan specifieke characters aanspreken in een `string`, door gebruik te maken van de `square brackets syntax []`. Je moet de `index` van het element kunnen aangeven welk character hij moet aanspreken.

```js
const language = "JavaScript";

language[0]; //first character
language[1]; //second character
language[2]; //third character
```
Dit kan je overgens ook makkelijk controleren met een `console.log`.
```js
console.log(language[1]);
```
# Combineren met `.length`
Je kan er ook een formule van maken. Hieronder een voorbeeld:
```js
const language = "JavaScript";

language[ language.length - 2 ]; // "p" because it's the second to last character from "JavaScript"
```

## Het `.at(index)` element
Recent is er een neiuwe manier om een character te kunnen lezen. Hieronder een voorbeeld:
```js
const language = "JavaScript";
language.at(0); // "J"
language.at(1); // "a"
language.at(-1); // "t"
language.at(-2); // "p"
```

# Samengevat
* Met `Square brackets [index]` Kan je specifieke elementen aanspreken in een `string`. 
* De `index` begint bij `0`, dus als je het eerste element wilt aanspreken begint het bij 0. 
* Je kan de length combineren met de string om zo een andere character te krijgen
* de `.at()` methode zorgt ervoor dat je characters makkelijk kan aanspreken (kan zowel negatief als positief gebruikt worden).

# Oefening
Na het oefenen kwam dit naar voren
```js 
function getFirstCharacter(Amsterdam) {
    return Amsterdam[0]

}
// Brengt de 'A' terug
```

```js 
function getLastCharacter(Sam) {
    return Sam.at(-1)

}
// Brengt de 'm' terug

```