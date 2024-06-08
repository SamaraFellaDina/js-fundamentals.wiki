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

