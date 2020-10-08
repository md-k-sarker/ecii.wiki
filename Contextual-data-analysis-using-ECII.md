ECII can generate explanation/rules which can differentiate 2 sets (positive vs negative) of entities. This uses the concept induction algorithm. 

### Steps to get explanation from ECII:
1. Create ontology (knowledge graph) of each images, using the attributes of the images. Follow the instructions: 
https://github.com/md-k-sarker/ecii/wiki/Create-Ontology-or-Knowledge-Graph

2. Combine the newly create ontologies into a single ontology. Follow the instructions:
https://github.com/md-k-sarker/ecii/wiki/Combine-Ontology

3. Map the newly created ontology entities with the domain-knowledge entity. 
    1. Select a domain-knowledge: Domain-knowledge is the background information where we have the extra information we want know. ECII system will use this domain-knowledge to produce various description of the positive set of the data. Domain-knowledge can be any real world information serialized into OWL/XML format. Example of domain-knowledge SUMO ontology, Wikipedia category hierarchy, DBpedia, YAGO etc.  

    2. Map the entity: There are many mapping options between the entities of your newly created ontology and the domain-knowledge. It's a big area of research, some helpful link to investigate further: https://medium.com/@adriensieg/text-similarities-da019229c894, http://www.ontologymatching.org/ 

        1. ECII has the default implementation of Levenshtein distance (same string) to map the entities. Combine your newly created ontology with the domain knowledge ontology, same as step 2. This will produce a single big ontology. 
Be careful to look on the full-name of the entities. For example, http://www.abc.org#person is not the same entity as http://www.xyz.org#person. 

4. Run the ECII system (concept induction):
``` 
    Input: Ontology, positive entities, negative entities (negative is Optional).
    Output: List of descriptions of positive entities.
    Assertion: All positive and negative entities must exist in the ontology.

    ECII takes a file (.config) as input. All the parameters should be written on the .config file. 
    ECII will generate the results on the directory where .config file exist.
```

### ECII parameters to run concept induction
ECII can run in 2 modes, either for single data analysis or multiple different data analysis.
#### Single execution
```
   -e config_file
```    
#### Batch execution
```
   -e -b directory_of_config_files
```

### Config file required parameters 

    // default namespace
    namespace : string, required 

    // declare some prefixes to use as abbreviations
    prefixes : map/dictionary, required 

    // knowledge source definition/owl_file_name
    ks.fileName : string, required

    // positive examples
    lp.positiveExamples : array, required


#### To consider object properties and negative individuals ECII also needs these parameters
    // object properties to consider
    objectProperties : map/dictinary, optional

    // negative examples
    lp.negativeExamples : array, optional 

#### To see all the tuning parameters visit: https://github.com/md-k-sarker/ecii/wiki/ECII-parameters

> N.B: ECII parameters default value may not be suitable for your case. Try to change the values and see the results.

