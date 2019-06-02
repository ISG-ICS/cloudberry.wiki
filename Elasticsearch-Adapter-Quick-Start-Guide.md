# Quick Start for Elasticsearch Adapter

This page includes instructions on how to use Elasticsearch and Cloudberry to setup a small instance of TwitterMap on a local machine.

## System requirements: 

* Linux or MacOS

## Step 1: Download elasticsearch 6.7.* (in this example 6.7.2)

### Step 1.1: Move to your home directory

    `cd ~`

### Step 1.2: Download elasticsearch

    `wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.7.2.tar.gz`

### Step 1.3: Uncompress this file

    `tar -xzf elasticsearch-6.7.2.tar.gz`

### Step 1.4: Move to `elasticsearch-6.7.2/` directory

    `cd elasticsearch-6.7.2/`

## Step 2: Start elasticsearch

### Step 2.1: Run elasticsearch

* `./bin/elasticsearch`

* Or start on daemon mode: `./bin/elasticsearch -d -p pid`

    * To shutdown elasticsearch on daemon mode, kill the process ID in the pid file
        
        `pkill -F pid`

## Step 3: Create Index

There are 4 index and 1 index template to create:

### Step 3.1: Create twitter.dscountypopulation

    ```
    curl -X PUT "http://localhost:9200/twitter.dscountypopulation" -H 'Content-Type: application/json' -d '
    { 
        "settings": {
            "index" : {
                "max_result_window" : 2147483647,
                "number_of_replicas": 0,
                "number_of_shards": 1,
            }
        }
    }
    '
    ```

### Step 3.2: Create twitter.dsstatepopulation

    ```
    curl -X PUT "http://localhost:9200/twitter.dsstatepopulation" -H 'Content-Type: application/json' -d '
    { 
        "settings": {
            "index" : { 
                "max_result_window" : 2147483647,
                "number_of_replicas": 0,
                "number_of_shards": 1,
            }
        } 
    }
    '
    ```

### Step 3.3: Create twitter.dscitypopulation

    ```
    curl -X PUT "http://localhost:9200/twitter.dscitypopulation" -H 'Content-Type: application/json' -d '
    { 
        "settings": {
            "index" : { 
                "max_result_window" : 2147483647,
                "number_of_replicas": 0,
                "number_of_shards": 1,
            }
        } 
    }
    '
    ```

### Step 3.4: Create twitter.ds_tweet

    ```
    curl -X PUT "localhost:9200/twitter.ds_tweet" -H 'Content-Type: application/json' -d'
    {
        "mappings" : {
            "_doc" : {
                "properties" : {    
                    "create_at" : {"type": "date", "format": "strict_date_time"},
                    "text": {"type": "text", "fields": {"keyword": {"type": "keyword","ignore_above": 256}}},
                    "id": {"type" : "long"},
                    "hashtags": {"type": "text", "fields": {"keyword": {"type": "keyword","ignore_above": 256}}},
                    "in_reply_to_status": {"type" : "object", "enabled": false},
                    "in_reply_to_user": {"type" : "object", "enabled": false},
                    "favorite_count": {"type" : "object", "enabled": false},
                    "lang": {"type" : "object", "enabled": false},
                    "is_retweet": {"type" : "object", "enabled": false},
                    "coordinate": {"type" : "object", "enabled": false},
                    "user_mentions": {"type" : "object", "enabled": false},
                    "user.id": {"type" : "object", "enabled": false},
                    "user.name": {"type" : "object", "enabled": false},
                    "user.screen_name": {"type" : "object", "enabled": false},
                    "user.lang": {"type" : "object", "enabled": false},
                    "user.location": {"type" : "object", "enabled": false},
                    "user.profile_image_url": {"type" : "object", "enabled": false},
                    "user.create_at" : {"type": "date", "format": "strict_date_time"},
                    "user.description": {"type" : "object", "enabled": false},
                    "user.followers_count": {"type": "object", "enabled": false},
                    "user.friends_count": {"type": "object", "enabled": false},
                    "user.statues_count": {"type": "object", "enabled": false},
                    "place.country": {"type": "object", "enabled": false},
                    "place.country_code": {"type": "object", "enabled": false},
                    "place.bounding_box": {"type" : "object", "enabled": false},
                    "place.full_name": {"type": "object", "enabled": false},
                    "place.id": {"type": "object", "enabled": false},
                    "place.name": {"type": "object", "enabled": false},
                    "place.place_type": {"type": "object", "enabled": false},
                    "geo_tag.stateName": {"type" : "object", "enabled": false},
                    "geo_tag.countyName": {"type" : "object", "enabled": false},
                    "geo_tag.cityName": {"type" : "object", "enabled": false},
                    "geo_tag.stateID": {"type": "long"},
                    "geo_tag.countyID": {"type": "long"},
                    "geo_tag.cityID": {"type": "long"}
                }
            }
        },
        "settings": {
            "index": {
            "max_result_window": 2147483647,
            "number_of_replicas": 0,
            "number_of_shards": 4,
            "sort.field": "create_at",
            "sort.order": "desc"
            }
        }
    }
    '
    ```

