
# DATASETS Class.

The Dataset Class handles all related to MODEL part of the Algorithm and is able to read the files, create models of the files, write the models in other formats and do SPARQL query in the data contained in the file.

The data sources and management of the data is supported in the FRAMEWORK APACHE JENA. (https://jena.apache.org/)
which is a free and open source Java framework for building semantic web and Linked Data applications. The framework is composed of different APIs interacting together to process RDF data. 

## FUNCTIONS IN DATASETS.

### create_model(String filename): 

Returns a model based in the file that is located in the parameter Filename.
 
### load_model_file(Model model,String fileName,String format)

Loads in a file the model in certain format (TURLTE,RDF/XML,RDF/JSON...).

### get_properties(Model model, int type_property)

Returns a list of arrays of strings with all the properties of the file.
 
### sparql_query_property(Model model,String[] propertyArray)

Returns a list of arrays of strings with the values of the properties selected. This values are returned by a SPARQL query.

