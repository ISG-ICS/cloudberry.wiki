# BOSS 2019 Tutorial for Cloudberry

Welcome to Cloudberry tutorial at [BOSS 2019](http://boss.dima.tu-berlin.de/) co-located with [VLDB 2019](http://vldb.org/2019/)!

## I) Introduction
In this tutorial, you'll do the following steps:
 - **Get your machine**
   - We provide each of you an AWS EC2 machine. You'll register your name to obtain one machine and keep the IP address of that machine for use.
 - **Deploy Twittermap, Cloudberry, and AsterixDB**
   - Deploy your own stack of AsterixDB database, Cloudberry middleware, and Twittermap application on an Amazon AWS EC2 machine that we provide. 
 - **Learn to use Cloudberry RESTFul API**
   - Run real queries against Cloudberry to learn how to use it to accelerate your application queries through Cloudberry's RESTFul API.

**The following diagram illustrates Twittermap architecture**
<img src="https://docs.google.com/drawings/d/e/2PACX-1vQ6S8p9fBMepAAEOKIVzlnVEdDlCbFkpTuopSQ4M076nEy2w21omOOTTheKwWg7NArExIrBYhrUvX3I/pub?w=729&amp;h=359">

## II) Get your AWS EC2 machine's IP address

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

## III) System settings
* 8GB memory
* 2 vCPUs
* OS: Amazon Linux
* Java 8 SDK 
* sbt 0.13

## IV) Deploy Twittermap, Cloudberry and AsterixDB

### 1. Start AsterixDB

#### 1.1 Open a new terminal connecting to your AWS machine
```bash
ssh cloudberry@[your aws ip]
```

#### 1.2 Go to `apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin` directory
```bash
cd ~/apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin/
```

#### 1.3 Start AsterixDB
```bash
./start-sample-cluster.sh 
```

Wait until you see the following messages:
```bash
CLUSTERDIR=/home/cloudberry/apache-asterixdb-0.9.5-SNAPSHOT/opt/local
INSTALLDIR=/home/cloudberry/apache-asterixdb-0.9.5-SNAPSHOT
LOGSDIR=/home/cloudberry/apache-asterixdb-0.9.5-SNAPSHOT/opt/local/logs

INFO: Starting sample cluster...
INFO: Waiting up to 30 seconds for cluster 127.0.0.1:19002 to be available.
INFO: Cluster started and is ACTIVE.
```

#### 1.4 Verify AsterixDB is up

Open your Internet Browser and go this link `http://[your aws ip]:19001`.

Copy the following query to the left input box.

```sql
select * from Metadata.`Dataverse`;
````

If you see the following result shown on the right, the AsterixDB is running well!
```bash
{ "Dataverse": { "DataverseName": "Default", "DataFormat": "org.apache.asterix.runtime.formats.NonTaggedDataFormat", "Timestamp": "Fri Aug 23 17:36:55 UTC 2019", "PendingOp": 0 } }
{ "Dataverse": { "DataverseName": "Metadata", "DataFormat": "org.apache.asterix.runtime.formats.NonTaggedDataFormat", "Timestamp": "Fri Aug 23 17:36:55 UTC 2019", "PendingOp": 0 } }
```


### 2. Start Cloudberry

#### 2.1 Go to `~/cloudberry/cloudberry` directory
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

### 3. Ingest synthetic sample tweets (about 100K) data into AsterixDB

#### 3.1 Open a new terminal connecting to your AWS machine
```bash
ssh cloudberry@[your aws ip]
```

#### 3.2 Go to `~/cloudberry/examples/twittermap` directory
```bash
cd ~/cloudberry/examples/twittermap/
```

#### 3.3 Ingest the data into AsterixDB
```bash
./script/ingestAllTwitterToLocalCluster.sh
```

This step would take a while.  When it finishes，you should see the following messages:
```bash
>>> An ingestion process is done.
[success] Total time: 1 s, completed Aug 23, 2019 6:03:02 PM
Ingested drugmap dataset.
{
	"requestID": "50f6261c-ef4e-42d8-9280-2db902aa8de6",
	"plans":{},
	"status": "success",
	"metrics": {
		...
	}
}
Data ingestion completed!
```

### 4. Start TwitterMap

#### 4.1 Start Twittermap
In the same terminal of ingestion, run the following:

```bash
sbt "project web" "run 9001"
```

Wait until the shell prints the following messages:
```bash
--- (Running the application, auto-reloading is enabled) ---

[info] p.c.s.NettyServer - Listening for HTTP on /0:0:0:0:0:0:0:0:9001

(Server started, use Ctrl+D to stop and go back to the console...)
```

#### 4.2 Visualizing tweets on TwitterMap

Open your Internet Browser and go this link `http://[your aws ip]:9001`.

The first time you open the page, it could take up to several minutes to show the following Web page:

(Note: Firefox users have to go to `about:config` and change `privacy.trackingprotection.enabled` to `false` and restart Firefox)

![twittermap-screen](http://cloudberry.ics.uci.edu/wp-content/uploads/2019/08/quick-start-guide-screenshot-1024x564.png)

**Congratulations!** You have successfully set up TwitterMap using Cloudberry and AsterixDB!

## V) Under-the-hood of Cloudberry

### Schema

The below json object describes the schema used in the TwitterMap application, which was already registered in Cloudberry:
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

### Send requests to Cloudberry

You can send requests to Cloudberry using its RESTful API and providing a query as a json object.

#### 1.1 Open a new terminal connecting to your AWS machine
```bash
ssh cloudberry@[your aws ip]
```

#### 1.2 Go to `~/queries` directory
```bash
cd ~/queries
```

### 1. Select Query
***Return the latest tweet***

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

#### 1.1 Send the query to Cloudberry
```bash
curl -X POST -H "Content-Type: application/json" -d @simple-latest-tweet.json http://localhost:9000/berry
```
**(Note: Press `[ctrl] + c` to exit the query result mode)**

The following show the result:
```json
{  
   "place.bounding_box":[[-71.625705,42.310982],[-71.475702,42.380659]],
   "favorite_count":0,
   "geo_tag.countyID":25017,
   "user.id":111986159,
   "geo_tag.cityID":2538715,
   "is_retweet":false,
   "text":"Brewing with the back to be or tomorrow at the best to offer they are @ Deep County, CA [Portland Familes, San Maraporonic Makers -",
   "retweet_count":0,
   "in_reply_to_user":-1,
   "id":1129340818383343622,
   "coordinate":[-71.50138889,42.36916667],
   "in_reply_to_status":-1,
   "geo_tag.stateID":25,
   "create_at":"2019-05-17T11:00:07.000Z",
   "lang":"en",
   "user.profile_image_url":"http://abs.twimg.com/sticky/default_profile_images/default_profile_normal.png",
   "user.name":"Hazel Dashawn"
}
```
### 2. Keyword Query

***Return the `create_at` and `id` values of the 5 latest tweets that contain the keyword `hurricane`.***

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
    "limit": 5,
    "offset" : 0,
    "field": ["create_at", "id"]
  }
}
```
#### 2.1 Send the query to Cloudberry
```bash
curl -X POST -H "Content-Type: application/json" -d @keyword-latest-5tweets.json http://localhost:9000/berry
```
**(Note: Press `[ctrl] + c` to exit the query result mode)**

The following are the results:
```json
[  
   {"create_at":"2019-05-07T00:47:46.000Z","id":1125562834056896512},
   {"create_at":"2019-05-06T14:07:23.000Z","id":1125401678339960832},
   {"create_at":"2019-04-27T16:57:40.000Z","id":1122183041231667205},
   {"create_at":"2019-04-25T00:57:01.000Z","id":1121216507822788608},
   {"create_at":"2019-04-12T15:28:52.000Z","id":1116724875949957121}
]
```

### 3. Aggregation Query

***Return per-state and per-day count of tweets that contain keywords `hurricane` and `florence` in 2018.***
```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "create_at",
      "relation": "inRange",
      "values": ["2018-01-01T00:00:00.000Z", "2018-12-31T23:59:59.000Z"]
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
#### 3.1 Send the query to Cloudberry
```bash
curl -X POST -H "Content-Type: application/json" -d @count-groupby-state-day.json http://localhost:9000/berry
```
**(Note: Press `[ctrl] + c` to exit the query result mode)**

