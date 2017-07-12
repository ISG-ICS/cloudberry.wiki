# SQL vs Spark SQL
## Schema for SQL:

CREATE TABLE `twitter_ds_tweet` (  

`create_at` datetime DEFAULT NULL,  

`id` bigint(20) NOT NULL,  

`text` varchar(255) DEFAULT NULL,  

`in_reply_to_status` bigint(4) DEFAULT NULL,  

`in_reply_to_user` bigint(4) DEFAULT NULL,  

`favorite_count` int(11) DEFAULT NULL,  

`retweet_count` int(11) DEFAULT NULL,  

`lang` tinytext,  

`is_retweet` tinyint(4) DEFAULT NULL,  

`user` json DEFAULT NULL,  

`place` json DEFAULT NULL,  

`geo_tag` json DEFAULT NULL,  

`hashtags` json DEFAULT NULL,  

PRIMARY KEY (`id`)

) ENGINE=InnoDB DEFAULT CHARSET=utf8

### Data Structure:

- nested data:

  - SQL: Store `user`,`place`, `geo_tag` as JSON object, which can be called with: fieldName->"$.subFieldName".
  - Spark SQL: Store above fields as nested JSON, called with: fieldName.subFieldName.

- datetime: 

  - SQL: "2016-01-01 00:00:00.000".
  - Spark SQL: "2016-01-01T00:00:00.000Z".

- boolean:

  - SQL: tinyint
  - Spark SQL: boolean (false/true)

- geo_coordinates:

  - SQL: linestring(1 1,4 4)
  - Spark SQL: rectangle(1,1 4,4)`

- arrays:

  - SQL: There are no arrays in SQL. Here we stored arrays as JSON object and displays as array: ["tag1", "tag2"]. 

    To extract or search elements, use JSON_EXTRACT(),  JSON_SEARCH(),  JSON_CONTAINS().

  - Spark SQL: Stored as array object and displays as {{"tag1", "tag2"}}

## Query:

- Function calls: 

  e.g. calling sec() on `create_at` (type datetime) differs:

  - SQL: <strong>second(t.\`create_at`)</strong>
  - Spark SQL: \`sec\`(t.\`create_at`) , with quotations on functions name.

- Function of <strong>lateral view explode('field')</strong>：

  - SQL: Not allowed, have to create another table 'hashtag' and join them.
  - Spark SQL: lateral view explode(t.`hashtags`) tab as `hashtag`

- Calling nested data structure:

  - SQL: <strong>fieldName -> "$.subFieldName"</strong>.
  - Spark SQL: fieldName.subFieldName.

- Insert / Create option:

  // TODO 

### Examples:

- Group by second

  - SQL

  ```
  select second(t.`create_at`) as `sec`,count(*) as `count`
  from twitter_ds_tweet t
  group by second(t.`create_at`)
  ```

  - Spark SQL

  ```
  select `sec`(t.`create_at`) as `sec`,count(*) as `count`
  from twitter_ds_tweet t
  group by `sec`(t.`create_at`)
  ```

- A text contain + time + geo id set filter and group by hashtags

  - SQL:

  ```
  select `hashtag` as `hashtag`,count(*) as `count`
  from twitter_ds_tweet t
  where t.`hashtag` is not null 
  and lower(t.`text`) like '%zika%' 
  and lower(t.`text`) like '%virus%' 
  and t.`create_at` >= '2016-01-01T00:00:00.000Z' 
  and t.`create_at` < '2016-12-01T00:00:00.000Z' 
  and t.`geo_tag`->"$.stateID" in ( 37,51,24,11,10,34,42,9,44 )
  group by `hashtag`
  order by `count` desc
  limit 10
  ```

  - Spark SQL:

  ```
  select `hashtag` as `hashtag`,count(*) as `count`
  from twitter_ds_tweet t
  lateral view explode(t.`hashtags`) tab as `hashtag`
  where t.`hashtags` is not null 
  and lower(t.`text`) like '%zika%' 
  and lower(t.`text`) like '%virus%' 
  and t.`create_at` >= '2016-01-01T00:00:00.000Z' 
  and t.`create_at` < '2016-12-01T00:00:00.000Z' 
  and t.`geo_tag`.`stateID` in ( 37,51,24,11,10,34,42,9,44 )
  group by `hashtag`
  order by `count` desc
  limit 10
  ```

## Other Problems

- Missing data and JOIN part untested yet

  - Filed: Coordinates


  - Table: twitter.US_population
  - Table: twitter.US_literacy