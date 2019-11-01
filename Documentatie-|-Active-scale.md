Omdat mijn concept bestaat uit het vergelijken van jou lengte, met de lengtes van de boeddha's, had ik een manier nodig om de boeddhabeelden relatief te scalen. Eigenlijk heb ik een formule nodig. Ik zal de formules uitleggen van waar ik gekomen ben. Deze documentatie bestaat uit meerdere dingen die ik nodig had om dit te behalen.

# De formule (niet het nummer van de jeugd van tegenwoordig)
Ik was begonnen met de elementen schalen door simpel hun `Extent` te pakken en hier EM achter plakken. Maar dit is natuurlijk geen kloppende vergelijking, omdat ze dus niet relatief aan elkaar zijn, en ook niet echt scalebaar. Zo kwam ik dus bij de eerste formule.

## Formule 1
Ik moest dus kijken wat het hoogste element was, dit was een beeld van 73cm hoog. Dat beeld was dus eigenlijk 100% van de beschikbare ruimte. Dit moest ik verrekenen met de beschikbare hoogte zodat het beeld van 73 cm, daadwerkelijk 100% van de ruimte op nam, en een beeld van 36,5cm 50% van de hoogte gebruikt. De formule die ik eerst had zag er zo uit:

### De formule
```javascript
// A = de waarde van de "extent" key
// B = Het hoogste element
// C = De beschikbare hoogte van het buitenste element

// De formule
A / B * C

// De calc functie is een ccs functie die een berekening uitvoert.
// item.extent.value is de echt hoogte van het huidige buddha beeld.
// 73 is in deze formule het hoogste object.

// De ingevulde formule in mijn code is: 
'calc(' + item.extent.value + '/ ' + 73 + ' * 636px)'
```

## De 2e formule
Dit was een statische formule, maar ik had nu een reactive formule nodig. Dit omdat de gebruiker zijn lengte moest invullen en aan de hand van die waarde word er een nieuwe hoogte berekend. Hier had ik wel wat elementen voor nodig. Een input field, een data variabele en een aangepaste formule.

### Het inputfield
Het input field was nodig voor de gebruiker om zijn lengte in te vullen, en ik had hem nodig om de formule aan te passen. Het mooie van Vue is dat het reactive is, dus op moment dat er een waarde veranderd word past hij dat element zelf aan.

```html
<!--
In principe zijn de meeste dingen het zelfde met normale html behalve 2.
- "v-model=" met deze key geef je aan aan welke variabele vue de ingevoerde data moet linken. Deze heb ik dus nodig voor de max height in mijn formule.
- "v-on:change" dit heb ik gebruikt om te zorgen dat als de gebruiker een waarde heeft ingevoerd ik een animatie kan uitvoeren.
-->
<input type="number" min="73" max="200" name="lenght" value="73" v-model="lenght" v-on:change="changed">
```

### De data variabele
Ik heb in het input field de input waarde gelinkt aan een data key, deze key moet natuurlijk aangemaakt worden in een data variabele. Dit heb ik op de volgende manier gedaan:
```javascript

// De lenght heb ik een standaard waarde gegeven van 73, om te voorkomen dat de formule breekt als er niets ingevuld is, dit kan je ook op een andere manier oplossen maar ik vond dit een goede manier. De lenght word dus wel aangepast als de gebruiker iets in de input zet.

data: function() {
      return {
          lenght: 73
      }
},
```

### De aangepaste formule
Nu ik de input van de gebruiker heb, en deze reactive in de data aanpasbaar is kan ik nu de formule aanpassen om te bereiken wat ik wil. De basis van de formule is het zelfde gebleven, alleen is er een waarde veranderd.

### De formule
```javascript
// A = de waarde van de "extent" key
// B = Het hoogste element <- Dit is nu dus de Lenght
// C = De beschikbare hoogte van het buitenste element

// De formule
A / B * C

// De calc functie is een ccs functie die een berekening uitvoert.
// item.extent.value is de echt hoogte van het huidige buddha beeld.
// lenght is in deze formule het hoogste object, maar nu dynamisch, als er geen input is, is de waarde 73, en anders is het de ingevulde waarde in het input field.

// De ingevulde formule in mijn code is: 
'calc(' + item.extent.value + '/ ' + lenght + ' * 636px)'
```


## De live scale:
Bekijk de scale live:
[Boeddha scale](https://buddha-experience.netlify.com/#/scale)