The result is the following:

```json
[  
   {  
      "state":12,
      "day":"2018-05-17T00:00:00.000Z",
      "count":1
   },
   {  
      "state":12,
      "day":"2018-09-13T00:00:00.000Z",
      "count":1
   },
   ...
   {  
      "state":72,
      "day":"2018-04-07T00:00:00.000Z",
      "count":1
   }
]
```
### 4. Enable Query Slicing (DRUM)

[Drum](http://cloudberry.ics.uci.edu/wp-content/uploads/2018/04/cloudberry-drum-query-slicing-camera-ready.pdf) is a technique to support progressive results in batches.

- ***Return per-state and per-day count of tweets that contain keywords `job` in 2018.*** 
- ***Optionally return the results progressively with an interval of 300ms.***

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "create_at",
      "relation": "inRange",
      "values": ["2018-01-01T00:00:00.000Z", "2018-12-31T23:59:59.000Z"]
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

#### 4.1 Send the query to Cloudberry
```bash
curl -X POST -H "Content-Type: application/json" -d @drum-query.json http://localhost:9000/berry
```
**(Note: Press `[ctrl] + c` to exit the query result mode)**

The result should be returned in two batches.

#### 4.5 Switch between `Accumulate` mode and `Delta` mode:

 - By default, Cloudberry returns the accumulated results progressively, i.e., the results returned in each batch are the entire aggregation numbers computed so far.
 - If you want the progressive results to be returned just for each new batch, you can just add another entry into the `options` element: `returnDelta: true`.

- ***Return per-state and per-day count of tweets that contain keywords `job` in 2018.*** 
- ***Optionally return the results progressively with an interval of 300ms in the `delta` mode.***

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "create_at",
      "relation": "inRange",
      "values": ["2018-01-01T00:00:00.000Z", "2018-12-31T23:59:59.000Z"]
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
   "returnDelta": true
  }
}
```
 - Send the query again to see the difference.

## You've finished this tutorial!  Congratulations! 

### For further information about how to use Cloudberry and contribute to the project, please refer to the Documentations in our Github Wiki.