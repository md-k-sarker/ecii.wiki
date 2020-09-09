Sometimes it's needed to create ontology on the fly to do the data analysis. 

Let's see how we can easily create an ontology from raw text.

We want to analyze [ADE20K](https://groups.csail.mit.edu/vision/datasets/ADE20K/) data. 
Take an example of a [mountain](http://groups.csail.mit.edu/vision/datasets/ADE20K/browse.php/?dirname=training/m/mountain/)
 picture from that dataset. 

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


From there, we want to create individuals of sky, mountain, snow, etc. 
and also assert that their types. 

ECII can create those entities automatically. 
For that, we need to put this information in a CSV file. 
See the create CSV [file](https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027.csv)
 from this example.

ECII parameter to create ontology:

```-o [entityCsvFilePath, entityColumnName, usePrefixForIndivCreation, 
       indivPrefix, assignTypeUsingSameEntity, ontoIRI, 
       providingEntityFullName, delimiter]

entityCsvFilePath         : path of the CSV file, required.
entityColumnName          : header name of the column of csv file, required.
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
``` 

We can give the parameters as:
```-o examples/images/ADE_train_00012027.csv Raw_name true indiv_ 
      true http://www.daselab.org/test false #```

This will create individuals and concepts as:
```http://www.daselab.org/test#indiv_mountain 
                 rdf:type 
                 http://www.daselab.org/test#mountain```
and others...

[Download](https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027.owl) 
this ontology and play with it.

Visualization of this ontology:
<div align="center">
    <img src="https://github.com/md-k-sarker/ecii/blob/master/examples/images/ADE_train_00012027-owl-visualization.png"
     alt="ADE_train_00012027-owl-visualization" width="50%" width="auto">
</div>