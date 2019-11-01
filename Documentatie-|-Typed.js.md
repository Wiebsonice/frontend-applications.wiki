TypedJS is een library geschreven door Matt Boldt. De library is als losse library te gebruiken om een strings uit te typen op je website. Ik heb met vue een pakketje gevonden om dit makkelijk te implementeren. Hoe je dat doet, leg ik uit deze pagina.

## Instaleren
### 1. instaleren

Instaleer het pakket:
```bash
npm install --save vue-typed-js
```

### 2. initialiseren
```javascript
import Vue from 'vue'
import { VueTypedJs } from 'vue-typed-js'
 
Vue.use(VueTypedJs)
```

### 3. gebruiken op de pagina
```html
<vue-typed-js :strings="[ typedText[1].title, typedText[2].title, typedText[3].title, typedText[4].title, typedText[5].title, typedText[5].title, typedText[6].title, typedText[7].title, typedText[8].title, typedText[9].title]" :loop="true" :backDelay="1000" :backSpeed="50" >
         <p>De verschillende boeddha's die we kennen zijn:<br/> <span class="typing"></span></p>
</vue-typed-js>
```
De strings kun je dus aanpassen met data objecten of letterlijke strings.

## Deze feature is te vinden op de homepage
Bekijk hem hier: [Home](https://buddha-experience.netlify.com/#/)

***
Bron: [Vue typed js - NPM](https://www.npmjs.com/package/vue-typed-js)