Front-end developers need to tell Cloudberry which dataset to query and how the dataset looks like so that it can utilize the Cloudberry optimization techniques.

To do this, send the DDL (Data Definition Language) JSON file to Cloudberry `/admin/register` path by using `POST` HTTP method.
The following page introduces how to write a DDL JSON file and how to send it to Cloudberry. We still use the Twitter data example for illustration, the schema is defined in [Prepare Dataset](https://github.com/ISG-ICS/cloudberry/wiki/prepare-database).

## DDL JSON for Cloudberry
To declare a dataset schema to Cloudberry, write a JSON file including the following components:

* **dataset** : the dataset (table) name in your database.
* **schema** : the schema definition.
* **dimensions** : the columns to do "group by" on. They are usually the x-axis in a visualization figure.
* **Measurements** : the columns to apply the aggregation functions on, such as `count()`, `min()`, `max()`. They can also be used to filter the data but they should not be used as "group by" keys.
* **Primary key** : the primary column name.
* **Time field** : the time column name.

The following JSON request can be used to register the Twitter dataset inside AsterixDB to the middleware.

```json
{
  "dataset":"twitter.ds_tweet",
  "schema":{
  	"typeName":"twitter.typeTweet",
    "dimension":[
      {"name":"create_at","isOptional":false,"datatype":"Time"},
      {"name":"id","isOptional":false,"datatype":"Number"},
      {"name":"coordinate","isOptional":false,"datatype":"Point"},
      {"name":"lang","isOptional":false,"datatype":"String"},
      {"name":"is_retweet","isOptional":false,"datatype":"Boolean"},
      {"name":"hashtags","isOptional":true,"datatype":"Bag","innerType":"String"},
      {"name":"user_mentions","isOptional":true,"datatype":"Bag","innerType":"Number"},
      {"name":"user.id","isOptional":false,"datatype":"Number"},
      {"name":"geo_tag.stateID","isOptional":false,"datatype":"Number"},
      {"name":"geo_tag.countyID","isOptional":false,"datatype":"Number"},
      {"name":"geo_tag.cityID","isOptional":false,"datatype":"Number"},
      {"name":"geo","isOptional":false,"datatype":"Hierarchy","innerType":"Number",
        "levels":[
          {"level":"state","field":"geo_tag.stateID"},
          {"level":"county","field":"geo_tag.countyID"},
          {"level":"city","field":"geo_tag.cityID"}]}
    ],
    "measurement":[
      {"name":"text","isOptional":false,"datatype":"Text"},
      {"name":"in_reply_to_status","isOptional":false,"datatype":"Number"},
      {"name":"in_reply_to_user","isOptional":false,"datatype":"Number"},
      {"name":"favorite_count","isOptional":false,"datatype":"Number"},
      {"name":"retweet_count","isOptional":false,"datatype":"Number"},
      {"name":"user.status_count","isOptional":false,"datatype":"Number"}
    ],
    "primaryKey":["id"],
    "timeField":"create_at"
  }
}
```

The front-end application can send the ddl JSON file to Cloudberry `/admin/register` path by using `POST` HTTP method.
E.g., we can register the previous ddl using the following command line:

```
curl -XPOST -d @JSON_FILE_NAME http://localhost:9000/admin/register
```

*Note*:
Fields that are not relevant to the visualization queries are not required to appear in the schema declaration.

### Data Types

Cloudberry supports the following data types:

* **Boolean** : the same `Boolean` type as in AsterixDB.
* **Number** : a superset to include all `int8`, `int32`, `int64`, `float`, `double` datatypes in AsterixDB.
* **Point** : the same `point` type as in AsterixDB. Currently, we only support geo-location points.
* **Time** : the same `datetime` type as in AsterixDB.
* **String** : same as the `string` type in AsterixDB. It usually is an identity name which is used to do filtering and "group by".
* **Text** : it is the `string` type as in AsterixDB. The attribute has to be a `measurement` and can only be used to do filtering by a full-text search. Usually, it implies there is an inverted-index built on the field.
* **Bag** : the same `set` type as in AsterixDB.
* **Hierarchy** : A synthetic field that defines hierarchical relationships between the existing fields.

#### Pre-defined functions

| Datatype | Filter | Groupby | Aggregation |
|:--------|:-------:|:--------:|--------:|
|Boolean | isTrue, isFalse | self | distinct-count |
|Number  | <, >, ==, in, inRange | bin(scale) | count, sum, min, max, avg |
|Point   | inRange   | cell(scale) | count  |
|Time    | <, >, ==, inRange | interval(x hour) | count |
|String  | contains, matchs, ~= | self | distinct-count, topK |
|Text    | contains  |  |  distinct-count, topK (on word-token result) |
|Bag     | contains  |  |  distinct-count, topK (on internal data) |
|Hierarchy |         | rollup | |