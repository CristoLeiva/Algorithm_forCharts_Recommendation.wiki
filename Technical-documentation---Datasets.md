
## DATASETS Class.

The Dataset Class handles all related to MODEL part of the Algorithm and is able to read the files, create models of the files, write the models in other formats and do SPARQL query in the data contained in the file.

This class is supported in the FRAMEWORK JENA. (https://jena.apache.org/)

## FUNCTIONS IN DATASETS.

### create_model(String filename) Model 
### load_model_file(Model model,String fileName,String format)
### List<String[]> get_properties(Model model, int type_property)
### String get_datatype(RDFNode object)
### List<String[]> sparql_query_property(Model model,String[] propertyArray)


