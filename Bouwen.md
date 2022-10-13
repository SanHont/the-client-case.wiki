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

***

### Media Query
Om de website responsive te maken, moet je gebruik maken van verschillende media query's. Een media query is eigenlijk een soort moment waarop de layout van de website veranderd. Dus dat je bij verschillende scherm groottes ook kan bepalen waar alle inhoud van de website staat. Zodat je website er op de telefoon en op een laptop beide goed uit kan zien.

In de CSS code ziet dat er zo uit:
```css
@media screen and (max-width: 500px) {
  body {
    grid-template-columns: 0 auto;
  }
  
  .slideshow-container {
    display: none;
  }

  main {
    padding: 0.5rem;
  }
}
```
Wat er hier gebeurd is eigenlijk dat er bij een beeldscherm grootte van 500pixels de navigatie verdwijnt. Ook wordt de content wat breder gemaakt door de padding te verkleinen en er dus minder ruimte wordt vrijgehouden voor niks. Ook worden de foto's die boven aan de website stonden weggelaten.

***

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
```css
/* Dit is waar ik alle informatie geef over hoe ik de accordion er uit wil laten zien */

.accordion {
  background-color: #b9005f;
  font-size: 1.25rem;
  color: #fff;
  cursor: pointer;
  padding: 1.125rem;
  width: 100%;
  text-align: left;
  border: none;
  outline: none;
  transition: 0.4s;
}

/* Dit is waar ik zeg dat ik een andere kleur wil geven aan de accordion als ik er over hover */

.active,
.accordion:hover {
  background-color: #f588c0;
}

/* De panel is eigenlijk de plek waar de content verschijnt als de accordion open schuift */

.panel {
  padding: 0 1.125rem;
  background-color: white;
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.2s ease-out;
}

/* Deze twee delen zijn de symbooltjes die op de accordion staan, het +(plusje) en het -(minnetje) */

.accordion:after {
  content: '\002B';
  color: rgb(255, 255, 255);
  font-weight: bold;
  float: right;
  margin-left: 5px;
}

.active:after {
  content: "\2212";
}
```