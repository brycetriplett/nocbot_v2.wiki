# /pushover

These are commands that control the pushover message alert system, which sends alerts coming from the InfluxDB monitoring system via push notification. Having the ability to pause these notifications via Slack enables us to troubleshoot issues at tower sites without something like a door opening sending push notifications to the entire NOC team.


## pause
#### /pushover pause [time in minutes]

Pause the alerting system for x number of minutes. Default if no time specified is for 60 minutes.


## resume
#### /pushover resume

Removes a pause put in place with the `/pushover pause` command

## status
#### /pushover status

displays if there is a pause currently in place, and how much time until it times out




