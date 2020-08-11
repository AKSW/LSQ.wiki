
### For each bgp show the join vertices and the selectivity results
```sparql
PREFIX lsq: <http://lsq.aksw.org/vocab#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?exp ?bgpLabel ?bgpNodeLabel ?subBgpLabel ?tpLabel ?bgpSize  ?tpSize ?tpToBgpRatio {
  ?query       lsq:hasLocalExec   ?localExec .
  ?localExec   lsq:hasBgpExec     ?bgpExec .
  ?bgpExec     lsq:hasJoinVarExec ?bgpNodeExec .
  ?bgpNodeExec lsq:hasSubBgpExec  ?subBgpExec .
  ?subBgpExec  lsq:hasTpInBgpExec ?tpInBgpExec .
  ?tpInBgpExec lsq:hasTpExec      ?tpExec .

  # Links from the executions to the syntatic elements
  ?bgp     lsq:hasExec ?bgpExec     ; rdfs:label ?bgpLabel .
  ?bgpNode lsq:hasExec ?bgpNodeExec ; rdfs:label ?bgpNodeLabel .
  ?subBgp  lsq:hasExec ?subBgpExec  ; rdfs:label ?subBgpLabel .
  ?tp      lsq:hasExec ?tpExec      ; rdfs:label ?tpLabel .

  ?localExec lsq:benchmarkRun ?exp .
  # ?query lsq:hash ?queryHash
  # ?localExec lsq:benchmarkRun/dct:identifier ?expId
  

  ?subBgpExec lsq:hasElementExec [
    lsq:itemCount ?bgpSize
  ]
  .

  ?tpExec lsq:hasElementExec [
    lsq:itemCount ?tpSize
  ]
  .


  ?tpInBgpExec
#    lsq:bgpRestrictedTpSel ?bgpRestrictedTpSel ;
    lsq:tpToBgpRatio ?tpToBgpRatio ;
  .

} ORDER BY ?exp ?bgpLabel ?bgpNodeLabel ?subBgpLabel ?tpLabel
```