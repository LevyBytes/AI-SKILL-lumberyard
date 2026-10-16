# Freeing Up AWS Resources: Amazon DynamoDB

<a id="source-amazon-dynamodb"></a>

At a command prompt, run the command below to display the DynamoDB tables present in the current region.

```
aws dynamodb list-tables
```

When you need a different region, add the *--region *region_name** argument, like so.

```
aws --region us-west-2 dynamodb list-tables
```

Pipe that table listing into a text file with a command along these lines.

```
aws dynamodb list-tables >ddb_table_list.txt 
```

In this example the output lands in a text file named `ddb_table_list.txt`.

Deleting a DynamoDB table through the AWS CLI follows this syntax.

```
aws dynamodb delete-table --table-name table_name
```

To build a shell script that wipes many or all tables together, edit the text file holding the `list-tables` output. Run a find-and-replace so that each table name is prefixed with the `aws dynamodb delete-table` command, then run a second find-and-replace to strip the trailing double quote and comma from every line. You end up with something like the following.

```
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemDynamicContent-hash-StagingSettingsTable
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemInGameSurvey-hash-AnswerAggregations
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemInGameSurvey-hash-Answers-hash
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemInGameSurvey-hash-Questions
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemInGameSurvey-hash-Surveys
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemLeaderboard-hash-BannedPlayerTable
```

Rename the file with a `.cmd` or `.bat` extension (on Windows) and you can run the script to clear all the tables at once.

For further detail on the DynamoDB CLI commands, refer to [dynamodb].


Prerequisites: [owning command, object or section context](the-cloud-canvas-cleanup-tool.md).
