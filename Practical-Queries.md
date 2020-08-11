
### For each bgp show the join vertices and the selectivity results
```sparql
PREFIX lsq: <http://lsq.aksw.org/vocab#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?bgpNodeExec ?subBgpLabel ?tpLabel {
  ?s lsq:hasLocalExec ?le .
  ?le lsq:hasBgpExec ?bgpExec .
  ?bgpExec lsq:hasJoinVarExec ?bgpNodeExec .
  ?bgpNodeExec lsq:hasSubBgpExec ?subBgpExec .
  ?subBgpExec lsq:hasTpInBgpExec ?tpInBgpExec .
  ?tpInBgpExec lsq:hasTpExec ?tpExec .

  ?subBgp
    lsq:hasExec ?subBgpExec ;
    rdfs:label ?subBgpLabel
  .

  ?tp
    lsq:hasExec ?tpExec .
    rdfs:label ?tpLabel .

}
```