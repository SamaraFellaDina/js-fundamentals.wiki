# Wat is een `substring`?
Is een deel van een `string`. Na het kijken naar het voorbeeld werd het mij duidelijk. Wat er eigenlijk gebeurd is dat dit element naar de elementen van een `string` gaat kijken. 

## Voorbeeld in code
### Eerste oefening

```js
/**
 * @param {string} text
 */
function skipFirstCharacter(text) {
    return text.substring(1)
}

// Sample usage - do not modify
console.log(skipFirstCharacter("Xcode")); // "code"
console.log(skipFirstCharacter("Hello")); // "ello"

```

#### Wat gebeurd hier?
Wat hier eigenlijk gebeurd is dat de eerste lekker van de `string` word overgeslagen en de rest word gelezen. De `substring` kijkt dus binnenin de `string` en de `string` is het gehele object.

### Tweede oefening
```js
export function getDescription(text) {
    return text.substring(0, 10);
    console.log(text); // write something in the BROWSER and see it in the console
}

```
Bij dit voorbeeld moest ik de text naar voren laten komen en er mochten maar 10 characters uit komen. 
```js
 return text.substring(0, 10);
```
Deze text zegt eigenlijk dat de text terug moet komen, maar dat de `substring` maar 10 characters kan bevatten. Dit is bijvoorbeeld handig als mensen een bericht willen achterlaten of je iets wilt opsturen wat niet te lang mag zijn
