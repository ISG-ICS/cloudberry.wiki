# Setup TwitterMap Using Cloudberry and MySqlDB

**Step 1:** Follow the instructions on this [`page`](http://www.scala-sbt.org/release/docs/Setup.html) to install `sbt`.

**Step 2:** Follow the instructions on this  [`page`](http://php.net/manual/en/install.php) to install `php`.

**Step 3**: Clone the Cloudberry codebase from github.

```
~> git clone https://github.com/ISG-ICS/cloudberry.git
```

Suppose the repostory is cloned to the folder `~/cloudberry`.

**Step 4:** Ingest sample tweets (about 47K) data into MySqlDb.

​	1. Install [Docker](https://www.docker.com/products/docker) (version at least 1.10) on the local machine;

​	2. Run the following commands:

```
~/cloudberry> cd cloudberry/examples/twittermap/
~/twittermap> ./script/ingestMySqlTwitterToLocalCluster.sh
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

**Step 5**: Compile and run the Cloudberry server.

```
~/twittermap> sbt "project web" "run 9001"
~/twittermap> cd ../../cloudberry
~/cloudberry> sbt compile
~/cloudberry> sbt "project neo" "run"
```

**Step 6**: Open a browser to access [http://localhost:9001/mysqlTwittermap](http://localhost:9001/mysqlTwittermap) to see the TwitterMap frontend with MySqlDB. 