## Wat is Sparql?
De defenitie van Sparql is volgens wikipedia als volgd,
> SPARQL (pronounced "sparkle", a recursive acronym for SPARQL Protocol and RDF Query Language) is an RDF query language—that is, a semantic query language for databases—able to retrieve and manipulate data stored in Resource Description Framework (RDF) format. It was made a standard by the RDF Data Access Working Group (DAWG) of the World Wide Web Consortium, and is recognized as one of the key technologies of the semantic web. - [Wikipedia](https://en.wikipedia.org/wiki/SPARQL)

Kort gezegd is het de taal die we gebruiken om data uit een **RDF-database** te halen. Ivo is de gene die heer veel uitleg over kan geven. Je bouwt het op doormiddel van een connectie te maken met de api via een `endpoint`, en dan geef je aan dat endpoint data mee die een `query` bevat, die op de database de juiste data resultaten naar je door stuurt.

### Hoe ziet mijn query er uit?
```sparql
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
```
  
**Hoe is deze query opgebouwd?**  
We beginnen met een aantal prefixes die het zoeken op bepaalde data makkelijker en overzichtelijker maken. Deze prefixes zijn eigenlijk een stukje url die verwijzen naar wat voor soort datawaarde we zoeken bij het schrijven van een query
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
            PREFIX dc: <http://purl.org/dc/elements/1.1/>
            PREFIX dct: <http://purl.org/dc/terms/>
            PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
            PREFIX edm: <http://www.europeana.eu/schemas/edm/>
            PREFIX foaf: <http://xmlns.com/foaf/0.1/>
```  

**En nu de Query**  
De query is de zoektermen die we gebruiken om data op te halen. Je kunt verschillende dingen opzoeken. Mijn query is hier onder te lezen.
```sparql
# Eerst geef je aan wat je van je query terug wil als je "*" gebruikt krijg je alle variabelen door die je in je query zoekt.
SELECT * WHERE {
         # Ik heb een string waarmee ik alle types wil die een van de zoektermen bevatten
         VALUES ?type {"boeddhabeeld" "Boeddhabeeld" "Buddha"} .

         # Daar wil ik het type van
         ?cho dc:type ?type .

         # Dan de titel
         ?cho dc:title ?title .

         # En ik heb de omvang / hoogte nodig
         ?cho dct:extent ?extent .

         # Als laatste wilde ik de Afbeelding url
         ?cho edm:isShownBy ?img .

  # Als laatste geef ik het een limiet omdat ik op moment niet meer data nodig heb.
} limit 50
```

  

***
  

### Meer lezen over de Sparql?
Je kunt meer lezen over de SparQl in de datastory van Ivo: [NMVW data story](http://demo.netwerkdigitaalerfgoed.nl/stories/nmvw/)