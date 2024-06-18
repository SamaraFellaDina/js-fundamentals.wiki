# Wat zijn `template strings`?
Wanneer je een string wilt maken, gebruik je`""`, maar ze ondersteunen geen `interpolation`. Waarbij je dus andere waardes invoegd in de string voor verschillende redenen. 

Een `template string` kan dit wel 

```js
`This is a template string`
```
Hierbij word er gebruik gemaakt van een ```. 

## `Interpolation`
Een `template string` ondersteund `interpolation` waarbij waardes kunnen worden ingevoegd in andere strings. 
```js
let language = "JavaScript";
`I am learning ${language}`; //"I am learning JavaScript";
```

## Oefeningen
### Eerste oefening
```js
function sayHello(name) {
    return "Hello" + " " + `${name}`;
}

// Sample usage - do not modify
console.log(sayHello("Alex")); // "Hello Alex"
console.log(sayHello("Sam")); // "Hello Sam"

```
#### Wat gebeurd hier?
Hier word de naam samengevoegd met het bericht. Alleen deze waarde staat als name. Maar wanneer je het uitwerkt, staat er `Hello Sam` bijvoorbeeld

# Oefening
Na een oefening te hebben gemaakt, begreep ik het nog beter
```js
function capitalize(word) {
    return word[0].toUpperCase() + word.substring(1).toLowerCase();
}
```

## Wat gebeurd hier?
Hier zie je dat de teksten die hij pakt, hij de eerste letter een hoofdletter geeft. Waarna hij de rest van de letters een lage letter geeft

### `word[0].toUpperCase()`
* `word[0]`: Pakt hij de eerste letter van de `string`
* `toUpperCase()`: zorgt ervoor dat de letter een hoofdletter word.
  * Vergeet de `()` niet, die was ik vergeten. 

### `word.substring(1).toLowerCase();`
* `substring(1)`: hij slaat de eerste letter over van de `string`
* `toLowerCase();`: Maakt de letters lowercase

