# BOSS 2019 Tutorial for Cloudberry

Welcome to the Cloudberry tutorial at [BOSS 2019](http://boss.dima.tu-berlin.de/) co-located with [VLDB 2019](http://vldb.org/2019/)!

## I) Introduction
In this tutorial, you'll do the following steps:
 - **Get your machine**
   - We provide each of you an AWS EC2 machine. You'll register your name to access one machine and keep its IP address for use.
 - **Start Cloudberry and Twittermap**
   - Start your own Cloudberry middleware and Twittermap application on an AWS instance we provide. 
   - Test the Twittermap application to do visualization.
 - **Send example queries to Cloudberry RESTFul API**

**The following diagram illustrates the Twittermap architecture**
<img src="https://docs.google.com/drawings/d/e/2PACX-1vQ6S8p9fBMepAAEOKIVzlnVEdDlCbFkpTuopSQ4M076nEy2w21omOOTTheKwWg7NArExIrBYhrUvX3I/pub?w=729&amp;h=359">

## II) Get your AWS instance's IP address

### Open the following Google Spreadsheet
[Cloudberry BOSS 2019 AWS EC2 IPs](https://docs.google.com/spreadsheets/d/190-AR99zUsWQ70CYAknJD-ww2I6VJp6VrT7nE1XowX4/edit?usp=sharing)

### Register your name after an IP address

**Important!**

Suppose the IP address you registered is 

`ec2-35-163-10-157.us-west-2.compute.amazonaws.com`, 

let's call it `[your aws ip]`.

### Open a terminal shell to connect to your AWS machine:

```bash
ssh boss@[your aws ip]
```

Type password: `boss`

If you see the following message, you're in! ^^
```bash
Last login: Wed Aug 21 17:31:55 2019 from dhcp-v097-215.mobile.uci.edu

       __|  __|_  )
       _|  (     /   Amazon Linux 2 AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-2/
4 package(s) needed for security, out of 12 available
Run "sudo yum update" to apply all updates.
[boss@ip-172-31-29-92 ~]$ 
```

## III) System settings
* 8GB memory
* 2 vCPUs
* OS: Amazon Linux
* Installed Software:
  * Java 8 SDK 
  * sbt 0.13 (Scala building tool)
  * AsterixDB
* Data:
  * Sample tweets (1M): 2018-01-01 ~ 2019-08-24

## IV) Start Cloudberry and Twittermap

> **Note**
> Backend database (AsterixDB) is already installed and started.
> Web console of AsterixDB is at `http://[your aws ip]:19001`

### 1. Start Cloudberry

#### 1.1 Go to a directory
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

### 2. Start TwitterMap

#### 2.1 Open a new terminal shell to connect to the AWS machine
```bash
ssh boss@[your aws ip]
```

#### 2.2 Go to the following directory
```bash
cd ~/cloudberry/examples/twittermap
```

#### 2.3 Start Twittermap
```bash
sbt "project web" "run 9001"
```

Wait until the shell prints the following messages:
```bash
--- (Running the application, auto-reloading is enabled) ---

[info] p.c.s.NettyServer - Listening for HTTP on /0:0:0:0:0:0:0:0:9001

(Server started, use Ctrl+D to stop and go back to the console...)
```

### 3 Visualizing tweets

Use your Web browser to open the link `http://[your aws ip]:9001`. The first time you open the page, it could take up to several minutes to show the following Web page.

(Note: Firefox users need to go to `about:config` and change `privacy.trackingprotection.enabled` to `false` and restart Firefox.)

![twittermap-screenshot](http://cloudberry.ics.uci.edu/wp-content/uploads/2019/08/boss-tutorial-screen-shot.png)

**Congratulations!** You have successfully set up TwitterMap using Cloudberry and AsterixDB!

> **ATTENTION!** To see the power of Cloudberry, don't issue new queries or different keywords during the workshop  to see the power of DRUM and Views

### 4 Test Twittermap

Type the keyword **hurricane** in the input box and press enter. Test the zoom in zoom out and Normalize features.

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

### 3.1. Select a query based on a filtering condition

***Return the tweet where the tweet's ID is equal to a specific value***

 - **Use case in Twittermap** 

Hover over a tweet point on the scatterplot map:

![pinmap-query](https://docs.google.com/drawings/d/e/2PACX-1vScHA9b9wamaPmVnB1DJTrme9zv-UUHoNRYKWeCZDkWcekl64pYad2AbqTC9hmZN0cYZLOdFHX_NMPE/pub?w=955&h=606)

 - **Copy the `id` value from the hyperlink and paste to the `values` entry in the following query**

![pinmap-query-id](https://docs.google.com/drawings/d/e/2PACX-1vQ0hW4stAuhxDxXN5eKTndJRFSgaWKyxfn5Ac0eWy3K0gNUyLmG73GkOSzl4Xmq50m9hS96-BqrMb40/pub?w=158&h=100)

```json
{
  "dataset": "twitter.ds_tweet",
  "filter": [{
    "field": "id",
    "relation": "=",
    "values": "971158684087668736"
  }],
  "select" : {
    "order" : [],
    "limit": 1,
    "offset" : 0,
    "field": ["*"]
  }
}
```

### 3.2. Group-By on a categorical attribute

***Return per-state count of tweets containing the keyword `happy`***

**Use Case in Twittermap: choropleth map** 


![countmap-query](http://cloudberry.ics.uci.edu/wp-content/uploads/2019/08/boss-tutorial-countmap-query.png)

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

### 3.3. Exploit the materialized views

Repeat step 2 and see the newly added view on **happy**

Query the same keyword and adding one more condition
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

### 3.4. Group-By on a numerical attribute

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

### 3.5. Expensive Query without Slicing

- ***Return per-state count of tweets containing the keyword `job`.*** 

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
  }
}
```

If no materialized view is available for a popular keyword, the query could take a long time (6~8 seconds). We will next show how to address this long-latency issue.

### 3.6. Using the Drum technique to do slicing of expensive queries [drum.json]

[Drum](http://cloudberry.ics.uci.edu/wp-content/uploads/2018/04/cloudberry-drum-query-slicing-camera-ready.pdf) is a technique to support progressive results in batches.  The following is an example query:

- ***Return per-state count of tweets containing the keyword `job`.*** 
- ***Optionally return the results progressively with an interval of 500ms.***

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

#### 3.7. Switch between the `Accumulate` mode and the `Delta` mode [delta.json]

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

## Congratulations!  You've successfully finished this tutorial!  

For further information about how to use Cloudberry, please refer to the [wiki](https://github.com/ISG-ICS/cloudberry/wiki) pages.

***

### (Note: To restart Asterixdb)
```bash
cd ~/apache-asterixdb-0.9.5-SNAPSHOT/opt/local/bin
./stop-sample-cluster.sh
```

Wait until the cluster is stopped then start it again
```bash
./start-stample-cluster.sh
```