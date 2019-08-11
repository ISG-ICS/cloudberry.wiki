## `Deregister` End Point
You may also deregister a dataset from Cloudberry. 

To do so, you can send a JSON request as following to the `/admin/deregister` path.

```json
{
    "dataset": "twitter.ds_tweet"
}
```

Example command is as following:

```bash
curl -X POST -H "Content-Type: application/json" -d @JSON_FILE_NAME http://localhost:9000/admin/deregister
```