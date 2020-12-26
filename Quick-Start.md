# Twittermap Setup

Welcome to the Cloudberry tutorial!

## I) Introduction
In this tutorial, you'll do the following steps:
 - **Setup your machine**
   - We provide two ways of instructions to setup the entire pipeline of Twittermap application:
      - [**Option#1**](#ii-setup-twittermap-on-your-local-machine): You can either setup an instance on your local machine.
      
        OR 

      - [**Option#2**](#iii-setup-twittermap-on-an-ec2-instance-from-an-image): Create an ec2 instance from an image we provide.
 - **Start AsterixDB, Cloudberry and Twittermap**
 - **Test Twittermap Application and visualize Tweets**
 - **Send example queries to Cloudberry RESTFul API**

**The following diagram illustrates the Twittermap architecture**
<img src="https://docs.google.com/drawings/d/e/2PACX-1vQ6S8p9fBMepAAEOKIVzlnVEdDlCbFkpTuopSQ4M076nEy2w21omOOTTheKwWg7NArExIrBYhrUvX3I/pub?w=729&amp;h=359">

## II) Setup Twittermap on your Local Machine

### System requirements:
* Linux or Mac
* At least 4GB memory
* (if using Virtual Machine) At least 2 CPUs

### 0. Install Java 8 SDK and sbt-0.13
Follow these [instructions](https://www.scala-sbt.org/0.13/docs/Setup.html) to install `Java 8` and `sbt-0.13`.

* ***Please make sure `Java version is 8` and `sbt version is 0.13`***
* ***In case the `stb-0.13` download link is broken, try this [link](https://www.scala-sbt.org/download.html)***

> *Example `sbt-0.13` installation steps for Mac OSX*
>  - Download and uncompress
> ```bash
> # Download sbt-0.13 universal installation package to /opt folder, and uncompress it
> sudo su
> cd /opt
> wget https://github.com/sbt/sbt/releases/download/v0.13.18/sbt-0.13.18.tgz
> tar -zxf sbt-0.13.18.tgz
> exit
> ```
>  - Add to `PATH`
> ```bash
> # Add the following lines to ~/.zprofile (zsh) or ~./bash_profile (bash)
> export SBT_HOME=/opt/sbt
> export PATH=$PATH:$SBT_HOME/bin
> ```
>  - Verify
> ```bash
> which sbt
> # Expect the following output
> /opt/sbt/bin/sbt
> ```

## 1. Setup AsterixDB
#### Step 1.1: Create a folder **quick-start** under your `home` directory and go into `quick-start` directory:
```bash
mkdir ~/quick-start
cd ~/quick-start
```
#### Step 1.2: Download `asterix-server-0.9.5-SNAPSHOT-binary-assembly.zip`:
```bash
wget http://cloudberry.ics.uci.edu/img/asterix-server-0.9.5-SNAPSHOT-binary-assembly.zip
```
#### Step 1.3: Uncompress the file:
```bash
unzip asterix-server-0.9.5-SNAPSHOT-binary-assembly.zip
```
#### Step 1.4: Move to `apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin` directory.
```bash
cd apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin/
```
#### Step 1.5: Start AsterixDB.
```bash
./start-sample-cluster.sh 
```
Wait until you see the following messages:
```bash
CLUSTERDIR=/home/x/apache-asterixdb-0.9.5-SNAPSHOT/opt/local 
INSTALLDIR=/home/x/apache-asterixdb-0.9.5-SNAPSHOT/ 
LOGSDIR=/home/x/apache-asterixdb-0.9.5-SNAPSHOT/opt/local/logs

Using Java version: 1.8.0_XX
INFO: Starting sample cluster...
Using Java version: 1.8.0_XX
INFO: Waiting up to 30 seconds for cluster 127.0.0.1:19002 to be available.
INFO: Cluster started and is ACTIVE.
```
#### Step 1.6: Open the AsterixDB Web interface at [http://localhost:19001](http://localhost:19001) and issue the following query to see the AsterixDB instance is running.

#### Query:
```sql
select * from Metadata.`Dataverse`;
````
#### Expected result:
```bash
{ "Dataverse": { "DataverseName": "Default", "DataFormat": "org.apache.asterix.runtime.formats.NonTaggedDataFormat", "Timestamp": "Wed Mar 07 16:13:37 PST 2018", "PendingOp":0}} 
{ "Dataverse": { "DataverseName": "Metadata", "DataFormat": "org.apache.asterix.runtime.formats.NonTaggedDataFormat", "Timestamp": "Wed Mar 07 16:13:37 PST 2018", "PendingOp":0}}
```
## 2. Setup Cloudberry and TwitterMap:
#### Step 2.1: Clone the Cloudberry Github repository.
```bash
cd ~/quick-start
git clone https://github.com/ISG-ICS/cloudberry.git
```

#### Step 2.2: Compile and run the Cloudberry server.
```bash
cd ~/quick-start/cloudberry/cloudberry
sbt compile
sbt "project neo" "run"
```
> Note: if you see errors like the following:
> ```bash
> [ERROR] Failed to construct terminal; falling back to unsupported
> java.lang.NumberFormatException: For input string: "0x100"
> 	at java.lang.NumberFormatException.forInputString(NumberFormatException.java:65)
> 	at java.lang.Integer.parseInt(Integer.java:580)
> 	at java.lang.Integer.valueOf(Integer.java:766)
> 	... ...
> ```
> it’s due to the compatibility of some versions of `sbt` , do the following:
> 
> Add `export TERM=xterm-color` to the top of `/usr/share/sbt/bin/sbt`.
> 
> Now the errors above should be gone. And you can continue this guide. If this doesn’t solve the above errors, please refer to this discussion to try other [solutions](https://stackoverflow.com/questions/44317384/sbt-error-failed-to-construct-terminal-falling-back-to-unsupported)

Wait until the shell prints the messages shown as following:
```bash
[info] Loading global plugins from /Users/white/.sbt/0.13/plugins
[info] Loading project definition from /Users/white/cloudberry/cloudberry/project
[info] Set current project to cloudberry (in build file:/Users/white/cloudberry/cloudberry/)
[info] Set current project to neo (in build file:/Users/white/cloudberry/cloudberry/)

--- (Running the application, auto-reloading is enabled) ---

[info] p.c.s.NettyServer - Listening for HTTP on /0:0:0:0:0:0:0:0:9000

(Server started, use Ctrl+D to stop and go back to the console...)
```
#### Step 2.3:  Download and ingest the synthetic sample tweets (about 100K) data into AsterixDB.

#### Open a new terminal window
(1) Download the synthetic sample tweets (about 100K) data:
```bash
cd ~/quick-start/cloudberry/examples/twittermap/script/
wget http://cloudberry.ics.uci.edu/img/sample.adm.gz
```
(2) Ingest the data into AsterixDB.
```bash
cd ~/quick-start/cloudberry/examples/twittermap/
./script/ingestAllTwitterToLocalCluster.sh
```
When it finishes you should see the messages shown as following:
```bash
Socket 127.0.0.1:10005 - # of ingested records: 260000
Socket 127.0.0.1:10005 - # of total ingested records: 268497
>>> # of ingested records: 268497 Elapsed (s) : 2 (m) : 0 record/sec : 134248.5
>>> An ingestion process is done.
[success] Total time: 3 s, completed Nov 19, 2018 8:44:51 PM
Ingested city population dataset.
```
#### Step 2.4: Start the TwitterMap Web server (in port 9001):
```bash
sbt "project web" "run 9001"
```
Wait until the shell prints the messages shown as following:
```bash
[info] Loading global plugins from /Users/white/.sbt/0.13/plugins
...
--- (Running the application, auto-reloading is enabled) ---

[info] p.c.s.NettyServer - Listening for HTTP on /0:0:0:0:0:0:0:0:9001

(Server started, use Ctrl+D to stop and go back to the console...)
```
#### Step 2.5: Open a browser to access [http://localhost:9001](http://localhost:9001) to see the TwitterMap frontend. The first time you open the page, it could take up to several minutes (depending on your machine’s speed) to show the following Web page:

(Note: Firefox users have to go to `about:config` and change `privacy.trackingprotection.enabled` to `false`)

![twittermap-screen](http://cloudberry.ics.uci.edu/wp-content/uploads/2019/08/quick-start-guide-screenshot-1024x564.png)

**Congratulations!** You have successfully set up TwitterMap using Cloudberry and AsterixDB!

#### Commands to start/stop AsterixDB
```bash
~/quick-start/apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin/start-sample-cluster.sh
~/quick-start/apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin/stop-sample-cluster.sh
```

## III) Setup Twittermap on an EC2 instance from an Image

#### From AWS console, on the left tab select AMI and search for public images for `Cloudberry-Image`
then follow the steps to launch an instance from the image.

**! Note**: please use `ec2-user` as the username to connect to the instance.

### Instance settings:
* 8GB memory
* 2 vCPUs
* OS: Amazon Linux
* Installed Software:
  * Java 8 SDK 
  * sbt 0.13 (Scala building tool)
  * AsterixDB

### 1. Start AsterixDB
#### 1.1 Open a new terminal shell to connect to the AWS machine and go to the following directory
```bash
cd apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin/
./start-sample-cluster.sh
```

### 2. Start Cloudberry

#### 2.1 Go to a directory
```bash
cd ~/cloudberry/cloudberry
```

#### 2.2 Start Cloudberry
```bash
sbt "project neo" "run"
```

Wait until you see the following messages:
```bash
[info] Loading project definition from /home/cloudberry/cloudberry/cloudberry/project
[info] Set current project to cloudberry (in build file:/home/cloudberry/cloudberry/cloudberry/)
[info] Set current project to neo (in build file:/home/cloudberry/cloudberry/cloudberry/)

--- (Running the application, auto-reloading is enabled) ---

[info] p.c.s.NettyServer - Listening for HTTP on /0:0:0:0:0:0:0:0:9000

(Server started, use Ctrl+D to stop and go back to the console...)
```

### 3. Start TwitterMap

#### 3.1 Open a new terminal shell to connect to the AWS machine and go to the following directory
```bash
cd ~/cloudberry/examples/twittermap
```

#### 3.2 Start Twittermap
```bash
sbt "project web" "run 9001"
```

Wait until the shell prints the following messages:
```bash
--- (Running the application, auto-reloading is enabled) ---

[info] p.c.s.NettyServer - Listening for HTTP on /0:0:0:0:0:0:0:0:9001

(Server started, use Ctrl+D to stop and go back to the console...)
```

## IV) Visualizing tweets

Use your Web browser to open the link `http://[your aws ip]:9001`. The first time you open the page, it could take up to several minutes to show the following Web page.

(Note: Firefox users need to go to `about:config` and change `privacy.trackingprotection.enabled` to `false` and restart Firefox.)

![twittermap-screenshot](http://cloudberry.ics.uci.edu/wp-content/uploads/2019/08/boss-tutorial-screen-shot.png)

**Congratulations!** You have successfully set up TwitterMap using Cloudberry and AsterixDB!

> **ATTENTION!** To see the power of Cloudberry, don't issue new queries or different keywords during the workshop  to later see how DRUM works

### 1. Test Twittermap

Type the keyword **hurricane** in the input box and press enter.

Explore all the three maps from the upper left corner.

## V) Under-the-hood of Cloudberry

### 1. Check schema metadata in Cloudberry

Access `http://[your aws ip]:9000` to check the schema of the datasets in Cloudberry.

![schema](http://cloudberry.ics.uci.edu/wp-content/uploads/2019/08/boss-tutorial-schema.png)

The below json object describes the schema used in the TwitterMap application, which is already registered in Cloudberry:
```json
{
  "name":"twitter.ds_tweet",
  "schema":{
    ...
    "dimension":[
      {"name":"create_at","isOptional":false,"datatype":"Time"},
      {"name":"id","isOptional":false,"datatype":"Number"},
      {"name":"coordinate","isOptional":false,"datatype":"Point"},
      {"name":"hashtags","isOptional":true,"datatype":"Bag","innerType":"String"},
      {"name":"geo_tag.stateID","isOptional":false,"datatype":"Number"},
      {"name":"geo_tag.countyID","isOptional":false,"datatype":"Number"},
      {"name":"geo_tag.cityID","isOptional":false,"datatype":"Number"},
      ...
    ],
    "measurement":[
      {"name":"text","isOptional":false,"datatype":"Text"},
      ...
    ],
    ...
  }
}
```

### 2. Check views in the Cloudberry metadata

Access `http://[your aws ip]:19001` to check the metadata table used by Cloudberry inside AsterixDB.  Copy the following query to the `Query` box, and click the `Run` button.

```sql
select name as `viewName`, createQuery.`filter`[0] as `filter` from berry.meta where createQuery is not unknown;
```
The result should include all the **materialized views** and their filtering conditions as follows.

```json
{ "viewName": "twitter.ds_tweet_c5285abd05d46a954151ddf9b8128114", "filter": { "field": "text", "relation": "contains", "values": [ "hurricane" ] } }
...
```

**Note: as we send more queries, more datasets (ds_tweet_[hash value]) are created as materialized views.**

### 3. Send requests to Cloudberry

A request to the Cloudberry RESTful API is represented as a json object.  

You can use the Web console by accessing `http://[your aws ip]:9000` -> `query` tab, copy a json request to the `Query` box, and click the `Submit` button.

### 3.1. Group-By on a categorical attribute

***Return per-state count of tweets containing the keyword `happy`***

**Use Case in Twittermap: choropleth map** 

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "text",
      "relation": "contains",
      "values": ["happy"]
    }
  ],
  "group": {
    "by": [
        {
          "field": "geo_tag.stateID",
          "as": "state"
        }
      ],
    "aggregate": [
      {
        "field": "*",
        "apply": {
          "name": "count"
        },
        "as": "count"
      }
      ]
  }
}
```

> Pay attention to the query time when there is no view on **happy** keyword. 

### 3.2. Exploit the materialized views

Repeat step 2 and see the newly added view on **happy**

Query the same keyword and add one more condition
```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
      {
      "field": "create_at",
      "relation": "inRange",
      "values": ["2018-01-01T00:00:00.000Z", "2019-06-30T00:00:00.000Z"]
      },
      {
      "field": "text",
      "relation": "contains",
      "values": ["happy"]
    }
  ],
  "group": {
    "by": [
        {
          "field": "geo_tag.stateID",
          "as": "state"
        }
      ],
    "aggregate": [
      {
        "field": "*",
        "apply": {
          "name": "count"
        },
        "as": "count"
      }
      ]
  }
}
```
> Notice how the second query is much faster due to using the view.

### 3.3. Expensive Query without Slicing

- ***Return per-state count of tweets containing the keyword `love`.*** 

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "text",
      "relation": "contains",
      "values": ["love"]
    }
  ],
  "group": {
    "by": [
        {
          "field": "geo_tag.stateID",
          "as": "state"
        }
      ],
    "aggregate": [
      {
        "field": "*",
        "apply": {
          "name": "count"
        },
        "as": "count"
      }
    ]
  }
}
```

If no materialized view is available for a popular keyword, the query could take a long time. We will next show how to address this long-latency issue.

### 3.4. Using the Drum technique to do slicing of expensive queries

[Drum](http://cloudberry.ics.uci.edu/wp-content/uploads/2018/04/cloudberry-drum-query-slicing-camera-ready.pdf) is a technique to support progressive results in batches.  The following is an example query:

- ***Return per-state count of tweets containing the keyword `job`.*** 
- ***Optionally return the results progressively with an interval of 2s.***

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "text",
      "relation": "contains",
      "values": ["job"]
    }
  ],
  "group": {
    "by": [
        {
          "field": "geo_tag.stateID",
          "as": "state"
        }
      ],
    "aggregate": [
      {
        "field": "*",
        "apply": {
          "name": "count"
        },
        "as": "count"
      }
    ]
  },
  "select" : {
    "order" : ["-count"],
    "limit": 100,
    "offset" : 0
  },
  "option":{
   "sliceMillis": 2000
  }
}
```

**Notice how the results are returned in batches. Also notice the results of the last batch include the keyword "DONE" to indicate the full result returned. The response-time interval (called "rhythm") can be tuned in the `SliceMillis` option)**

#### 3.5. Switch between the `Accumulate` mode and the `Delta` mode

 - By default, Cloudberry returns the accumulated results progressively, i.e., the results returned in each batch are the entire aggregation numbers computed so far.
 - If you want the progressive results to only include those for each new batch, you can just add another entry into the `options` element: `returnDelta: true`.

- ***Return per-state count of tweets containing the keyword `job`*** 
- ***Optionally return the results progressively with a time interval of 2 seconds in the `delta` mode.***

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "text",
      "relation": "contains",
      "values": ["job"]
    }
  ],
  "group": {
    "by": [
        {
          "field": "geo_tag.stateID",
          "as": "state"
        }
      ],
    "aggregate": [
      {
        "field": "*",
        "apply": {
          "name": "count"
        },
        "as": "count"
      }
    ]
  },
  "select" : {
    "order" : ["-count"],
    "limit": 100,
    "offset" : 0
  },
  "option":{
   "sliceMillis": 2000,
   "returnDelta": true
  }
}
```
 - Send the query again to see how the results are returned.

