## Bouwen
Tijdens het bouwen heb ik mijn ideeën en schetsen uitgewerkt in code, het was aan het begin nog wel even lastig maar ik vond het wel leuk om te doen. 
Ik heb in deze sprint veel nieuwe dingen geleerd, en ben daar heel blij mee.
De content op de website heb ik voornamelijk van [wcag.nl](https://wcag.nl/kennisbank/), op deze site staat precies wat je moet doen om een site toegankelijk te maken voor iedereen die het web gebruikt. Het staat goed per onderdeel beschreven en is daardoor heel overzichtelijk.

***

### Overflow
Op mijn website moest ik soms stukjes code boxen maken waarbij de tekst buiten de box zou komen, om dit op te lossen gaf ik de box een `overflow-x: scroll;` hierdoor kan je in die box zelf scrollen waardoor de content er beter uit ziet. Dit laat je scrollen over de x-as en daardoor paste de code/tekst uit eindelijk wel netjes in de box.

In de CSS code ziet dat er zo uit:
```css
pre {
  background-color: #e6ebe7;
  line-height: 1.6;
  overflow-x: scroll;
  font-size: 1em;
  border-radius: 5px;
  margin-bottom: 1rem;
}
```

### 


### Transition 
Voor mijn "accordion" had ik een functie nodig die er voor zorgt dat zodra er op geklikt wordt, het een nieuw stuk toont met daar in de content.
Om dit voor elkaar te krijgen moest ik ook gebruikt gaan maken van wat JavaScript. 

Hier onder staat de code van de JavaScript:
```js
var acc = document.getElementsByClassName("accordion");
var i;

for (i = 0; i < acc.length; i++) {
  acc[i].addEventListener("click", function () {
    this.classList.toggle("active");
    var panel = this.nextElementSibling;
    if (panel.style.maxHeight) {
      panel.style.maxHeight = null;
    } else {
      panel.style.maxHeight = panel.scrollHeight + "px";
    }
  });
}
```

En hier staat de code van de CSS: