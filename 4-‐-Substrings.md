# Wat is een `substring`?
Is een deel van een `string`. Na het kijken naar het voorbeeld werd het mij duidelijk. Wat er eigenlijk gebeurd is dat dit element naar de elementen van een `string` gaat kijken. 

## Voorbeeld in code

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

### Wat gebeurd hier?
Wat hier eigenlijk gebeurd is dat de eerste lekker van de `string` word overgeslagen en de rest word gelezen. De `substring` kijkt dus binnenin de `string` en de `string` is het gehele object.