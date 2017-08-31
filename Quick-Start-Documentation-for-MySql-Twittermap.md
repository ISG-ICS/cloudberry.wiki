## Setup TwitterMap Using Cloudberry and MySqlDB

![https://github.com/hh1680651/cloudberry/blob/new-master/mysql-framework.png](https://github.com/hh1680651/cloudberry/blob/new-master/mysql-framework.png)

#### **Step 1:** Follow the instructions on this [`page`](http://www.scala-sbt.org/release/docs/Setup.html) to install [sbt](http://www.scala-sbt.org/release/docs/Setup.html).

#### **Step 2**: Clone Cloudberry codebase from github.

```
~> git clone https://github.com/ISG-ICS/cloudberry.git
```

Suppose the repository is cloned to the folder `~/cloudberry`.

#### **Step 3:** Ingest sample tweets (about 47K) data into MySqlDb.

​	1. Install [Docker](https://www.docker.com/products/docker) (version at least 1.10) on the local machine;

​	2. Run the following commands:

```
~/cloudberry> cd cloudberry/examples/twittermap/
~/twittermap> ./script/dockerRunMySqlDB.sh
```

The second command will download and run a prebuilt MySQL docker container. The process will take 2-5 minutes or even longer, depending on your network speed. After it finishes, you should see the messages as shown in the following screenshot: 
![https://github.com/hh1680651/cloudberry/blob/new-master/ingestion.png](https://github.com/hh1680651/cloudberry/blob/new-master/ingestion.png)

**The json file:** We changed the original sample data `sample.adm.gz` into its json format: `mysqlSample.json` to read each record via php.

**Docker containers:** In file `./script/dockerRunMySqlDB.sh`, we use `mysql` docker container for setting up MySQL database, and use `spittet/php-mysql` docker container to inject records from `./script/mysqlSample.json` into mysql's container via php. And published the container `mysql-container` to port 6603.

After you have installed the docker container for the first time, you can restart it using the following command in case the docker is shutdown:

```
~> docker start mysql-container
```

If you want to shutdown the docker container later, you can use the following command:

```
~> docker stop mysql-container
```

**The schema:** In file `./script/ingestMySqlTwitterToLocalCluster.sh`, you'll the see the schema of sample data's schema in MySQL:

```
CREATE TABLE IF NOT EXISTS `twitter_ds_tweet` (
  `place.full_name` varchar(255) DEFAULT NULL,
  `place.bounding_box` varchar(255) DEFAULT NULL,
  `place.country_code` varchar(255) DEFAULT NULL,
  `user.friends_count` bigint(20) NOT NULL,
  `user.description` text NOT NULL,
  `favorite_count` bigint(20) NOT NULL,
  `geo_tag.countyID` bigint(20) DEFAULT NULL,
  `user.location` varchar(255) NOT NULL,
  `place.type` varchar(255) DEFAULT NULL,
  `geo_tag.cityName` varchar(255) DEFAULT NULL,
  `user.id` double NOT NULL,
  `geo_tag.stateName` varchar(255) DEFAULT NULL,
  `geo_tag.cityID` double DEFAULT NULL,
  `is_retweet` double NOT NULL,
  `text` text NOT NULL,
  `user.screen_name` varchar(255) NOT NULL,
  `retweet_count` bigint(20) NOT NULL,
  `place.country` varchar(255) DEFAULT NULL,
  `in_reply_to_user` bigint(20) NOT NULL,
  `user.statues_count` varchar(255) NOT NULL,
  `id` bigint(20) NOT NULL,
  `coordinate` point DEFAULT NULL,
  `place.id` varchar(255) DEFAULT NULL,
  `in_reply_to_status` bigint(20) NOT NULL,
  `geo_tag.stateID` bigint(20) DEFAULT NULL,
  `create_at` datetime NOT NULL,
  `user.create_at` datetime NOT NULL,
  `place.name` varchar(255) DEFAULT NULL,
  `lang` varchar(255) NOT NULL,
  `user.lang` varchar(255) NOT NULL,
  `user.name` varchar(255) NOT NULL,
  `geo_tag.countyName` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `create_at` (`create_at`),
  FULLTEXT KEY `idx` (`text`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

We've flattened the hierarchy records, and use their name to demonstrate their original hierarchy relation. Like "user.id" denoted the id for user.

**Leave out array columns:** Since the format of `array` is not supported in MySqlDB, we left out column `hashtags` and  `user_mentions`  from MySqlDB. Hence the Twittermap's query would also exclude the `HashtagRequest`.

#### **Step 4:** Change configuration files in Twittermap and Cloudberry Middleware

**File:** cloudberry/examples/twittermap/web/conf/application.conf:

Change 
```
# sqlDB = MySQL
```	 
into 
```
sqlDB = MySQL
```

And make sure the above line `# sqlDB = PostgreSQL`  is commented.

This would change the Twittermap's regestration schema into `MySqlMigration_20170810.TwitterDsTweet`. And would make the  js file which send queries to Middleware change into  `common/services-mysql.js`.

**File:** cloudberry/cloudberry/neo/conf/application.conf:

Copy cloudberry/example/twittermap/web/conf/application-mysqldb.conf 's content into cloudberry/cloudberry/neo/conf/application.conf and cover the original file.

This would change Cloudberry's back-end Database into MySqlDB. 

#### **Step 5**: Compile and run the Twittermap application and Cloudberry server.

```
~/twittermap> sbt "project web" "run 9001"
~/twittermap> cd ../../cloudberry
~/cloudberry> sbt compile
~/cloudberry> sbt "project neo" "run"
```

#### **Step 6**: Start your Twittermap!
After the front-end and back-end server is started:
![https://github.com/hh1680651/cloudberry/blob/new-master/server-start.png](https://github.com/hh1680651/cloudberry/blob/new-master/server-start.png)
Open a browser to access [http://localhost:9001](http://localhost:9001/) to see the TwitterMap front end with MySqlDB:
![https://github.com/hh1680651/cloudberry/blob/new-master/mysql-demo.png](https://github.com/hh1680651/cloudberry/blob/new-master/mysql-demo.png)

## Setup TwitterMap Using Cloudberry and MySqlDB
![https://github.com/hh1680651/cloudberry/blob/new-master/postgres-framework.png](https://github.com/hh1680651/cloudberry/blob/new-master/postgres-framework.png)
#### Step 1-2: as MySQL.
#### Step 3: Ingest sample tweets (about 47K) data into PostgreSqlDB.
Change MySQL Quick Start's 3rd step's 2nd command line as:
```
~/twittermap> ./script/dockerRunPostgreSqlDB.sh
```
#### Step 4: Change configuration files in Twittermap and Cloudberry Middleware
**File:** cloudberry/examples/twittermap/web/conf/application.conf:

Change 
```
# sqlDB = PostgreSQL
```	 
into 
```
sqlDB = PostgreSQL
```

And make sure the next line `# sqlDB = MySQL`  is commented.

This would change the Twittermap's regestration schema into `PostgreSqlMigration_20170810.TwitterDsTweet`. And would make the  js file which send queries to Middleware change into  `common/services-postgresql.js`.

**File:** cloudberry/cloudberry/neo/conf/application.conf:

Copy cloudberry/example/twittermap/web/conf/application-postgresqldb.conf 's content into cloudberry/cloudberry/neo/conf/application.conf and cover the original file.

This would change Cloudberry's back-end Database into PostgreSqlDB.
#### Step 5-6: as MySQL.
