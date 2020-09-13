Using ECII we can combine multiple ontologies into a single ontology.

We can combine all ontologies of a directory. 
Currently only .rdf or .owl file is searched for ontology.

### ECII parameters to combine ontology
#### Combine all ontologies of a directory 
```
-c [inputOntologiesDirectory, outputOntologyIRI]
```

#### Details of the parameters:
```
-c                       : direct ecii to combine ontology
inputOntologiesDirectory : directory where the input ontologies are kept
outputOntologyIRI        : output ontology IRI, optional. 
                           if this is not-given/null then IRI will be taken  
                           from the last ontology. As visiting path in java  
                           is not in any specific order, last ontology is  
                           also random, so as the outputOntologyIRI.
```

Example
Input ontologies, output ontology after combining is in 
https://github.com/md-k-sarker/ecii/tree/master/ecii/ecii/src/test/resources/expr_types/onto_combiner_test 
directory


#### Future plan
We have plan to combine specific ontologies of a directory, by searching the .owl files
```
-c [outputPath, traversingRootPath, csvPath, csvColumnName, useFileNameExtender, fileNameExtender]

outputPath               : where the combined ontology will be saved.
traversingRootPath       : parent directory for all input ontology. Ontology can  
                           be in nested folder.
csvPath                  : path of the csv file.
csvColumnName            : Header/Column name for the input ontologies. Entities of 
                           this column will be the ontology names.
useFileNameExtender      : Should ecii extend the file name. Boolean. 
```