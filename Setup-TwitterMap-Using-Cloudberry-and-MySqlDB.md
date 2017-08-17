# Setup TwitterMap Using Cloudberry and MySqlDB

**Step 1:** Follow the instructions on this [`page`](http://www.scala-sbt.org/release/docs/Setup.html) to install `sbt`.

**Step 2**: (currently) Clone the Cloudberry codebase from Haohan's github.

```
~> git clone -b mysql-QuickStart https://github.com/hh1680651/cloudberry.git
```

Suppose the repostory is cloned to the folder `~/cloudberry`.

**Step 3:** Ingest sample tweets (about 47K) data into MySqlDb.

​	1. Install [Docker](https://www.docker.com/products/docker) (version at least 1.10) on the local machine;

​	2. Run the following commands:

```
~/cloudberry> cd cloudberry/examples/twittermap/
~/twittermap> ./script/dockerRunMySqlDB.sh
```

The second command will download and run a prebuilt MySQL docker container.

After you have installed the docker container for the first time, you can restart it using the following command in case the docker is shutdown:

```
~> docker start mysql-container
```

If you want to shutdown the docker container later, you can use the following command:

```
~> docker stop mysql-container
```

**Step 4**: Compile and run the Cloudberry server.

```
~/twittermap> sbt "project web" "run 9001"
~/twittermap> cd ../../cloudberry
~/cloudberry> sbt compile
~/cloudberry> sbt "project neo" "run"
```

**Step 5**: Open a browser to access [http://localhost:9001/mysqlTwittermap](http://localhost:9001/) to see the TwitterMap front end with MySqlDB. 