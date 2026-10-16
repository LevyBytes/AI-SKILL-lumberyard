# Calling a Game API: Using the Request Job to Call an API, Using Lua to Call an API

<a id="source-using-the-request-job-to-call-an-api"></a> <a id="source-using-lua-to-call-an-api"></a>

There are cases where you want tighter control over the way your background jobs run. You might, for example, want to switch the thread pool certain requests draw on, or run several requests on a background thread. Making such adjustments is possible by driving the generated request job classes yourself.

At its most basic, the request job class can be used as the example below shows. This matches the code on line 452 of the generated request component.

```
PutAdminMessagesRequestJob* job = PutAdminMessagesRequestJob::Create(
    [responseHandler, this](PutAdminMessagesRequestJob* job)
    {
        // Handle success
        responseHandler->HandlePutAdminMessagesSuccess(job, m_entity);
    },
    [responseHandler, this](PutAdminMessagesRequestJob* job)
    {
        // Handle error
        responseHandler->HandlePutAdminMessagesError(job, m_entity);
    }
);
            
job->parameters.msg = msg;
job->parameters.msg_id = msg_id;
            
job->Start();
```

For more ways to put the request job class to use, dig into the `ServiceApiRequestJob` class definition and consult [Running AWS API Jobs Using the Cloud Gem Framework ](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-aws-api-jobs.md).

### Using Lua to Call an API

Firing a service API from a Lua script is demonstrated by the code example below.

```
-- Service status getter 
local leaderboardstatusgetter = {
    Properties = {
    }
}

function leaderboardstatusgetter:OnActivate()
    self.notificationHandler = CloudGemLeaderboardNotificationBus.Connect(self, self.entityId)
    CloudGemLeaderboardRequestBus.Event.GetServiceStatus(self.entityId, nil)
end

function leaderboardstatusgetter:OnDeactivate()
    self.notificationHandler:Disconnect()
end

function leaderboardstatusgetter:OnGetServiceStatusRequestSuccess(response)
    Debug.Log(response.status)
end

function leaderboardstatusgetter:OnGetServiceStatusRequestError(error)
    Debug.Log(error.message)
end

return leaderboardstatusgetter
```


Prerequisites: [owning section or bus context](calling-an-api-from-c.md).
