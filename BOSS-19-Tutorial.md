# BOSS 2019 Tutorial for Cloudberry

Welcome to BOSS 2019 Tutorial for Cloudberry!

## I Introduction
In this tutorial, you'll do the following things:
 - **Get your machine**
   - We provide each of you an AWS EC2 machine, you'll register your name to obtain one machine and keep the IP address of that machine for use.
 - **Deploy Twittermap, Cloudberry and AsterixDB**
   - Deploy your own whole stack Twittermap application, Cloudberry middleware and AsterixDB database on an Amazon AWS EC2 machine that we provide. 
 - **Learn to use Cloudberry RESTFul API**
   - Run some real queries against Cloudberry to learn how to use Cloudberry to accelerate your own applications through Cloudberry's RESTFul API.

## II Get your AWS EC2 machine's IP address

### Open the following Google Spreadsheet
[Cloudberry BOSS 2019 AWS EC2 IPs](https://docs.google.com/spreadsheets/d/190-AR99zUsWQ70CYAknJD-ww2I6VJp6VrT7nE1XowX4/edit?usp=sharing)

### Register your name after an idle IP address to obtain it

**Important!**

Suppose the IP address you registered is 

`ec2-35-163-10-157.us-west-2.compute.amazonaws.com`, 

let's call it `[your aws ip]`, 

in the following tutorial, we'll use `[your aws ip]` to indicate the IP address you registered here.

### To Open a terminal connecting to your AWS machine
Open a terminal on your own laptop.

Run the following command:
```bash
ssh cloudberry@[your aws ip]
```

Type password: `cloudberry`

If you see the following message, you're in! ^^
```bash
Last login: Wed Aug 21 17:31:55 2019 from dhcp-v097-215.mobile.uci.edu

       __|  __|_  )
       _|  (     /   Amazon Linux 2 AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-2/
4 package(s) needed for security, out of 12 available
Run "sudo yum update" to apply all updates.
[cloudberry@ip-172-31-29-92 ~]$ 
```

## III System settings
* 4GB memory
* 2 vCPUs
* OS: Amazon Linux
* Java 8 SDK 
* sbt 0.13

## IV Deploy Twittermap, Cloudberry and AsterixDB

### 1. Start AsterixDB

#### 1.1 Open a new terminal connecting to your AWS machine
```bash
ssh cloudberry@[your aws ip]
```

#### 1.2 Go to `apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin` directory
```bash
cd apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin/
```

#### 1.3 Start AsterixDB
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

#### 1.4 Verify AsterixDB is up

Open your Internet Browser and go this link `http://[your aws ip]:19001`.

Copy following query to the left input box.

```sql
select * from Metadata.`Dataverse`;
````

If you see the following result shown on the right, the AsterixDB is running well!
```bash
{ "Dataverse": { "DataverseName": "Default", "DataFormat": "org.apache.asterix.runtime.formats.NonTaggedDataFormat", "Timestamp": "Wed Mar 07 16:13:37 PST 2018", "PendingOp":0}} 
{ "Dataverse": { "DataverseName": "Metadata", "DataFormat": "org.apache.asterix.runtime.formats.NonTaggedDataFormat", "Timestamp": "Wed Mar 07 16:13:37 PST 2018", "PendingOp":0}}
```


### 2. Start Cloudberry

#### 2.1 Open a new terminal connecting to your AWS machine
```bash
ssh cloudberry@[your aws ip]
```

#### 2.2 Go to `cloudberry/cloudberry` directory
```bash
cd cloudberry/cloudberry
```

#### 2.3 Start Cloudberry
```bash
sbt "project neo" "run"
```

Wait until you see the following messages:
```bash
[info] Loading global plugins from /Users/white/.sbt/0.13/plugins
[info] Loading project definition from /Users/white/cloudberry/cloudberry/project
[info] Set current project to cloudberry (in build file:/Users/white/cloudberry/cloudberry/)
[info] Set current project to neo (in build file:/Users/white/cloudberry/cloudberry/)

--- (Running the application, auto-reloading is enabled) ---

[info] p.c.s.NettyServer - Listening for HTTP on /0:0:0:0:0:0:0:0:9000

(Server started, use Ctrl+D to stop and go back to the console...)
```

### 3. Ingest synthetic sample tweets (about 100K) data into AsterixDB

#### 3.1 Open a new terminal connecting to your AWS machine
```bash
ssh cloudberry@[your aws ip]
```

#### 3.2 Go to `cloudberry/examples/twittermap` directory
```bash
cd cloudberry/examples/twittermap/
```

#### 3.3 Ingest the data into AsterixDB
```bash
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

### 4. Start TwitterMap

#### 4.1 Open a new terminal connecting to your AWS machine
```bash
ssh cloudberry@[your aws ip]
```

#### 4.2 Go to `cloudberry/examples/twittermap` directory
```bash
cd cloudberry/examples/twittermap/
```

#### 4.3 Start Twittermap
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

#### 4.4 Play with Twittermap!

Open your Internet Browser and go this link `http://[your aws ip]:9001`.

The first time you open the page, it could take up to several minutes to show the following Web page:

(Note: Firefox users have to go to `about:config` and change `privacy.trackingprotection.enabled` to `false`)

![twittermap-screen](http://cloudberry.ics.uci.edu/wp-content/uploads/2019/08/quick-start-guide-screenshot-1024x564.png)

**Congratulations!** You have successfully set up TwitterMap using Cloudberry and AsterixDB!

## V Query Cloudberry

### Schema

#### Below Json object is the schema used in the following steps
```json
{
  "dataset":"twitter.ds_tweet",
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
      {"name":"text","isOptional":false,"datatype":"Text"}
    ],
    "primaryKey":["id"],
    "timeField":"create_at"
  }
}
```

### 1. Simple Query

#### 1.1 Open a new terminal connecting to your AWS machine
```bash
ssh cloudberry@[your aws ip]
```

#### 1.2 Create a new `query1.json` file to hold the query to request cloudberry
 - Use `vi` to create a new file

`vi query1.json`

 - Press `a` to enter *inserting* mode

#### 1.3 Copy the following query and paste it to the `query1.json` file

***Return the latest one tweet***

```json
{
  "dataset": "twitter.ds_tweet",
  "select" : {
    "order" : ["-create_at"],
    "limit": 1,
    "offset": 0,
    "field": ["*"]
  }
}
```

#### 1.4 Save the `query1.json` file
 - Press `[ESC]` to escape *inserting* mode
 - Type `:wq` -> `[Enter]` to save the file

#### 1.5 Send Query to Cloudberry
```bash
curl -X POST -H "Content-Type: application/json" -d @query1.json http://localhost:9000/berry
```
**(Note: Press `[ctrl] + c` to exit query result mode)**

### 2. Keyword Query

#### 2.1 Create a new `query2.json` file
 - `vi query2.json`
 - Press `a` to enter *inserting* mode

#### 2.2 Copy the following query and paste it to the `query2.json` file

***Return the lastest 100 tweets' (`create_at` and `id`) that contain keyword `hurricane`***

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [{
    "field": "text",
    "relation": "contains",
    "values": ["hurricane"]
  }],
  "select" : {
    "order" : ["-create_at"],
    "limit": 100,
    "offset" : 0,
    "field": ["create_at", "id"]
  }
}
```

#### 2.3 Save the `query1.json` file
 - Press `[ESC]` to escape *inserting* mode
 - Type `:wq` -> `[Enter]` to save the file

#### 2.4 Send Query to Cloudberry
```bash
curl -X POST -H "Content-Type: application/json" -d @query2.json http://localhost:9000/berry
```
**(Note: Press `[ctrl] + c` to exit query result mode)**

### 3. Aggregation Query

#### 3.1 Create a new `query3.json` file
 - `vi query3.json`
 - Press `a` to enter *inserting* mode

#### 3.2 Copy the following query and paste it to the `query3.json` file

***Return per-state and per-day count of tweets that contain keywords `hurricane` and `florence` in 2018***
```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "create_at",
      "relation": "inRange",
      "values": ["2018-01-01T00:00:00.000Z", "2018-12-31T00:00:00.000Z"]
    },
    {
      "field": "text",
      "relation": "contains",
      "values": ["hurricane", "florence"]
    }
  ],
  "group": {
    "by": [
        {
          "field": "geo_tag.stateID",
          "as": "state"
        },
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

#### 3.3 Save the `query3.json` file
 - Press `[ESC]` to escape *inserting* mode
 - Type `:wq` -> `[Enter]` to save the file

#### 3.4 Send Query to Cloudberry
```bash
curl -X POST -H "Content-Type: application/json" -d @query3.json http://localhost:9000/berry
```
**(Note: Press `[ctrl] + c` to exit query result mode)**

### 4. Enable Query Slicing

#### 4.1 Create a new `query4.json` file
 - `vi query4.json`
 - Press `a` to enter *inserting* mode

#### 4.2 Copy the following query and paste it to the `query4.json` file

- ***Return per-state and per-day count of tweets that contain keywords `job` in 2018.*** 
- ***(Return the results progressively every 300 milliseconds)***

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "create_at",
      "relation": "inRange",
      "values": ["2018-01-01T00:00:00.000Z", "2018-12-31T00:00:00.000Z"]
    },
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
        },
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
  },
  "option":{
   "sliceMillis": 300
  }
}
```

#### 4.3 Save the `query4.json` file
 - Press `[ESC]` to escape *inserting* mode
 - Type `:wq` -> `[Enter]` to save the file

#### 4.4 Send Query to Cloudberry
```bash
curl -X POST -H "Content-Type: application/json" -d @query4.json http://localhost:9000/berry
```
**(Note: Press `[ctrl] + c` to exit query result mode)**

#### 4.5 Switch between `Accumulate` mode and `Delta` mode
 - By default, Cloudberry will return the accumulated results progressively, meaning, every time the results returned are the entire aggregation numbers computed so far.
 - If you want the progressive results to be returned in a disjoint delta manner, you can just add another entry into the `options` element: `returnDelta: true`.

- ***Return per-state and per-day count of tweets that contain keywords `job` in 2018.*** 
- ***(Return the results progressively every 300 milliseconds only in `delta` mode)***

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "create_at",
      "relation": "inRange",
      "values": ["2018-01-01T00:00:00.000Z", "2018-12-31T00:00:00.000Z"]
    },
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
        },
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
  },
  "option":{
   "sliceMillis": 300,
   "returnDelta": "true"
  }
}
```
 - Send the `query4.json` again to see the difference.

***

## Congratulations! You've finished this tutorial! 

### For further information about how to use Cloudberry and even contribute to Cloudberry, please refer to the Documentations in our Github Wiki.