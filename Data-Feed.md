
### [Link to data feed pipeline diagram](https://docs.google.com/document/d/10XG9CKm7W1kOy8LjZwDr1AnT9fvPRx-w5xNKtbtw1dg/edit)

To use AsterixDB’s data feed, we need to open a socket using AQL to listen to connections. Example AQL, see cloudberry/noah/src/main/resources/aql/feed.aql. 
Then create a socketAdapterClient to connect to AsterixDB’s socket and send records to AsterixDB through the socket. 

##### FeedSocketAdapterClient
FeedSocketAdapterClient could initialize a socket connection with AsterixDB and send records to AsterixDB. It contains three important functions:
* initialize(): should be called after new a FeedSocketAdapterClient object. It sets up socket connection with AsterixDB.
* ingest(String record): sends a record to AsterixDB through the socket.
* finalized(): should be called after the feed ends. It closes the socket.

Both FileFeedDriver and TwitterFeedStreamDriver create a FeedSocketAdapterClient object and call ingest function to send records to AsterixDB.

##### FileFeedDriver
It feeds data from an adm file to AsterixDB. First, it initializes a FeedSocketAdapterClient. Then, it reads record from file line by line and calls FeedSocketAdapterClient.ingest to send the record to AsterixDB.

To use the FileFeedDriver, run fileFeed.sh

##### TwitterFeedStreamDriver
This class is the current pipeline which fetches real time twitter data and feeds the data to AsterixDB.
The procedure is:
* Use twitter streaming API to fetch real time twitter data.
* For every tweet, geotag it, convert it from json format to adm format.
* Call FeedSocketAdapterClient.ingest to send the record to AsterixDB.

To use TwitterFeedStreamDriver, modify and run streamFeed.sh
