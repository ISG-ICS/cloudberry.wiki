## Setup TwitterMap Using Cloudberry and PostgreSqlDB
![https://github.com/hh1680651/cloudberry/blob/new-master/Demo.png](https://github.com/hh1680651/cloudberry/blob/new-master/Demo.png)

**Step 1:** Follow the instructions on this [`page`](http://www.scala-sbt.org/release/docs/Setup.html) to install [sbt](http://www.scala-sbt.org/release/docs/Setup.html).

**Step 2**: Clone Cloudberry codebase from github.

```
~> git clone https://github.com/ISG-ICS/cloudberry.git
```

Suppose the repository is cloned to the folder `~/cloudberry`.

**Step 3:** Ingest sample tweets (about 47K) data into PostgreSqlDB.

​	1. Install [Docker](https://www.docker.com/products/docker) (version at least 1.10) on the local machine;

​	2. Run the following commands:

```
~/cloudberry> cd cloudberry/examples/twittermap/
~/twittermap> ./script/dockerRunPostgreSqlDB.sh
~/twittermap> sed -i -e 's/# sqlDB = PostgreSQL/sqlDB = PostgreSQL/g' web/conf/application.conf
~/twittermap> sed -i -e 's/asterixdb.lang = SQLPP/##asterixdb.lang = SQLPP/g' ../../cloudberry/neo/conf/application.conf
~/twittermap> sed -i -e 's/#asterixdb.lang = postgresql/asterixdb.lang = postgresql/g' ../../cloudberry/neo/conf/application.conf
```

The second command will download and run a prebuilt Postgres docker container. The process will take 2-5 minutes or even longer, depending on your network speed. After it finishes, you should see the messages as shown in the following screenshot: 
![https://github.com/hh1680651/cloudberry/blob/new-master/ingestion.png](https://github.com/hh1680651/cloudberry/blob/new-master/ingestion.png)

The 3rd-5th command will edit the configuration files of cloudberry and twittermap, change the front-end query into postgres's corresponding query, and change the backend DB into PostgreSqlDB.

After you have installed the docker container for the first time, you can restart it using the following command in case the docker is shutdown:

```
~> docker start postgres-container
```

If you want to shutdown the docker container later, you can use the following command:

```
~> docker stop postgres-container
```


**Step 4**: Compile and run the Twittermap application and Cloudberry server.

```
~/twittermap> sbt "project web" "run 9001"
~/twittermap> cd ../../cloudberry
~/cloudberry> sbt compile
~/cloudberry> sbt "project neo" "run"
```

**Step 5**: Open a browser to access [http://localhost:9001](http://localhost:9001/) to see the TwitterMap front end with PostgreSqlDB. 