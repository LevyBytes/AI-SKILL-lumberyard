# Game Metrics Cloud Gem: Game Metrics Cloud Gem

<a id="source-game-metrics-cloud-gem"></a> <a id="source-game-metrics-cloud-gem-1"></a>

****

| --- |
|  This cloud Gem is deprecated and no longer supported. Part of its functionality is broken since it depended on the Cloud Gem Portal, which Lumberyard 1.28 removed. Documentation covering this Gem from earlier Lumberyard versions is available in the [Documentation Archive].  |

The Game Metrics cloud gem lets you gather event data about player behavior, which you can then analyze or use to set off event actions. Under the hood, the Cloud Gem Framework service API takes in events, Amazon S3 stores the data, Amazon Athena runs the queries, and Amazon QuickSight draws the visuals.

Enabling this gem gives you the ability to do the following:
+ See realtime data on the users currently playing the game.
+ Query and report on player behavior across time.
+ Picture player activity within the game world.
+ Capture player events even when players are offline.

**Note**
The Game Metrics cloud gem works only in regions that support FIFO. For details, refer to [Amazon SQS FIFO (First-In-First-Out) Queues] in the *Amazon Simple Queue Service Developer Guide*.

**Example Overview**
The diagram below shows how AWS services handle game events.

Illustration: Create gameplay events with the Metrics Sample level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-metrics-gem.md)).

Whenever events come out of your game, here is what takes place:

1. REST requests carrying events land first at the Amazon API Gateway Lambda handler named `FIFO_producer` (producer). The producer splits the request into smaller pieces so each upload stays within 256KB, the largest payload an SQS message accepts. Since one event, attributes and all, can't go beyond 256KB, the producer raises an error on any event that does.

1. An SQS message gets handled by a Lambda process named `FIFO_consumer` (consumer).

1. The consumer fires every five minutes and clones itself whenever either of these holds:
   + SQS queue growth tops 5%, a check that runs every 15 seconds.
   + SQS queue count climbs past 3000 messages.

Within its five-minute lifespan the consumer works through as many SQS messages as it can, rolls up same-type events into one parquet file, and writes that file to a particular S3 key.

1. A separate Lambda function named `amoeba_generator` fires every 20 minutes and merges all files under one key path into a single file. Doing so maximizes IO (input/output) throughput when the database loads the files. AWS Glue crawlers comb the data bucket and work out a shared schema; that schema defines the tables Athena draws on.

1. Through AWS Glue, the S3 files become queryable by Athena. AWS Glue refreshes Athena's database schema once an hour. The S3 event data is partitioned (indexed) by the hour, so the finest granularity available when querying Athena partitions is hourly.
**Note**
Querying along partitions can cut costs sharply and speed queries up. For details, refer to [Partitioning Data] in the *Amazon Athena User Guide*.

By default, the Game Metrics cloud gem ships with these Athena partitions:

****

| Partitions | Description |
| --- | --- |
| `p_event_name` | Name of the event. |
| `p_server_timestamp_strftime ` | Server time stamp (UTC) of the event in the format %Y%m%d%H0000. |
| p_server_timestamp_year | Year of the server time stamp (UTC). |
| p_server_timestamp_month | Month of the server time stamp (UTC). |
| `p_server_timestamp_day` | Day of the server time stamp (UTC). |
| p_server_timestamp_hour | Hour of the server time stamp (UTC). |
| p_event_source | Data source of the event. The default value is "cloudgemmetric" or "cloudgemdefectreporter". |
| `p_client_build_identifier` | Build identifier associated with the event. |
| `p_data_sensitivity` | Encryption level of the data. |
| `p_event_schema_hash` | Hash of the event schema. |
