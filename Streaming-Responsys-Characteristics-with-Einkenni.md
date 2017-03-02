# Streaming Responsys Characteristics with Einkenni  
Dickson Lui - dlui@strava.com ; on behalf of Client Platforms - corex@strava.com  

##SUMMARY  
Responsys holds a large database table of athlete characteristics used for targeting/marketing purposes. The Einkenni populator currently consumes events from Kafka and updates the Cassandra database in real time. We would like Einkenni to also update our Responsys athlete characteristic tables in real time.

##MOTIVATION/GOALS
By updating the Responsys tables in real time, things like trigger e-mails will be possible and much more time-relevant. Also, the Client Platforms team recently integrated Responsys into our mobile clients, which will make targeted and triggered push notifications possible for the Marketing team. There is a lot of overhead saved here because there are no code changes necessary. Any Responsys admin is able to design and create new push notifications in Responsys.

##OVERVIEW
The main component will be a Responsys client written in Scala. On startup, the client will first authenticate with the Responsys servers to receive our authentication token (which expires after two hours) and API endpoint. After initialization, the Responsys client is ready to update the Responsys servers. When the Einkenni populator sends a batch of `Change` to the Thrift client, the Responsys client will hook into that same method and also send a batch update on the `athleteId` to Responsys. 

The events that should trigger an update (and the fields that the event should update) to Responsys are:
* **NEW ATHLETE JOINS STRAVA**  
Insert a new record into the CONTACT_LIST table and populate the following fields:
    * ATHLETE_ID
    * EMAIL
    * PERMISSION_STATUS
    * FIRST_NAME
    * LAST_NAME
    * LANG_LOCALE  
This should hook into AthleteProcessor (? how to distinguish whether this is a new athlete vs a changed athlete ?)  

* **USER UPLOADS FIRST ACTIVITY**  
Insert a new record into the PET (Profile Extension Table) FIRST_UPLOAD_PET and populate the following fields:
    * FIRST_UPLOAD_DATE
    * FIRST_UPLOAD_ACTIVITY_ID
    * FIRST_UPLOAD_DISTANCE
    * FIRST_UPLOAD_ACTIVITY_TITLE
    * FIRST_UPLOAD_MOVING_TIME
    * FIRST_UPLOAD_ELEVATION_GAIN
    * FIRST_UPLOAD_ACTIVITY_TYPE
    * FIRST_UPLOAD_MEASUREMENT_PREFERENCE
    * FIRST_UPLOAD_DEVICE_ID
    * HAS_GPS
    * HAS_HR
    * IS_PRIVATE  
This should hook into `LastActivityProcessor` which has a key for the user's first activity (?)  

* **PREMIUM STATUS CHANGES**  
Update the field USER_STATUS in the CONTACT_LIST table. Possible states are:
    * Free
    * Premium
    * Premium_Trial
    * Premium_Trial_Dismissed
    * Premium_Trial_Offered  
Don't think these events exist at the moment. AthleteChangedProcessor and PremiumTrialProcessor have some related data, but not quite this data.  

* **LAST TIMESTAMP ACTIVE**  
Contains a timestamp of the user’s last client activity. This should reflect activity uploads, feed views and activity pageviews, just like in our MAU accounting. The field to be updated is LAST_ACTIVE in the CONTACT_LIST table.
    * Timing: This data doesn’t have to be real-time but can be batched every hour to reduce the number of records we update and how frequently.  
Probably will make use of ViewProcessors. 


##DETAILED DESIGN
Make a call to Responsys server to authorize and get our endpoint by sending the following request:

    Service URL: /rest/api/v1.1/auth/token
    Request Method: POST
    Request Parameters:
	user_name=<USER_NAME>
	password=<PASSWORD>
	auth_type=password
		
ScalaJ-HTTP code:

    val response : HttpResponse[String] = Http("https://login5.responsys.net/rest/api/v1.1/auth/token")
    .postForm(Seq("user_name" -> "StravaEngineering", "password" -> "Strive-17-Sprinter", "auth_type" -> "password"))

