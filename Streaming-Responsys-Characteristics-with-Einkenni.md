# Streaming Responsys Characteristics with Einkenni  
Dickson Lui - dlui@strava.com ; on behalf of Client Platforms - corex@strava.com  

##SUMMARY  
Responsys, which holds a large database table of athlete characteristics used for targeting/marketing purposes, is only updated periodically (once a day). The Einkenni populator currently consumes events from Kafka and updates the Cassandra database in real time. We would like Einkenni to also update our Responsys athlete characteristic tables in real time.

##MOTIVATION/GOALS
By updating the Responsys tables in real time, things like trigger e-mails will be possible and much more time-relevant. Also, the Client Platforms team recently integrated Responsys into our mobile clients, which will make targeted and triggered push notifications possible for the Marketing team. There is a lot of overhead saved here because there are no code changes necessary. Any Responsys admin is able to design and create new push notifications in Responsys.

##OVERVIEW
The main component will be a Responsys client written in Scala. On startup, the client will first authenticate with the Responsys servers to receive our authentication token (which expires after two hours) and API endpoint. After initialization, the Responsys client is ready to update the Responsys servers. When the Einkenni populator sends a batch of `Change` to the Thrift client, the Responsys client will hook into that same method and also send a batch update on the `athleteId` to Responsys.

Note: Not every event will need to be updated in real time on Responsys, so we will have to specify which Processors to run that may be different from. There also may be some extra work needed to add events that have not been created yet.

##DETAILED DESIGN
Make a call to Responsys server to authorize and get our endpoint:  

    val response : HttpResponse[String] = Http("https://login5.responsys.net/rest/api/v1.1/auth/token")
    .postForm(Seq("user_name" -> "StravaEngineering", "password" -> "Strive-17-Sprinter", "auth_type" -> "password"))

You will get a response of the format:  

    {
        "authToken": "E8rLedJJWDwLysCyKwznS0FKBTcLDnf0YJaB3PYj6dg-oLQ", 
        "endPoint": "https://api5-014.responsys.net", 
        "issuedAt": 1486774334679
    }

Have authorization token and API endpoint. When batch of changes come in, process them into key value pairs and send them to Responsys.

    val response : HttpResponse[String] = Http("endpoint/rest/api/v1.1/lists/{listName}/listExtensions/{petName}/members").postForm(Seq(<key> -> <value>, <key2> -> <value2>)))

* Thought: Should we use finagle for this? Or use ScalaJ-HTTP since I planned to integrate it anyway? Needs more looking into.

Reauthorize token when two hour expiration limit has elapsed.

    response.onError( resp =>
        if (resp == AUTHORIZATION_FAILED) {
            getAuthorizationToken()
            retryResponsysUpdate()

* Thought: Should we reauthorize before the time is up so requests will never have to fail and retry?

##CAVEATS
I am unsure whether or not pulling in `scalaj-http` is the right solution since we already have a loaded networking solution in Finagle. However, there were some intricacies surrounding how Responsys requires the request to be structured that made it difficult to code in Finagle, but extremely easy in `scalaj-http`.

##TESTING
I don't foresee adding this making a significant impact on other systems. However, we will need to thoroughly test the functioning of the Responsys client, which includes:

* Verify that set-up and authorization works properly
* Verify that the client is able to send updates to Responsys
* Verify that the client is able to reauthorize after token has expired, and is able to continue updating Responsys
* Verify that the changes are reflected in Responsys

##PRIVACY
There could be some slight concerns about us hosting all of these athlete characteristics on a marketing platform, but we are already doing it. We just want to keep it updated.

##SECURITY
Currently, we are sending out the username and password of our Responsys account in a POST to the Responsys server. Could be an issue.

##DEPLOYMENT AND MONITORING
??? Question marks. Have never done this before.