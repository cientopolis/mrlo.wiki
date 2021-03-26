The following query obtains active principles with different values on the same crop in the argentinean and brasilean regulation. 
```
PREFIX mrlo: <http://sw.cientopolis.org/mrlo/mrlo.rdf#>
PREFIX mr: <http://marineregions.org/mrgid/>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT DISTINCT ?crop ?principle ?rAR ?rBR ?valAR ?valBR (ABS(?valAR - ?valBR) as ?dif)
WHERE {
    ?rAR mrlo:appliesTo ?crop .
    ?rBR mrlo:appliesTo ?crop .
    ?rAR mrlo:activePrinciple ?principle .
    ?rBR mrlo:activePrinciple ?principle .
    ?rAR mrlo:maximumResidue ?resAR .
    ?rBR mrlo:maximumResidue ?resBR .   
    ?resAR mrlo:hasValue ?valAR .
    ?resBR mrlo:hasValue ?valBR .
    ?pAR dcterms:hasPart ?rAR .
    ?pBR dcterms:hasPart ?rBR .
    FILTER (regex(str(?pAR),"AR20", "i")) .
    FILTER (regex(str(?pBR),"BR20", "i")) .   
}
ORDER BY DESC(?dif)
```

CURL query to obtain all rdfs:label from ChEBI

```
curl -i -X POST -d 'PREFIX owl: <http://www.w3.org/2002/07/owl#> PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> CONSTRUCT {?subject rdfs:label ?value.} WHERE { SELECT ?subject (STRLANG(?object,"en") as ?value) WHERE { ?subject a owl:Class . ?subject rdfs:label ?object. }}'  localhost:3030/chebi/query --header "Content-Type: application/sparql-query"
```

Sparql query to obtain the most frequently used mrlo:activePrinciples
```
PREFIX mrlo: <http://sw.cientopolis.org/mrlo/mrlo.rdf#>
PREFIX mr: <http://marineregions.org/mrgid/>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT ?principle (COUNT(?principle) as ?count)
WHERE {
   SELECT DISTINCT ?principle ?product
   WHERE {
      ?record mrlo:activePrinciple ?principle .
      ?record mrlo:appliesTo ?product .
      ?publication dcterms:hasPart ?record .
      FILTER (regex(str(?publication),"BR20", "i")) .
   }
}  
GROUP BY ?principle
ORDER BY DESC(?count)

```
