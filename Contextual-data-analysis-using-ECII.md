ECII can generate explanation/rules which can differentiate 2 sets (positive vs negative) of entities. This uses the concept induction algorithm. 

Steps to get explanation from ECII:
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
```

### ECII parameters to run concept induction
```
   -e config_file
    or
   -e -b directory_of_config_files
```

#### Config file options (optional parameters are to tune ECII algorithm):
        // default namespace
        namespace : required 

        // K1/negExprTypeLimit, limit of number of concepts in a negative expression of a hornClause
        conceptLimitInNegExpr : integer, optional, default 3

        // K2/hornClauseLimit
        hornClauseLimit : integer, optional, default 3

        // K3/permutate/combination until this number of objectproperties
        objPropsCombinationLimit: integer, optional, default 3

        // K5 select upto k5 hornClauses to make combination
        hornClausesListMaxSize: integer, optional, default 50

        // K6 select upto k6 candidate classes to make combination
        candidateClassesListMaxSize: integer, optional, default 50

        // declare some prefixes to use as abbreviations
        prefixes : map/dictionary, required 

        // knowledge source definition/owl_file_name
        ks.fileName : string, required

        // reasoner name. possible is hermit and pellet. default is pellet
        reasoner.reasonerImplementation : string, optional, default pellet

        // object properties to consider
        objectProperties : map/dictinary, optional

        // remove common atomic types. Those types appeared in both positive and negative individuals 
        removeCommonTypes: boolean, optional, default true.

        // positive examples
        lp.positiveExamples : array, required
        // negative examples
        lp.negativeExamples : array, required 


## Example of a config file:
    // default namespace
    namespace=http://www.daselab.org/ontologies/ADE20K/hcbdwsu#

    // K1/negExprTypeLimit, limit of number of concepts in a negative expression of a hornClause
    conceptLimitInNegExpr=3

    // K2/hornClauseLimit
    hornClauseLimit=3

    // K3/permutate/combination untill this number of objectproperties
    objPropsCombinationLimit=3

    // K5 select upto k5 hornClauses to make combination
    hornClausesListMaxSize=50

    // K6 select upto k6 candidate classes to make combination
    candidateClassesListMaxSize=50

    // declare some prefixes to use as abbreviations
    prefixes = [ ("ex","http://www.xyz.org/ontologies/ADE20K/hcbdwsu#") ]

    // knowledge source definition
    ks.type = "OWL File"
    ks.fileName = "ade20k_aligned_with_sumo.owl"

    // reasoner
    reasoner.reasonerImplementation=elk

    // object properties
    objectProperties={":imageContains"}

    // atomic types both appeared in positive and negative
    removeCommonTypes=true


    lp.positiveExamples = {"ex:highway_ADE_train_00008988","ex:highway_ADE_train_00008989","ex:highway_ADE_train_00008990","ex:highway_ADE_train_00008991","ex:highway_ADE_train_00008992" }

    lp.negativeExamples = { "ex:airport_terminal_ADE_train_00000001","ex:bathroom_ADE_train_00000006","ex:bedroom_ADE_train_00000192","ex:building_facade_ADE_train_00004593","ex:conference_room_ADE_train_00000570","ex:corridor_ADE_train_00000574","ex:dining_room_ADE_train_00006845","ex:hotel_room_ADE_train_00009520","ex:kitchen_ADE_train_00000594","ex:living_room_ADE_train_00000651","ex:mountain_snowy_ADE_train_00000932","ex:office_ADE_train_00000933","ex:street_ADE_train_00016858", "ex:skyscraper_ADE_train_00000954"}