You will get a response of the format:  

    {
        "authToken": "E8rLedJJWDwLysCyKwznS0FKBTcLDnf0YJaB3PYj6dg-oLQ", 
        "endPoint": "https://api5-014.responsys.net", 
        "issuedAt": 1486774334679
    }

Now we have our authorization token and API endpoint and are ready to start sending updates to Responsys. When batch of changes come in, process them into key value pairs and send them to Responsys.

    val response : HttpResponse[String] = Http("endpoint/rest/api/v1.1/lists/{listName}/listExtensions/{petName}/members").postForm(Seq(<key> -> <value>, <key2> -> <value2>)))

Depending on the event, we need to hit a slightly different URI. For example, when adding a table entry to the CONTACT_LIST table, I would POST to the following:  
`https://api5-014.responsys.net/rest/api/v1.1/lists/CONTACTS_LIST/`  
with the relevant athlete ID and query parameters  
  
For the first activity upload event, I would add POST to the following:  
`https://api5-014.responsys.net/rest/api/v1.1/lists/CONTACTS_LIST/listExtensions/ACTIVITY_PET/`  
likewise with the relevant athlete ID and query parameters  

* Thought: Should we use finagle for this? Or use ScalaJ-HTTP since I planned to integrate it anyway? Needs more looking into.

The authorization token retrieved in the beginning only lasts for two hours. To prevent unnecessary downtime and give some room for failure, we will refresh the authorization token after 1 hour and 55 minutes by sending the following request:

    Service URL: /rest/api/v1.1/auth/token
    Request Method: POST
    Request Parameters:auth_type=token
    Request Header:Authorization=<AUTH_TOKEN>
    Response:{ "authToken" : <NEW_AUTH_TOKEN>, "issuedAt" : <TIMESTAMP> , "endPoint" : <ENDPOINT_URI> }

Error Handling:  

When there is an error with our request, the response be of the following format:  

    {
	 "type" : <JSON_SCHEMA_LINK_FOR_THIS_ERROR_FOR_FUTURE>,
	 "title" : <ERROR_TITLE>,
	 "errorCode" : <ERROR_CODE>,
	 "detail" : <DETAIL_MESSAGE>,
	 "errorDetails" : <FOR_FUTURE_USE>
    }

Errors can be found here: https://docs.oracle.com/cloud/latest/marketingcs_gs/OMCED/handlingError1.html  
Most errors can probably be handled by a retry (exponential backoff) or reauthorization. There are certain errors that should be logged and dealt with (LOGIN_BLOCKED_TEMPORARILY, ACCOUNT_SUSPENDED, etc.).


##CAVEATS
I am unsure whether or not pulling in `scalaj-http` is the right solution since we already have a loaded networking solution in Finagle. However, there were some intricacies surrounding how Responsys requires the authorization request to be structured that made it difficult to code in Finagle, but extremely easy in `scalaj-http`.

##TESTING
I don't foresee adding this making a significant impact on other systems. However, we will need to thoroughly test the functioning of the Responsys client, which includes:

* Verify that set-up and authorization works properly
* Verify that the client is able to send updates to Responsys
* Verify that the client is able to reauthorize after token has expired, and is able to continue updating Responsys
* Verify that the changes are reflected in Responsys
* Verify that error states are handled correctly (API_LIMIT_REACHED, network failures, authorization token expiration)

##PRIVACY
There could be some slight concerns about us hosting all of these athlete characteristics on a marketing platform, but we are already doing it. We just want to keep it updated.

##SECURITY
Currently, we are sending out the username and password of our Responsys account in a POST to the Responsys server. Could be an issue. There is an option of using a certificate that we can set up if need be, but client certificates expire, so there's probably some consideration that needs to go into that.

##DEPLOYMENT AND MONITORING
