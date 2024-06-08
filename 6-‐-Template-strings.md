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
