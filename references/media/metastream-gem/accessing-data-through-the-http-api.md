# Metastream Gem: Accessing Data through the HTTP API

<a id="source-accessing-data-through-the-http-api"></a>

Game data you've surfaced through Metastream is reachable via the HTTP API's Get requests, after which JavaScript can be used to work with it.

**`
Hands back a file out of the document root — HTML, JS, CSS, images, sounds, resources, or assets.
The data path is held back for Metastream's own data, so anything saved into `document_root/data/` stays unreachable.

**`
Hands back the set of Metastream tables holding `key=value` pairs.

**`
Hands back every Metastream key in the named table.
Grab several key-value pairs at once by giving the keys as a comma-separated list — for example, `

**`
Hands back the value of the named key in the named table.
Several `key=value` pairs can come back in one request when you separate the keys you want with commas. For example, 
To pull every key and value for a table: 

Data requests are returned in the following format:

****

| Request | Return |
| --- | --- |
| /data | { "tables": [ "table1", "table2", ... ] } |
| /data?table=table_name | { "keys": [ "key1", "key2", ... ] } |
| /data?table=table_name&key=key_name | { "key_name": value } |
| /data?table=table_name&key=keys_list | { "key1": value1, "key2": value2, ... } |
