Wiki Page Author: Monique Moledo

## Zion Implementation

It is composed for the following packages: 

+ actor: Using the `Actor` model, it manages the views, interpret and send query requests.
+ asterix: Handles AsterixDB connections and posts requests to Asterix.
+ common: Configuration file (Asterix URL, timeouts)
+ model: Data model to support the Actor model
  * actor:
  * datastore:
  * impl: Implementation of AQL model. <br/>
   -`AQLFuncVisitor`: Implements the model for functions that may appear in AQL resquests (relations, aggregations). Reference 3<br/>
     e.g. `(Aggregate Function: count, Field: user_id)` -> `validate(field.datatype = Number)` -> `return "count($t.user_id)`""
     <br/><br/>
   -`AQLGenerator`: It parses Query into AQL queries and views, with some syntax validation. Reference 3<br/>
     e.g.: `Query(TwitterDataSet, filter, group, ...)` -> `"for $t in dataset twitter.ds_tweet where .. group by ...`"<br/><br/>
   -`DataSetInfo`: It models dataset metadata and parses it from and to a JSONRecord. So it can be stored and be used in order to keep track of the created and uptaded views, then knowing which views were created they can be revisited even if the system was shut down. Reference 1, 2.<br/>
     e.g.: `DataSetInfo(dataset, Schema, interval, Stats(createTime, lastModifyTime,...)) <-> "{"name": "twitter.ds_tweet","schema": {...},"dataInterval": {...},"stats": {...}}" `<br/><br/>
   -`JSONParser`: It parses a query from and to a JSON record so it can be stored and recovered from Asterix. Reference 1, 2<br/>
    e.g.: `Query(TwitterDataSet, filter, select, ...) <-> "{"dataset": "twitter.ds_tweet","filter": {...},"select" : {..}}"`
    <br/><br/>
    -`TwitterDataStore`: Twitter Schema information. <br/><br/>

  * schema: Schema model: Query, Schema, Functions types. [[Reference 2|### References]] 

+ test: Reference 4
+ resources: JSON AQL examples

### References: <br/>
1. JSON Serializer / Deserializer: https://www.playframework.com/documentation/2.5.x/ScalaJsonCombinators#JSON-Reads/Writes/Format-Combinators <br/>
2. Query Model Doc: https://docs.google.com/document/d/1-xTBxdIg_y_nHMpztZdEG3i_IOpeKhwIT6UQJVDL0UM/edit?usp=sharing<br/>
3. AsterixDB doc (AQL language): https://ci.apache.org/projects/asterixdb/aql/manual.html<br/>
4. Test cases: https://twitter.github.io/scala_school/specs.html<br/>

