Omdat het hele idee van vue, een component based solution is, wilde ik dat ook gaan verwerken in mijn website. Ik heb bij het uitleggen over verschillende buddha beelden een dynamische component gebruikt. Dit process ga ik uitleggen aan de hand van een aantal stappen. Ik heb nu zelf een objecten array gemaakt, dit kun je ook uit een api of json file halen.

## De Boeddha "pagina"
Op de boeddha pagina heb ik het data object staan, en laad ik het component `infoBlob.vue` in.

### Het data object
Het data object bevat een titel, text en een id. maar dit kan natuurlijk verder uitgebreid worden.
```javascript
data: function() {
            return {
                posts: [
                    {
                      id: 1,
                      title: 'De tradidionele chineese boeddha',
                      text: 'De dikbuik Boeddha komt van oorsprong uit China en wordt in het chinees ook wel Pu-Tai genoemd (in het Japans Hotei). Volgens de legende was Pu-Tai-Ho-Shang een Chinese zenmeester (monnik) die zeer gelukkig en zonder zorgen door China rondtrok om het Boeddhisme te verspreiden. Hij was hierbij vaak omringd door kinderen en werd geëerd om zijn enorme blijdschap en gulheid, wat hem ook zijn bijnaam Happy Boeddha opleverde. Na zijn dood werd hij vereerd als volksheld, vruchtbaarheidsgod en brenger van geluk.'
                    },
                    {
                      id: 2,
                      title: 'De Sakyamuni',
                      text: 'De dunne Boeddha komt van oorsprong uit India en wordt ook wel Gautama, Sakyamuni of historische Boeddha genoemd. Volgens de aloude legende was Siddhartha Gautama een rijke prins die alles had wat zijn hartje begeerde. Later kwam hij in aanraking met het leed van de wereld en besloot dat dit anders moest. Hij ruilde zijn leven vol welvaart in voor een minimalistisch bestaan. Mediterend onder een bodhiboom begon hij na te denken over de oorzaak van het lijden in de wereld. Na een tijd zag hij in wat de oorzaak was en vanaf dat moment bereikte Gautama zijn verlichting. Gautama werd de Boeddha en hiermee de stichter van het Boeddhisme.'
                    },
                    {
                      id: 3,
                      title: 'Dharmachakra mudra',
                      text: 'De Dharmachakra mudra wordt ook wel het gebaar van de prediker genoemd. Hierbij zitten de handen op de hoogte van de borst en zijn de wijsvingers en duimtoppen van iedere hand tegen elkaar gedrukt. De vingers aan beide handen vormen nu een kleine cirkel. Vervolgens raakt de middelvinger van de linkerhand de plaats waar de duim en wijsvinger van de rechterhand elkaar raken. Deze houding symboliseert het moment waarop Boeddha zijn rede(s) hielt en zijn leer uiteenzette. De leer van Boeddha word ook wel het rad van de leer genoemd. Het rad van de leer, of ookwel Darmawiel, heeft acht spaken die staan voor het achtvoudige pad naar verlichting in het Boeddhisme. Eenieder die deze leer wil leren moet zelf op pad gaan en de waarheid ontdekken. De kern van de leer is dit achtvoudige pad en de vier edele waarheden. Deze houding verwijst dus naar het moment dat het Boeddhisme is begonnen. Deze houding zie je bij Gautama Boeddha op het moment van de eerste prediking (Sakyamuni) en bij de hemelse Boeddha (Vairochana) van het Centrum van het heelal.'
                    }
                ]
            }
        }
```
Door dit data object kun je dus waarden meegeven aan een ander component, die dan dynamisch ingeladen word.

### het inladen van het component
Het aangeven dat het component in de pagina gebruikt gaat worden is vrij simpel, je moet hem importeren, aanroepen en includen. 
```javascript
// import het component
import infoblob from "./infoblob.vue"

// Specefiseer het component
export default {
    components: {
        infoblob
    }
}

```
Oke top! en nu moeten we het component gaan gebruiken

### het loopen over het component
```javascript
// "v-for=" zorgt voor de data loop
// "v-bind:title" Zorgt dat het component weet welke data hij aan een prop moet laten zien in het ingeladen component.

<infoblob
       v-for="post in posts"
       v-bind:key="post.id"
       v-bind:title="post.title"
       v-bind:text="post.text"
></infoblob>
```

### Maar hoe ziet het component er uit?
```html
<!-- 
  Hier heb ik de props gespeseficeerd
-->

<div class="outer-blob">
          <div class="content-blob" ref="scale">
              <h2> {{ title }}</h2>
              <p>{{ text }}</p>
              <h3>Lees het verhaal!</h3>
          </div>
      </div>
```

```javascript
// Hierbij vertel ik het component welke data hij kan verwachten, en wat hij moet plaatsen

export default {
     props: ['title', 'id', 'text']
}
```