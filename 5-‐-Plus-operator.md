# Wat is een `plus operator`?
Dit element zorgt ervoor dat bepaalde formules samenkomen, zoals `1 + 3` word 4. Dit kan ook met strings gedaan worden. zoals:

```js
"Hello" + "World" //"HelloWorld"
```
Dit kan handig zijn bij het maken van bijvoorbeeld een voornaam en een achternaam samenvoegen
```js
let prefix = "Mrs.";
let name = "Sam";
let string = prefix + " " + name; // "Mrs. Sam"
```
Je zou er ook variabele voor kunnen gebruiken om zo de naam naar voren te kunnen krijgen.
```js
let name = "Sam";
name += " Blue";
console.log(name); // "Sam Blue"
```

## Oefening

### Eerste oefening
Deze had ik opzich al snel opgelost
```js
function concatInitials(firstNameInitial, lastNameInitial) {
 return String(firstNameInitial + lastNameInitial)
}
```
Hierbij moet je namen samenvoegen door een `return` command te maken en de string een formule mee te geven van wat moet worden samengesteld.

### Tweede oefening
![image](https://github.com/SamaraFellaDina/js-fundamentals/assets/144009778/e661d87b-8d7e-42c2-b786-64c6cb962800)

Ik vond deze wat lastiger maar ik ga het even uitleggen. Wat hier gebeurd is dat er van de text, maar 10 characters terug mogen komen maximaal en dat er `...` puntjes aanwezig zijn

```js
/**
 * @param {string} text
 */
export function getDescription(text) {
    return text.substring(0,10)+"..."
    
    console.log(text); // write something in the BROWSER and see it in the console

}

````


