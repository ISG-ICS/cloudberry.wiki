### Generator’s diff:
- quote: ` -> "
- full text search syntax (differ in **parseTextRelation**)
- insert & replace syntax (differ in **parseCreate**, **parseUpsertMeta**, **parseAppend**)
- SqlDataType (differ in **fieldType2MySQLType**): 
   - tinyint -> smallint, 
   - datetime -> timestamp
- support Bag type (i.e. support hashtags as array format)
   - added **parseUnnest**
   - added **parseBagRelation** (TODO)
   - added case “Bag" in **fieldType2MySQLType**
- different geo format (differ in **parseGeoCell**): 
   - can return as an array, complicated syntax in MySQL like st_asText, st_fromGeoText can be removed.

### Connector :
- the same

### Front-end common/service.js:
- added **hashTagRequest**

### Frontend schema in MySqlMigration :
- added hashtags & user_mentions

### Backend TwitterDataStoreForSQL:
- added hashtags & user_mentions

