# Streaming Responsys Characteristics with Einkenni  
Dickson Lui - dlui@strava.com ; on behalf of Client Platforms - corex@strava.com  

##SUMMARY  
Responsys, which holds a large database table of athlete characteristics used for targeting/marketing purposes, is only updated periodically (once a day). The Einkenni populator currently consumes events from Kafka and updates the Cassandra database in real time. We would like Einkenni to also update our Responsys athlete characteristic tables in real time.

##MOTIVATION/GOALS
Currently, the Einkenni . Also, by updating these events in real time, things like trigger e-mails will be much more .

##OVERVIEW
The main component will be a Responsys client written in Scala. When the Einkenni populator receives events, . Not every event will need to be updated in real time on Responsys, so we may need 

##DETAILED DESIGN
Get token (put code snippets here)
Send requests 
Token reauthorization
Code snippet of actual call to responsys server


##CAVEATS
I am unsure whether or not pulling in `scalaj-http` is the right solution since we already have a loaded networking solution in Finagle. However, there were some intricacies surrounding how Responsys requires the request to be  

##TESTING
I don't foresee adding this making a significant impact on other systems. However, we will need to thoroughly test the functioning of the Responsys client, which includes:

* Verifying that refreshing the token works properly 

##PRIVACY
There could be some slight concerns about us hosting all of these athlete characteristics on a marketing platform, but we are already doing it. We just want to keep it updated.

##SECURITY
Currently, we are sending out the username and password of our Responsys account in a POST to the Responsys server. Could be an issue.

##DEPLOYMENT AND MONITORING
??? Question marks. Have never done this before.