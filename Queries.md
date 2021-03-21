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