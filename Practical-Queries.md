### Pratical Queries For Working With LSQ

The following result sets of SPARQL queries are based on the LSQ output of this query:
```sparql
PREFIX swc:  <http://data.semanticweb.org/ns/swc/ontology#>
SELECT * {
  ?obj a swc:SessionEvent ;
  ?prop  ?target
}
```

### Querying The Static Structure


```sparql
PREFIX lsq: <http://lsq.aksw.org/vocab#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?bgpLabel ?bgpNodeLabel ?subBgpLabel ?subTpLabel {
  ?query lsq:hasStructuralFeatures ?sf .

  ?sf         lsq:hasBgp     ?bgp .
  ?bgp        lsq:hasBgpNode ?bgpNode .
  ?bgpNode    lsq:hasSubBgp  ?subBgp .
  ?subBgp     lsq:hasTpInBgp ?subTpInBgp .
  ?subTpInBgp lsq:hasTp      ?subTp .

  ?bgp     rdfs:label ?bgpLabel .
  ?bgpNode rdfs:label ?bgpNodeLabel .
  ?subBgp  rdfs:label ?subBgpLabel .
  ?subTp   rdfs:label ?subTpLabel .

} ORDER BY ?bgpLabel ?bgpNodeLabel ?subBgpLabel ?subTpLabel

```

```
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
| bgpLabel                                                                                          | bgpNodeLabel | subBgpLabel                                                                                       | subTpLabel                                                                                                          |
==============================================================================================================================================================================================================================================================================================================================================
| "?obj  a      <http://data.semanticweb.org/ns/swc/ontology#SessionEvent> ;\n      ?prop  ?target" | "?obj"       | "?obj  a      <http://data.semanticweb.org/ns/swc/ontology#SessionEvent> ;\n      ?prop  ?target" | "?obj <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://data.semanticweb.org/ns/swc/ontology#SessionEvent>" |
| "?obj  a      <http://data.semanticweb.org/ns/swc/ontology#SessionEvent> ;\n      ?prop  ?target" | "?obj"       | "?obj  a      <http://data.semanticweb.org/ns/swc/ontology#SessionEvent> ;\n      ?prop  ?target" | "?obj ?prop ?target"                                                                                                |
| "?obj  a      <http://data.semanticweb.org/ns/swc/ontology#SessionEvent> ;\n      ?prop  ?target" | "?prop"      | "?obj  ?prop  ?target"                                                                            | "?obj ?prop ?target"                                                                                                |
| "?obj  a      <http://data.semanticweb.org/ns/swc/ontology#SessionEvent> ;\n      ?prop  ?target" | "?target"    | "?obj  ?prop  ?target"                                                                            | "?obj ?prop ?target"                                                                                                |
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

```


### Querying Over Executions
The following elements of SPARQL queries are evaluated in benchmark runs which in essence leads to statistical observations w.r.t. those elements.
The affected elements are: bgp, tpInBgp, tp and bgpNode.

```sparql
PREFIX lsq: <http://lsq.aksw.org/vocab#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?exp ?bgpLabel ?bgpNodeLabel ?subBgpLabel ?subTpLabel ?bgpSize  ?subTpSize ?subTpToBgpRatio {
  ?query          lsq:hasLocalExec   ?localExec .
  ?localExec      lsq:hasBgpExec     ?bgpExec .
  ?bgpExec        lsq:hasJoinVarExec ?bgpNodeExec .
  ?bgpNodeExec    lsq:hasSubBgpExec  ?subBgpExec .
  ?subBgpExec     lsq:hasTpInBgpExec ?subTpInBgpExec .
  ?subTpInBgpExec lsq:hasTpExec      ?subTpExec .

  # Links from the executions to the syntatic elements
  ?bgp     lsq:hasExec ?bgpExec     ; rdfs:label ?bgpLabel .
  ?bgpNode lsq:hasExec ?bgpNodeExec ; rdfs:label ?bgpNodeLabel .
  ?subBgp  lsq:hasExec ?subBgpExec  ; rdfs:label ?subBgpLabel .
  ?subTp   lsq:hasExec ?subTpExec   ; rdfs:label ?subTpLabel .

  ?localExec lsq:benchmarkRun ?exp .
  # ?query lsq:hash ?queryHash
  # ?localExec lsq:benchmarkRun/dct:identifier ?expId
  

  # Get the measurements
  ?subBgpExec lsq:hasElementExec [ lsq:itemCount ?bgpSize   ] .
  ?subTpExec  lsq:hasElementExec [ lsq:itemCount ?subTpSize ] .

  ?subTpInBgpExec lsq:tpToBgpRatio ?subTpToBgpRatio .
#    lsq:bgpRestrictedTpSel ?bgpRestrictedTpSel ;

} ORDER BY ?exp ?bgpLabel ?bgpNodeLabel ?subBgpLabel
```