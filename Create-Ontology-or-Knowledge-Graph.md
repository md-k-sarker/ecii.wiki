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
individual of category mountain. From ontological point of view, it is  
`indiv_mountain is an entity and indiv_mountain has type mountain.`  
Here prefix indiv_ is just shown to differentiate the individual and  
their type.  

ECII can create those entities automatically. For that, we need to keep the  
entity information in a CSV file. See the [CSV file created](https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027.csv)  
from this example.

ECII parameter to create ontology:
Just entity and their type:
```
-o [entityCsvFilePath, entityColumnName, usePrefixForIndivCreation, 
       indivPrefix, assignTypeUsingSameEntity, ontoIRI, 
       providingEntityFullName, delimiter]
```

Entity, their type and object-property
```
-o [entityCsvFilePath, indivColumnName, typeColumnName,  
       usePrefixForIndivCreation, indivPrefix, ontoIRI,  
       providingEntityFullName, delimeter, objPropName]

```

Details of the parameters:
```
entityCsvFilePath         : path of the CSV file, required.
entityColumnName          : header/column name of the entity column of csv file, required.
indivColumnName           : header/column name of the individual column of csv file,
                            required. This is same as entityColumnName when entity  
                            creation only option is used. 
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
objPropName               : Name of the object-property. For example, imageContains.

``` 

We can now give the parameters to ecii as:
```
-o examples/images/ADE_train_00012027.csv Raw_name true 
indiv_ true http://www.daselab.org/test false # 
```

This will create individuals and concepts as:
```
http://www.daselab.org/test#indiv_mountain rdf:type http://www.daselab.org/test#mountain
```
and all others...

[Download](https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027.owl) 
this ontology and play with it.

Visualization of this ontology:
<div align="center">
    <img src="https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027-owl-visualization.png"
     alt="ADE_train_00012027-owl-visualization" width="90%" width="auto">
</div>