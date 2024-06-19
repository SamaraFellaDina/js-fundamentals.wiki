# Getallen
Voor grotere getallen worden er ookwel `separators` gebruikt. Die laten zien dat de nummer die groter zijn er overzichtelijker uitzien.

```js
 const bigNumber = 1000000; // Is eigenlijk niet overzichtelijk
```
Dus, wordt het zo gebruikt:
```js
 const bigNumber = 1_000_000; // staat ook wel voor 1 miljoen
```

## `toString()`

Dit is een command die van het nummer een string maakt om het in verschillende momenten goed te kunnen gebruiken. 
```js
let answer = 42;
answer.toString(); //"42"
```

## wat is `NaN`?
NaN staat ookwel voor: ***Not a Number***. 
Dit is om zelf te noteren en aan te geven dat dit nummer een andere functie heeft en waarschijnlijk een `.toString()` moet gebruiken. 

### Oefening

```js
function convertNumberToString(number) {
 return number.toString();
}
```
Hier zorg je ervoor dat het nummer wat is aangegeven als een `string` terugkomt. 
