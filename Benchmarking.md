# Benchmarking 

Setting up a benchmark involves three steps:
* Creating a benchmark configuration
* Creating a benchmark execution from a configuration
* Actually running the execution

# Creating a benchmark configuration
This step requires a SPARQL endpoint with a benchmark dataset to be accessible.
The essential arguments are the **URL to the endpoint** and a **label for the dataset** hosted in the endpoint.

A certain URL of a SPARQL endpoint may host many RDF graphs / [datasets](What-Is-A-Dataset) (= specific sets of triples or quads) as time passes by. Usually, these datasets do not have agreed upon labels or identifiers; but having a rather generic label - such as 'dbpedia' (whic specific subset of the hundreds of DBpedia files does this involve?) - is better than having no indication of the dataset at all.
This is particularly true if benchmarking is performed locally using `localhost` URLs.

Hence, an endpoint URL and a dataset label have to be provided to the `benchmark create` command:

```bash
lsq benchmark create --endpoint http://localhost:8890/sparql --dataset mydataset -o

# Short version:
# lsq benchmark create -e http://localhost:8890/sparql -d mydataset -o

```
The result of the invocation is a turtle document with several paramaters which can now be adjusted:

> :warning: **You should NEVER change a configuration once you executed a run from it. Conversely: All runs created from a specific configuration should use the same parameters in order to facilitate comparability.**

```turtle
@prefix dct:   <http://purl.org/dc/terms/> .
@prefix lsqo:  <http://lsq.aksw.org/vocab#> .
@prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .
@prefix lsqr:  <http://lsq.aksw.org/> .
@prefix sp:    <http://spinrdf.org/sp#> .

lsqr:xc-mydataset_2020-08-12
        lsqo:baseIri                  lsqr: ;
        lsqo:connectionTimeoutForCounting
                "60"^^xsd:decimal ;
        lsqo:connectionTimeoutForRetrieval
                "60"^^xsd:decimal ;
        lsqo:datasetLabel             "mydataset" ;
        lsqo:datasetSize              "2005615"^^xsd:long ;
        lsqo:endpoint                 [ a       <http://w3id.org/rpif/vocab#DataRefSparqlEndpoint> ;
                                        <http://w3id.org/rpif/vocab#serviceUrl>
                                                <http://localhost:8890/sparql>
                                      ] ;
        lsqo:executionTimeoutForCounting
                "300"^^xsd:decimal ;
        lsqo:executionTimeoutForRetrieval
                "300"^^xsd:decimal ;
        lsqo:maxByteSizeForCounting   "-1"^^xsd:long ;
        lsqo:maxByteSizeForSerialization
                "1000000"^^xsd:long ;
        lsqo:maxCount                 "1000000000"^^xsd:long ;
        lsqo:maxItemCountForCounting  "1000000"^^xsd:long ;
        lsqo:maxItemCountForSerialization
                "-1"^^xsd:long ;
        lsqo:userAgent                "Linked SPARQL Queries (LSQ) Client" ;
        dct:identifier                "xc-mydataset_2020-08-12" .

```
