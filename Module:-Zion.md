Wiki Page Author: Monique Moledo

## Zion Implementation

It is composed for the following packages: 

+ actor: Using the `Actor` model, it manages the views, interpret and send query requests.
+ asterix: Handles AsterixDB connections and posts requests to AsterixDB.
+ common: Configuration file (Asterix URL, timeouts)
+ model: Data model
  * actor:
  * datastore:
  * impl: Implementation of Query model.<br/><br/>
     -`AQLGenerator`: It parses a Query by calling `generate` function that generates a correspondent AQL query with some syntax validation. It uses `AQLFuncVisitor` util to handle functions such as relation functions(e.g., contains, in) and aggregation functions(e.g., count, min, max). [Reference 3](#references-)<br/><br/>
     -`JSONParser`: It parses a given Query to a JSON record. In addition, because query is part of the `DataSetInfo` which requires to be serialized and deserialized to and from AsterixDB, we also implement the write interface which can convert a Query back to JSONRecord. [Reference 1, 2](#references-) <br/><br/>
     -`DataSetInfo`: It is the dataset metadata that contains Schema, CreateQuery(if it is a view), statistical information(e.g., creation time, update time, cardinality). We implemented the corresponding JSON Formater to s erialize/deserialize a dataSetInfo to/from a JSONRecord, so it can be stored into AsterixDB. [Reference 1, 2](#references-).<br/><br/>

  * schema: Schema model: Query, Schema, Functions types. [Reference 2](#references-)

+ test: [Reference 4](#references-)
+ resources: JSON AQL examples

### References: <br/>
1. JSON Serializer / Deserializer: https://www.playframework.com/documentation/2.5.x/ScalaJsonCombinators#JSON-Reads/Writes/Format-Combinators <br/>
2. Query Model Doc: https://docs.google.com/document/d/1-xTBxdIg_y_nHMpztZdEG3i_IOpeKhwIT6UQJVDL0UM/edit?usp=sharing<br/>
3. AsterixDB doc (AQL language): https://ci.apache.org/projects/asterixdb/aql/manual.html<br/>
4. Test cases: https://twitter.github.io/scala_school/specs.html<br/>

