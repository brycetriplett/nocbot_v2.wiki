We have two separate LTE networks, Telrad and Ericsson.

### /telrad and /ericsson

Every /telrad or /ericsson command gets processed in a similar way.<br>
`/telrad [command] [imsi] [option]`

So, to add a new sim card to the Telrad system, you would type:<br>
`/telrad add 111111111111111`

To change a speed profile in the Ericsson system you would type:<br>
`/ericsson speed 111111111111111 25`

You do not need to provide the upload value, this is optional.

Currently the available speeds are 100, 50, and 25.

