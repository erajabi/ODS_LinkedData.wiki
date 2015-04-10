# Welcome to the ODS_LinkedData wiki! 

Open Discovery Space aggregated a large number of eLearning metadata, which were in IEEE LOM standard. We exposed all the ODS metadata as Linked Data in the following step:

## Converting the XML files into RDF
We wrote a JAVA program to read the final ODS metadata files one by one and convert it to RDF using an instruction which is available at [here](http://data.opendiscoveryspace.eu/ODS_LOM2LD/ODS_SecondDraft.html). According to the mentioned instruction, we created an ontology, at [here](http://data.opendiscoveryspace.eu/lom_ontology_ods.owl#), and exposed the most important elements as RDF using Java libraries (Jena). 
## Dividing the final RDF dump into chunks
## Importing the RDF chunks into a triple store