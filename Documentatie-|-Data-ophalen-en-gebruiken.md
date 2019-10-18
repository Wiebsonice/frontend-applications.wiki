## Mijn query is geschreven! Maar nu?
Nu de query is geschreven moeten we zorgen dat we de data op halen uit de API en deze storen in de app zodat we deze als data variabele kunnen gebruiken op de juiste pagina's. Dit gaan we doen met een `Fetch`. Mij code Inclusief SparQl code is hieronder te zien.

```javascript
data: function() {
            return {
                apiData: null
            }
        },
        mounted: function() {
            var url = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-11/sparql";
            var query = `
            PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
            PREFIX dc: <http://purl.org/dc/elements/1.1/>
            PREFIX dct: <http://purl.org/dc/terms/>
            PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
            PREFIX edm: <http://www.europeana.eu/schemas/edm/>
            PREFIX foaf: <http://xmlns.com/foaf/0.1/>
            SELECT * WHERE {
               VALUES ?type {"boeddhabeeld" "Boeddhabeeld" "Buddha"} .
               ?cho dc:type ?type .
               ?cho dc:title ?title .
               ?cho dct:extent ?extent .
               ?cho edm:isShownBy ?img .
           } limit 50
            `
            runQuery(url, query)
            var self = this
            function runQuery(url, query){
                var res;
                
                fetch(url)
         
                fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
                .then(res => res.json())
                .then(json => {

                var fetchedData = json.results.bindings

                self.apiData = fetchedData
                })
            }
       }
}
```

## Flink stuk code toch? 
Laten we de code in stukken hakken en begrijpen wat elk stuk doet. Maar eerst wat is het verschil tussen een `data:` of een `mounted:` object in de script tag van mijn component.

### Data:
De data zijn de variabelen waar we data aan hangen die in dit component kunnen ingeladen worden. Kortom dit zijn de boxjes waar we iets in stoppen wat we in het `<template>` tag kunnen gebruiken. Dit gebruiken doe je door de data variabele te plaatsen tussen `{{` data `}}`.

### Mounted: 
> Mounting hooks are often the most-used hooks, for better or worse. They allow you to access your component immediately before and after the first render. They do not, however, run during server-side rendering. - [alligator.io](https://alligator.io/vuejs/component-lifecycle/)

Kort gezegd is het de manier om javascript via een component uit te laten voeren. Hier plaatsen we dus de code in waarmee we de api binnen halen.

## Data

Welke data gebruiken we? omdat ik in dit voorbeeld alleen de data uit mijn api ga gebruiken defineer ik hier alleen `apiData`.
```javascript
data: function() {
            return {
                // key is api data, value is nu nog "null"
                apiData: null
            }
        }
```

Ik geef de data een `null` waarde omdat ik deze na de fetch pas ga toewijzen aan de key variabele.

## Mounted
Wat voor script gaan we inladen? hoe ziet de fetch er uit?

```javascript
mounted: function() {
            var url = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-11/sparql";
            var query = `
            PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
            PREFIX dc: <http://purl.org/dc/elements/1.1/>
            PREFIX dct: <http://purl.org/dc/terms/>
            PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
            PREFIX edm: <http://www.europeana.eu/schemas/edm/>
            PREFIX foaf: <http://xmlns.com/foaf/0.1/>
            SELECT * WHERE {
               VALUES ?type {"boeddhabeeld" "Boeddhabeeld" "Buddha"} .
               ?cho dc:type ?type .
               ?cho dc:title ?title .
               ?cho dct:extent ?extent .
               ?cho edm:isShownBy ?img .
           } limit 50
            `

            // Start de functie met de variabelen als parameters
            runQuery(url, query)

            // variabele waar ik deze scope aangeef.
            var self = this

            // De functie die ik gebruik om te verbinden met de api
            function runQuery(url, query){
                var res;
                fetch(url)
                // Verbind met de url en gebruik de variabelen van query, en url.
                fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
                .then(res => res.json())
                .then(json => {
                // Geef de json.results.bindings aan de var fetchedData.
                var fetchedData = json.results.bindings

                // Assign de api data aan apiData key
                self.apiData = fetchedData
                })
            }
        }
```

Met deze value kan ik nu via de key apiData gebruiken. Dus als ik nu ergens op de pagina `{{ apiData }}` plaats krijg ik alle resultaten van de api query.