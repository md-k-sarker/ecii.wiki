ECII algorithm uses several tuning parameters and some required parameters to do data analysis. 
These parameters can be given in configuration file (.config) to the program.

Just write the 
```
parameter=value
``` 
on the config file, optionally with a single line comment. 

**Parameters**

    /**
     * Ecii algorithm version.
     * There are 3 different versions of ecii algorithm
     * V0, V1 and V2.
     * String, Optional, Default: V2
     */
    ECIIAlgorithmVersion

    /**
     * Configuration file path. For concept induction or similarity measurement lot's of settings are required.
     * So those are written in a config file and config file path are given as a parameter to the program.
     * String, Required for single mode. 
     */
    confFilePath

    /**
     * For batch running we can provide the directory of config files  and the system will run for all config files.
     * String, Required for batch mode
     */
    confFileDir

    /**
     * Ontology reasoner name
     * Possible reasoners: hermit, elk, fact, jfact, pellet
     * String, Optional, Default: pellet
     */
    reasonerName

    /**
     * Type of metric to calculate accuracy/score of a solution.
     * Possible metrices: coverage, precision, recall, f_measure, hybrid (precision+recall+f_measure)
     * String, Optional, Default: f_measure
     */
    scoreTypeNameRaw

    /**
     * Ontology path, for batch running it will be different for multiple operation
     * String, Required
     */
    ontoPath

    /*
     * outputResultPath will always be at the same directory of the confFile.
     * String, Optional.
     */
    outputResultPath

    /**
     * Default prefix.
     * String, Required.
     */
    namespace

    /**
     * Default delimeter of ontology entity
     * Only allowables are # (hash), : (colon) or / (slash)
     * Character, Optional, Default #
     */
    delimeterOntoEntityIRI = "#"

    /**
     * Exension of result file.
     * result file for concept induction of similarity measure.
     * String, Optional, Default: _results_ecii_v2.txt
     */
    resultFileExtension = ""

    /**
     * Whether to remove those atomic types which appeared in both positive and negative inidviduals.
     * Also named as K7
     * Boolean, Optional, Default: true
     */
    removeCommonTypes

    /**
     * Remove common types from only pos or neg subset.
     * If the concept covers more individuals from positive side than negative side then it will remove the concept from negative side.
     * else from positive side.
     * removeCommonTypes: must also be true to activate this one
     * Boolean, Optional, Default: true
     */
    removeCommonTypesFromOneSideOnly

    /**
     * Number of allowable atomic concepts in the negative expression of a hornClause
     * Limits the number of concepts in negative/disjunction part of hornClause
     * Also named as K1
     * Integer, Optional, Default: 2
     */
    conceptLimitInNegExpr

    /**
     * Number of allowable hornClause inside of a candidateClass.
     * Also named as K2
     * Integer, Optional, Default: 2
     */
    hornClauseLimit

    /**
     * Use this number of objectproperties in a single solution If we have more than 1 then it
     * will combine those objectProperties to make a solution.
     * Specifically it determines how many candidateClass will be in a single solution.
     * 
     * If we have it's value is more than 1, we may get solution like:
     *      ∃ :imageContains.((:Artifact ⊓ ¬ (:Substance) ⊓ (:Artifact ⊓ ¬ (:Plant)))
     * Setting this to 1 will fix this kind of problem
     * Also named as K3.
     * Integer, Optional, Default: 1
     */
    objPropsCombinationLimit

    /**
     * Limit the number of atomic concepts in the positive expression of a hornClause
     * it can be called as directTypeLimit or conceptLimitInPosExpr.
     * Also named as K4.
     * ecii-v0: not used.
     * ecii-v2: being used.
     * Integer, Optional, Default: 2
     */
    conceptLimitInPosExpr

    /**
     * Whether to limit the positive types or not.
     * After limiting the posTypes we will only use the limited number of posTypes and not the all posTypes.
     * Boolean, Optional, Default: False
     */
    limitPosTypes

    /**
     * Select these numbers of top performing positiveClasses (for a single objProperty), from the list of positiveClasses (if more exist)
     * 
     * It will be activate if and only if limitPosTypes == True
     * 
     * After limiting the posTypes we will only use these number of posTypes and not the all posTypes.
     * So the accuracy may decrease, as we are not using all posTypes, only a subset of them,
     * which essentially making some individuals uncoverable (individual not having any covering types in the posTypes list)
     * 
     * If we have m objectPorperty it will keep m*n posTypes.
     * 
     * We use these to make the positive expression of hornClause.
     * --Size of combination would be (m*n)Cr or (m*posClassListMaxSize)--C--conceptLimitInPosExpr
     * 
     * Also named as K9
     * Integer, Optional, Default 20
     */
    posClassListMaxSize

    /**
     * Whether to limit the negative types or not.
     * After limiting the negTypes we will only use the limited number of negTypes and not the all negTypes.
     * Boolean, Optional, Default: False
     */
    limitNegTypes

    /**
     * Select these numbers of top performing negativeClasses (for a single objProperty), from the list of negativeClasses (if more exist)
     * 
     * It will be activate if and only if limitNegTypes == True
     * 
     * After limiting the negTypes we will only use these number of negTypes and not the all negTypes.
     * So the accuracy may decrease, as we are not using all negTypes, only a subset of them,
     * which essentially making some individuals uncoverable (individual not having any covering types in the negTypes list)
     * 
     * If we have m objectPorperty it will keep m*n negTypes.
     * 
     * We use this combination to make the negative expression of hornClause.
     * size would be nCr or negClassListMaxSize--C--conceptLimitInNegExpr
     * 
     * Also named as k10
     * Integer, Optional, Default: 20
     */
    negClassListMaxSize

    /**
     * Select these numbers of top performing hornClauses, to combine them in candidateClasses
     * size would be nCr or hornClausesListMaxSize--C--hornClauseLimit
     * Also named as K5
     * Integer, Optional, Default: 10
     */
    hornClausesListMaxSize

    /**
     * Select these numbers of top performing candidateClasses, to combine them in candidateSolution
     * size would be nCr or candidateClassesListMaxSize--C--objPropsCombinationLimit
     * Also named as K6
     * Integer, Optional, Default: 10
     */
    candidateClassesListMaxSize

    /**
     * Validate the accuracy of top n solutions by reasoner upto this number of solutions
     * Also named as k8
     * Integer, Optional, Default: 0
     */
    validateByReasonerSize

    /**
     * To sort the solution whether use length from small to large or large to small.
     * If true, use small to large, if false use large to small
     * Boolean, Optional, Default: false
     */
    ascendingOfStringLength

    /**
     * When printing solutions, use rdfs:label annotations instead of name.
     * if no rdfs label is given, it will prthe gerShortNameWithPrefix
     * If this is true, it will override the gerShortNameWithPrefix options, will just prthe rdfs label.
     * Boolean, Optional, Default: false
     */
    printLabelInsteadOfName = false

    /**
     * Run mutiple operations in batch or a single operation
     * Will be overridden by program parameter -b or .config
     * Boolean, Optional, Default: false
     */
    batch

    /**
     * Run all the config files in this directory.
     * It is required when batch operation is prescribed
     * String, Required when batch is ture.
     */
    batchStartingPath

    /**
     * Whether to measure the parwise similarity or not.
     * Will be overridden by the program parameter -m or -e
     * Boolean, Optional, Default: false
     */
    runPairwiseSimilarity = false
    
    /**
    * Ontology (knowledge graph/background information) file path.
    * .owl or .xml file is acceptable. 
    * string, Required
    */
    ks.fileName

    /**
    * Set of positive entities/examples.
    * Example: lp.positiveExamples = {"http://www.xyz.com#entity1","http://www.xyz.com#entity2"}
    * Array, Required
    */
    lp.positiveExamples

    /**
    * Set of negative entities/examples.
    * Example: lp.positiveExamples = {"http://www.xyz.com#entity3","http://www.xyz.com#entity4"}
    * Array, Optional
    */
    lp.negativeExamples

    /**
    * Object properties to consider
    * If starts with delimiter, full name will be namespace+objectProperty, 
    * otherwise, it will use the given name.
    * Example: objectProperties = {":imageContains"}
    * 
    * Set (array), Optional
    */
    objectProperties

    /**
     * Experimental
     *
     * This filters the posTypes. It keeps only those postypes which covers at-least n individuals,
     * where n = posTypeMinCoverIndivsSize
     *
     * Only applies to ecii-v2
     *
     * If total positive individual is less than the provided value it will take the
     * minimum of half of the positive individual size or provided value.
     * posTypeMinCoverIndivsSize = Math.min(posTypeMinCoverIndivsSize, number_of_positive_individuals/3)
     *
     * Integer, Optional, Default: 1
     */
    posTypeMinCoverIndivsSize = 1

    /**
     * Experimental
     *
     * This filters the negTypes. It keeps only those negTypes which covers at-least n individuals,
     * where n = negTypeMinCoverIndivsSize
     *
     * Only applies to ecii-v2 
     *
     * If total negative individual is less than the provided value it will take the 
     * minimum of half of the positive individual size or provided value.
     * negTypeMinCoverIndivsSize = Math.min(negTypeMinCoverIndivsSize, number_of_negative_individuals/2)
     * Integer, Optional, Default: 1
     */
    negTypeMinCoverIndivsSize = 1


> N.B: Config file parsing is done by Java.util.properties, which does not accept multiline comment, weird!!
