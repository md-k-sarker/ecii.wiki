## Text to Ontology
Let's see how we can easily create an ontology from raw text.

Take an example of a [mountain](http://groups.csail.mit.edu/vision/datasets/ADE20K/browse.php/?dirname=training/m/mountain/) 
picture from the [ADE20K](https://groups.csail.mit.edu/vision/datasets/ADE20K/) dataset. 

<div align="center">
    <img src="https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027.jpg"
     alt="ADE_train_00012027.jpg" width="50%" width="auto">
</div>


This image has [attributes](https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027_atr.txt): 
| Object ID | Part level  | Hidden | Wordnet name | Raw name |
| ---------- | ----------- | ------ | ----------- | --------- |
| 001 | 0 | 0 | sky | sky | 
| 002 | 0 | 0 | mountain, mount | mountain | 
| 003 | 0 | 0 | earth, ground | ground | 
| 004 | 0 | 0 | snow | snow | 
| 005 | 0 | 0 | snow | snow | 
| 006 | 0 | 0 | snow | snow | 


We want an ontology to describe the attributes of this image.  
That means we need to create individuals of sky, mountain, snow, etc. and  
also assert their types. A specific example, we want to say there exists an  
object of category mountain. From ontological point of view, it is  
`indiv_mountain is an entity and indiv_mountain has type mountain.`  
Here prefix indiv_ is just shown to differentiate the individual and  
their type.  

ECII can create those entities automatically. For that, we need to keep the  
entity information in a CSV file. See the [CSV file created](https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027.csv)  
from this example.

### ECII parameter to create ontology:
ECII can create single ontology for each csv file or multiple ontology (1 ontology per row) based on the given arguments.
### 1 ontology from 1 csv file
#### Just entity and their type:
```
-o [entityCsvFilePath, entityColumnName, usePrefixForIndivCreation, 
       indivPrefix, assignTypeUsingSameEntity, ontoIRI, 
       providingEntityFullName, delimiter]
```

#### Entity, their type and object-property
```
-o [entityCsvFilePath, indivColumnName, typeColumnName,  
       usePrefixForIndivCreation, indivPrefix, ontoIRI,  
       providingEntityFullName, delimeter, objPropName]

```

### Multiple ontolgies from 1 csv file (1 ontology per row)
```
-o [entityCsvFilePath, rowIdColumnName, indivColumnName, separator,   
       usePrefixForIndivCreation, indivPrefix, ontoIRI,  
       providingEntityFullName, delimeter, objPropName]
```


#### Details of the parameters:
```
entityCsvFilePath         : path of the CSV file, required.
entityColumnName          : header/column name of the entity column of csv file, required.
indivColumnName           : header/column name of the individual column of csv file,
                            required. This is same as entityColumnName when the 'entity  
                            creation only' option is used. 
rowIdColumnName           : row ID of the column, this column contains the individual names in each row. 
typeColumnName            : header/column name of the types column of csv file,
                            required. Number of row for this column must be same,  
                            with number of row of indivColumnName column. 
usePrefixForIndivCreation : boolean, true or false, required.
indivPrefix               : if usePrefixForIndivCreation is true then it's 
                            required, otherwise it's optional.
assignTypeUsingSameEntity : boolean, true or false, required. If this is true, 
                            then it will also assign the type of the newly
                            created entity.
ontoIRI                   : IRI of the ontology, required.
providingEntityFullName   : boolean, true or false, required. If true, 
                            then entity name will not use the ontoIRI 
                            as prefix.
                            otherwise will use the ontoIRI as prefix.
delimeter                 : character between the prefix and suffix of the 
                            entity name.
separator                 : character to separate multiple individuals, where each 
                            individual will be used as object of the triple 
                            rowID----objectProperty----object
objPropName               : Name of the object-property. For example, imageContains.

``` 

## Entity and their type only
If we want to create only entity and their type, we can give the parameters to ecii as:
```
-o examples/images/ADE_train_00012027.csv Raw_name true 
indiv_ true http://www.daselab.org/test false # 
```

This will create axioms related to mountain as:
```
    <owl:Thing rdf:about="http://www.daselab.org/test#indiv_mountain">
        <rdf:type rdf:resource="http://www.w3.org/2002/07/owl#NamedIndividual"/>
        <rdf:type rdf:resource="http://www.daselab.org/test#mountain"/>
    </owl:Thing>
    
```
and all others. [Download](https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027.owl) 
this ontology and play with it.


## Entity, their type and object-property
What if we want to say that, this image has mountain object and that object  
is of type mountain, we need to create some axioms manually. 
ECII can create these axioms automatically.
```
-o /examples/images/ADE_train_00012027.csv Raw_name Type_name  
true indiv_ http://www.daselab.org/test false # imageContains
```

This will create axioms related to mountain as:
```
    <owl:NamedIndividual rdf:about="http://www.daselab.org/test#ADE_train_00012027">
        <imageContains rdf:resource="http://www.daselab.org/test#indiv_ground"/>
        <imageContains rdf:resource="http://www.daselab.org/test#indiv_mountain"/>
        <imageContains rdf:resource="http://www.daselab.org/test#indiv_sky"/>
        <imageContains rdf:resource="http://www.daselab.org/test#indiv_snow"/>
    </owl:NamedIndividual>

    <owl:Thing rdf:about="http://www.daselab.org/test#indiv_mountain">
        <rdf:type rdf:resource="http://www.w3.org/2002/07/owl#NamedIndividual"/>
        <rdf:type rdf:resource="http://www.daselab.org/test#Mountain"/>
    </owl:Thing>

```
and others. [Download](https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027_with_obj_prop.owl) 
this ontology and play with it.