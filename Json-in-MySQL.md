

# Json in MySQL can be:

(Details can be found at: https://dev.mysql.com/doc/refman/5.7/en/json-function-reference.html)

- Created: 

  - JSON_ARRAY: create json array

    ```
    mysql> SELECT JSON_ARRAY(1, "abc", NULL, TRUE, CURTIME());
    +---------------------------------------------+
    | JSON_ARRAY(1, "abc", NULL, TRUE, CURTIME()) |
    +---------------------------------------------+
    | [1, "abc", null, true, "11:30:24.000000"]   |
    +---------------------------------------------+
    ```

  - JSON_OBJECT: create json {[key, val],[key,val],…}

- Searched

  - JSON_CONTAINS: boolean

  - JSON_SEARCH: return path to value within json

  - JSON_EXTRACT: get value from json array or object

    ```
    mysql> SELECT JSON_EXTRACT('[10, 20, [30, 40]]', '$[1]');
    +--------------------------------------------+
    | JSON_EXTRACT('[10, 20, [30, 40]]', '$[1]') |
    +--------------------------------------------+
    | 20                                         |
    +--------------------------------------------+

    mysql> SELECT c->"$.id" FROM jemp;
    is equal to:
    mysql> SELECT JSON_EXTRACT(c, "$.id") FROM jemp;
    ```

  - **JSON_CONTAINS_PATH**: whether json contains any data at path

    ```
    mysql> SET @j = '{"a": 1, "b": 2, "c": {"d": 4}}';
    mysql> SELECT JSON_CONTAINS_PATH(@j, 'all', '$.a', '$.e');
    +---------------------------------------------+
    | JSON_CONTAINS_PATH(@j, 'all', '$.a', '$.e') | ('all' or 'one')
    +---------------------------------------------+
    |                                           0 |
    +---------------------------------------------+
    ```

  - JSON_KEYS: return keys of json object

- Modified

  - JSON_APPEND:

    ```
    mysql> SET @j = '{"a": 1, "b": [2, 3], "c": 4}';
    mysql> SELECT JSON_ARRAY_APPEND(@j, '$.b', 'x');
    +------------------------------------+
    | JSON_ARRAY_APPEND(@j, '$.b', 'x')  |
    +------------------------------------+
    | {"a": 1, "b": [2, 3, "x"], "c": 4} |
    +------------------------------------+
    ```

  - JSON_ARRAY_APPEND

  - JSON_ARRAY_INSERT

  - JSON_INSERT

  - JSON_MERGE

  - JSON_REMOVE

  - JSON_REPLACE

  - JSON_SET: insert or update

- Return JSON value's attributes

  - JSON_DEPTH: 

    ```
    JSON_DEPTH('[10, {"a": 20}]') = 3
    ```

  - JSON_LENGTH: 

    ```
    JSON_LENGTH('[1, 2, {"a": 3}]') = 2
    ```

  - JSON_TYPE: return object or array or dataType (integer or boolean...)

  - JSON_VALID: validate json format

- Stackoverflow about converting JSON_ARRAY to rows: https://stackoverflow.com/questions/39906435/convert-json-array-in-mysql-to-rows