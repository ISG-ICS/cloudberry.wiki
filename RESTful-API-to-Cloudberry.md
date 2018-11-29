# HTTP /berry

**Description**

Returns result for query as JSON. If `option.sliceMillis` > 0, which means query slicing feature is turned on, the result JSON will be an object with data under key of `value`. Otherwise, result JSON will be an array of data objects, each object being one tuple.

**Command**

```
$ curl -v -H "Content-Type: application/json" -X POST --data @query.json http://localhost:9000/berry
```
Here, we assume there's a `query.json` file under the directory you run the above command.

**Sample query.json**

```
{
  "dataset": "twitter.ds_tweet",
  "filter": [
    {
      "field": "text",
      "relation": "contains",
      "values": [
        "hi"
      ]
    }
  ],
  "select": {
  	"order": [
      "-create_at"
    ],
  	"limit": 1000000,
    "offset": 0,
    "field": [
      "id",
      "coordinate",
      "text",
      "create_at"
    ]
  }
}
```

**Sample response**

```
* TCP_NODELAY set
* Connected to localhost (::1) port 9000 (#1)
> POST /berry HTTP/1.1
> Host: localhost:9000
> User-Agent: curl/7.54.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 272
>
* upload completely sent off: 272 out of 272 bytes
< HTTP/1.1 200 OK
< Transfer-Encoding: chunked
< Content-Type: text/plain; charset=utf-8
< Date: Thu, 29 Nov 2018 06:04:54 GMT
<
[[{"id":825149630048395264},{"id":825691114032230401,"coordinate":[-84.1952,33.5641]},{"id":827216563031924737},
{"id":827523255657517056,"coordinate":[-78.328611,35.625556]},{"id":827684026743926784,"coordinate":
[-122.9838,45.4461]},{"id":828001841862565888,"coordinate":[-80.79,41.8515]},{"id":828548273006743552},
{"id":829021577505361920},{"id":829172743786475520,"coordinate":[-157.872241,21.3287572]},
{"id":831898412144488448,"coordinate":[-157.8583333,21.3069444]}]]
```
