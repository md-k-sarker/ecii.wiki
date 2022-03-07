Time complexity of reasoning over an ontology is exponential. Ontology is usually large having many contents,
 while we are only interested in a subpart of it. If we give the full ontology to ECII for concept induction 
or data analysis it will take long time only to do the reasoning. So We need to give ECII the required part of
the ontology. So how can we take the subpart from an ontology? 

ECII can do this automatically. 


### ECII parameters to strip down
```
-s [-obj/type] [inputOntoPath, entityCsvFilePath, indivColumnName, 
                objPropColumnName/typeColumnName, outputOntoIRI] 

if the 2nd parameter is -obj then, ecii will infer 6th parameter as objPropColumnName.
otherwise if it is -type then, ecii will infer 6th parameter as typeColumnName.
```
```
Currently using -obj is preferred.
```

#### Details of the parameters:
```
-s                : direct ecii to strip down ontology, **required**.

-obj              : look for the relation/object-property column and use that to find objects
                    of triples. Subsequently keep all axioms related to given individuals and
                    object properties and all related objects. 
                    Example: indivColumnName column have individuals as indiv1, indiv2 etc,
                    objPropColumnName column has object property imageContains.
                    ontology have triples like,
                    indiv1------imageContains---mountain1
                    indiv1------rdf:type--------image
                    mountain1---rdf:type--------mountain
                    specifying -obj will search objects of triples using imageContains relation
                    and keep all axioms related to this object also. **required**.

-type             : search and keep the axioms related to the type of the individuals given in column
                    typeColumnName. **required**.

inputOntoPath     : input ontology path, **required**.

entityCsvFilePath : path of the csv file. Entities (which we are interested on) of the ontology are written
                    in a csv file. **required**.

indivColumnName   : column/header name which contains the entities (individuals), **required**.

objPropColumnName : column/header name which contains the relation (object properties), **required**.

typeColumnName    : column/header name which contains the type (class) of the entities of column indivColumnName.
                    create direct row mapping of entities of column indivColumnName with typeColumnName. **optional**

outputOntoIRI     : output ontology IRI, **required**.
```


### Example
Example ontology, csv file and output ontology after stripping is in 
https://github.com/md-k-sarker/ecii/tree/master/ecii/ecii/src/test/resources/expr_types/strip_down_test directory