# Wat is een `string`?
Het is eigenlijk simpelweg een stukje tekst. 
```js
"This is a string";
'This is another string!'
```
## Hoe spreek je een `string` aan?
Simpel. Je plaatst het stuk tekst in de `js`, waarna je aangeeft dat het dus ook wellicht over een stuk tekst gaat. 
```js
'Dit is een string!'.length;
```
Het `.length` element zorgt er ook voor dat `js` dit gaat zien als een `string`. Hier nog een voorbeeld.

```js
let text = "Hello World";
text.length;
```

## Basic string methods
* `.toLowerCase()`: Zorgt ervoor dat de string alleen met lower case elementen naar voren komt. 
> Waarom krijgt dit element een `()`? Dit heeft er mee te maken je een actie aan het uitvoeren bent. Bij `.length` hoeft dit niet, omdat de waarde al is uitgevoerd.

* `.toUpperCase`: Zorgt ervoor dat alle elementen met een upper case word weergeven. 

## Samengevat
* Je kan een `string` maken door gebruik te maken van `'`of `"`.
* `.length` is een element wat een string maakt van een tekst. 
* `.toUpperCase` maakt je tekst alles in upper case
* `.toLowerCase` maakt je tekst alles in lower case
