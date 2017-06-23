@sicong
# How to start sparksql?
## 1. To check if these changes have been made or not
change neo/conf/application.conf 
`asterixdb.lang = sparksql`

change project/commons.scala
**add** `dependencyOverrides ++= Set("com.fasterxml.jackson.core" % "jackson-databind" % "2.6.7") `
in playSettings

change project/dependencies.scala
**add** `"org.apache.spark" % "spark-core_2.11" % "2.1.0",`
    `"org.apache.spark" % "spark-sql_2.11" % "2.1.0",`
in zionDependencies

change neo/app/controller/Cloudberry.scala

**add** `case "sparksql" => (new SparkConn(url = "local[4]"), SparkSQLGenerator)`
in config.AsterixLang match

## 2. How to test it?
first `compile: sbt "project neo" "run"`

Then open `localhost:9000` in browser

`curl -H "Content-Type: application/json"   -XPOST -d @TestJsonFilePath http://localhost:9000/berry`


_Just be careful that Sparksql's table name does not support name with dot('.') inside the name._


# How to ingest TwitterData?
Currently, sparksql does not support dynamical ingest new data into the original data set. To add the dataset into sparksql, just add the path of json data.

`val testDF = spark.read.schema(schema).json(path)`

If you data format is parquet, 

`val testDF = spark.read.parquet(path)`