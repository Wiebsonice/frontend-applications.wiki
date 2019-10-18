## Wat is routing? en waarom?
Omdat het een node app is, is het linken van pagina's nog niet zo makkelijk. Dit word gedaan met routing.
Routing is de manier waar op je app weet wat hij moet laten zien op welke url. Vue heeft wel een relatief simpele oplossing voor het routen, met het NPM pakketje [Vue-routing](https://www.npmjs.com/package/vue-router).

De router heeft een nieuw router bestand nodig waar alle data over de routing te vinden is. Dit heb ik gedaan door in de Root folder een nieuwe folder te maken met de naam `Routing`. In de `routing` folder is een `index.js` file te vinden en deze bevat de routing informatie.

### Hoe ziet mijn routing file er uit?
``` javascript
// Import de benodigde files en components.
import Vue from 'vue'
import Router from 'vue-router'
import HelloWorld from '@/components/HelloWorld'
import TheData from '@/components/TheData'
import Scale from '@/components/Scale'

// Initialiseren van de Router
Vue.use(Router)

// Export de router settings
export default new Router({
    // De array met router objects
    routes: [
        // Een route die vertelt wat op het "/" path komt. In dit geval het HelloWorld component
        {
            path:'/',
            name: 'Hello',
            component: HelloWorld
        }
    ]
})

``` 

### `<router-link>` Atribuut
De `Vue-router` heeft ook een handige manier om links in je app te genereren. Omdat vue in basis een one page application is, is het linken in page. De router heeft een oplossing gemaakt om in app te linken. Op moment dat je een link maakt met `<router-link>` zorgt webpack er voor dat deze omgezet word in een `<a>` tag op de pagina. 
  
Hoe ziet een `<router-link>` link er uit?
```html
<!-- Zo bouw je hem op, dus inplaats van href, gebruik je het "to=" attribuut. -->
<router-link to="the-data">The data</router-link>

<!-- De builder vertaalt dit naar het volgende op de pagina in je browser -->
<a href="#/the-data" class="router-link-exact-active router-link-active">The data</a>

<!-- Je ziet dus dat het "to" punt is veranderd naar een on page "href" link. Ook krijgt deze nog wat extra data mee, waar je bijvoorbeelt de actieve link kan highlighten. -->
```
  
### Meer lezen over de router?
Je kunt meer info krijgen en lezen over de `Vue-router` op [Router.vuejs.org](https://router.vuejs.org/)