### Step 3.5: Create template for view table

    ```
    curl -X PUT "localhost:9200/_template/twitter" -H 'Content-Type: application/json' -d'
    {
        "index_patterns": ["twitter.ds_tweet_*"],
        "mappings" : {
            "_doc" : {
                "properties" : {    
                    "create_at" : {"type": "date", "format": "strict_date_time"},
                    "text": {"type": "text", "fields": {"keyword": {"type": "keyword","ignore_above": 256}}},
                    "id": {"type" : "long"},
                    "hashtags": {"type": "text", "fields": {"keyword": {"type": "keyword","ignore_above": 256}}},
                    "in_reply_to_status": {"type" : "object", "enabled": false},
                    "in_reply_to_user": {"type" : "object", "enabled": false},
                    "favorite_count": {"type" : "object", "enabled": false},
                    "lang": {"type" : "object", "enabled": false},
                    "is_retweet": {"type" : "object", "enabled": false},
                    "coordinate": {"type" : "object", "enabled": false},
                    "user_mentions": {"type" : "object", "enabled": false},
                    "user.id": {"type" : "object", "enabled": false},
                    "user.name": {"type" : "object", "enabled": false},
                    "user.screen_name": {"type" : "object", "enabled": false},
                    "user.lang": {"type" : "object", "enabled": false},
                    "user.location": {"type" : "object", "enabled": false},
                    "user.profile_image_url": {"type" : "object", "enabled": false},
                    "user.create_at" : {"type": "date", "format": "strict_date_time"},
                    "user.description": {"type" : "object", "enabled": false},
                    "user.followers_count": {"type": "object", "enabled": false},
                    "user.friends_count": {"type": "object", "enabled": false},
                    "user.statues_count": {"type": "object", "enabled": false},
                    "place.country": {"type": "object", "enabled": false},
                    "place.country_code": {"type": "object", "enabled": false},
                    "place.bounding_box": {"type" : "object", "enabled": false},
                    "place.full_name": {"type": "object", "enabled": false},
                    "place.id": {"type": "object", "enabled": false},
                    "place.name": {"type": "object", "enabled": false},
                    "place.place_type": {"type": "object", "enabled": false},
                    "geo_tag.stateName": {"type" : "object", "enabled": false},
                    "geo_tag.countyName": {"type" : "object", "enabled": false},
                    "geo_tag.cityName": {"type" : "object", "enabled": false},
                    "geo_tag.stateID": {"type": "long"},
                    "geo_tag.countyID": {"type": "long"},
                    "geo_tag.cityID": {"type": "long"}
                }
            }
        },
        "settings": {
            "index": {
            "max_result_window": 2147483647,
            "number_of_replicas": 0,
            "number_of_shards": 4,
            "refresh_interval": "60s",
            "sort.field": "create_at",
            "sort.order": "desc"
            }
        }
    }
    '
    ```

### Step 3: Insert data

### Step 3.1: Move the data files to the elasticsearch directory: `~/elasticsearch`

Data files include:

* `twitter.json`

* `statePopulation.json`

* `cityPopulation.json`

* `countyPopulation.json`


### Step 3.2: **Under the elasticsearch directory**, run the following commands to ingest data

* `curl -o /dev/null -H "Content-Type: application/json" -XPOST "localhost:9200/twitter.dscitypopulation/_doc/_bulk?pretty&refresh" --data-binary "@cityPopulation.json"`

* `curl -o /dev/null -H "Content-Type: application/json" -XPOST "localhost:9200/twitter.dscountypopulation/_doc/_bulk?pretty&refresh" --data-binary "@countyPopulation.json"`

* `curl -o /dev/null -H "Content-Type: application/json" -XPOST "localhost:9200/twitter.dsstatepopulation/_doc/_bulk?pretty&refresh" --data-binary "@statePopulation.json"`

* `curl -o /dev/null -H "Content-Type: application/json" -XPOST "localhost:9200/twitter.ds_tweet/_doc/_bulk?pretty&refresh" --data-binary "@twitter.json"`

## Step 4: Change configuration of Cloudberry & Twittermap

### Step 4.1: Change Cloudberry's configuration

Change directory to `/cloudberry/cloudberry/neo/conf/application.conf`

* Comment line 89 and 96, which are the asterixDB configurations

    * line 89: `asterixdb.url = "http://localhost:19002/query/service"`

    * line 96: `asterixdb.lang = SQLPP`

* Uncomment line 93 and 101, which are the elasticsearch configurations

    * line 93: `#elasticsearch.url = "http://localhost:9200"`

    * line 101: `#asterixdb.lang = elasticsearch`

### Step 4.2: Change Twittermap's configuration

Change directory `cloudberry/examples/twittermap/web/conf/application.conf`

Change line 94 & line 96:

* line 94: `startDate = "2016-01-01T00:00:00.000"`

* line 96: `endDate = "2018-06-01T00:00:11.000"`

## Step 5: Now you can start Cloudberry and Twittermap as normal!