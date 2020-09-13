Using ECII we can combine multiple ontologies into a single ontology.

We can combine all ontologies of a directory. 
Currently only .rdf or .owl file is searched for ontology.

### ECII parameters to combine ontology
#### Parameter to combine all ontologies of a directory 
```
-c [inputOntologiesDirectory, outputOntologyIRI]
```
This will combine all the ontologies of the inputOntologiesDirectory, and
save the output ontology as combined.owl on the inputOntologiesDirectory
directory.

#### Details of the parameters:
```
-c                       : direct ecii to combine ontology.
                           Required.
inputOntologiesDirectory : directory where the input ontologies are kept.
                           Required.
outputOntologyIRI        : output ontology IRI, optional. 
                           if this is not-given/null then IRI will be taken  
                           from the last ontology. As visiting path in java  
                           is not in any specific order, last ontology is  
                           also random, so as the outputOntologyIRI.
                           Optional.
```

Example
Input ontologies, output ontology after combining is in 
https://github.com/md-k-sarker/ecii/tree/master/ecii/ecii/src/test/resources/expr_types/onto_combiner_test 
directory


#### Future plan
We have plan to combine specific ontologies of a directory, by searching the .owl files
```
-c [outputPath, traversingRootPath, csvPath, csvColumnName, fileExtensionToSearch, 
    useFileNameExtender, fileNameExtender]

outputPath               : where the combined ontology will be saved.
                           Required.
traversingRootPath       : parent directory for all input ontology. Ontology can  
                           be in nested folder.
                           Required.
csvPath                  : path of the csv file.
                           Required.
csvColumnName            : Header/Column name for the input ontologies. Entities 
                           of this column (along with some modification) will be 
                           searched for the ontology names.
                           Required. 
fileExtensionToSearch    : file extension to search, for example .jpg, .png etc. 
                           Required.
useFileNameExtender      : Should ecii extend the file name. Boolean.
                           Required.
fileNameExtender         : extend the given filename with this name to search for the 
                           ontology file.
                           For example, we may have file name as ADE_train_00012016.jpg 
                           and we are looking for the corresponding 
                           ADE_train_00012016_mapped_with_wiki.owl ontology file, this 
                           will be _mapped_with_wiki. 
                           Required, if useFileNameExtender is true. 
                       
```