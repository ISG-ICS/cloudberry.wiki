# BOSS 2019 Tutorial for Cloudberry

Welcome to BOSS 2019 Tutorial for Cloudberry!

## I Introduction
In this tutorial, you'll do the following things:
 - **Get your machine**
   - We provide each of you an AWS EC2 machine, you'll register your name to obtain one machine and keep the IP address of that machine for use.
 - **Deploy Twittermap, Cloudberry and AsterixDB**
   - Deploy your own whole stack Twittermap application, Cloudberry middleware and AsterixDB database on an Amazon AWS EC2 machine that we provide you. 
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