### 3.6. Select a query based on a filtering condition

***Return a tweet where the tweet's ID is equal to a specific value***

 - **Use case in Twittermap** 

Hover over a tweet point on the scatterplot map:

![pinmap-query](http://cloudberry.ics.uci.edu/img/pinmap-tweet.png)

 - **Copy the `id` value from the hyperlink and paste to the `values` entry in the following query**

![pinmap-query-id](http://cloudberry.ics.uci.edu/img/tweet-id.png)

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [{
    "field": "id",
    "relation": "=",
    "values": "1043629999599771648"
  }],
  "select" : {
    "order" : [],
    "limit": 1,
    "offset" : 0,
    "field": ["*"]
  }
}
```

### 3.7. Group-By on a numerical attribute

***Return per-day count of tweets containing the keyword `happy`***

**Use case in Twittermap: Timebar ** 


![timebar-query](http://cloudberry.ics.uci.edu/wp-content/uploads/2019/08/boss-tutorial-timebar-query.png)

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "text",
      "relation": "contains",
      "values": ["happy"]
    }
  ],
  "group": {
    "by": [
        {
          "field": "create_at",
          "apply": {
            "name": "interval",
            "args": {
              "unit": "day"
            }
          },
          "as": "day"
        }
      ],
    "aggregate": [
      {
        "field": "*",
        "apply": {
          "name": "count"
        },
        "as": "count"
      }
      ]
  }
}
```
## Congratulations!  You've successfully finished this tutorial!  

For further information about how to use Cloudberry, please refer to the [wiki](https://github.com/ISG-ICS/cloudberry/wiki) pages.

***

### (Note: To restart Asterixdb)
```bash
cd /apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin
./stop-sample-cluster.sh
```

Wait until the cluster is stopped then start it again
```bash
./start-stample-cluster.sh
```