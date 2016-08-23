Wiki Page Author: Monique Moledo

## Zion Implementation

It is composed for the following packages: 

+ actor: Using the `Actor` model, it manages the views, interpret and send query requests.
+ asterix: Handles AsterixDB connections and posts requests to Asterix.
+ common: Configuration file (Asterix URL, timeouts)
+ model: Data model to support the Actor model
  * actor:
  * datastore:
  * impl: Implementation of AQL model.<br/><br/>
     -`AQLGenerator`: It parses a Query calling `generate` function that returns the correspondent AQL query, with some syntax validation. Using `AQLFuncVisitor` to handle functions such as relations(contains, in) and aggregations(count, min, max). [Reference 3](#references-)<br/><br/>
     -`JSONParser`: It parses a given Query to and from a JSON record, so it can be stored and retrieved from Asterix. [Reference 1, 2](#references-) <br/><br/>
     -`DataSetInfo`: It is dataset metadata and it can be serialized/deserialized to a JSONRecord. So it can be stored in order to keep track of the created and uptaded views and later reuse it. [Reference 1, 2](#references-).<br/><br/>
     -`TwitterDataStore`: Twitter Schema information. <br/><br/>

  * schema: Schema model: Query, Schema, Functions types. [Reference 2](#references-)

+ test: [Reference 4](#references-)
+ resources: JSON AQL examples

### References: <br/>
1. JSON Serializer / Deserializer: https://www.playframework.com/documentation/2.5.x/ScalaJsonCombinators#JSON-Reads/Writes/Format-Combinators <br/>
2. Query Model Doc: https://docs.google.com/document/d/1-xTBxdIg_y_nHMpztZdEG3i_IOpeKhwIT6UQJVDL0UM/edit?usp=sharing<br/>
3. AsterixDB doc (AQL language): https://ci.apache.org/projects/asterixdb/aql/manual.html<br/>
4. Test cases: https://twitter.github.io/scala_school/specs.html<br/>

