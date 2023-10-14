# /telrad and /ericsson
We have two separate LTE networks, Telrad and Ericsson, that each have their own HSS that manages sim card configurations. A sim card will be connected to one or the other system depending on location.

Every /telrad and /ericsson command is written out and processed the same way.<br>
`/[telrad or ericsson] [command] [imsi] [option]`

For example, a correct command would look like this:<br>
`/telrad speed 111111111111111 25`

Which would set the speed profile for IMSI 111111111111111 to 25mbps down in the Telrad HSS.

## add
<img src="https://github.com/brycetriplett/nocbot_v2/blob/main/github_pics/ericsson_add.png" alt="Alt text" width="600"></img>
#### /[telrad or ericsson] add [imsi]

This command adds a simcard to one of the HSS systems and assigns it a unique IP address. The sim card's configuration details need to already be loaded into the sim card database, which is what the command refers to when looking up the OPC and Key information. The sim card is given the 100mbps speed profile by default, which can be changed later with the following `speed` command

#### correct example
`/ericsson add 111111111111111`

## speed
<img src="https://github.com/brycetriplett/nocbot_v2/blob/main/github_pics/ericsson_speed.png" alt="Alt text" width="600"></img>
#### /[telrad or ericsson] speed [imsi] [speed]

Changes the speed profile that is associated with the sim card. Currently the available speeds are 100, 50, and 25.

#### available speeds
* 100
* 50
* 25

#### correct example
`/telrad speed 111111111111111 25`

## activate and deactivate
<img src="https://github.com/brycetriplett/nocbot_v2/blob/main/github_pics/ericsson_deactivate.png" alt="Alt text" width="600"></img>
<img src="https://github.com/brycetriplett/nocbot_v2/blob/main/github_pics/telrad_activate.png" alt="Alt text" width="600"></img>
#### /[telrad or ericsson] [activate or deactivate] [imsi]

Enables or disables the activation for a sim card. This is used almost exclusively by customer service to disable service to a sim card due to non-payment.

#### correct example
`/ericsson deactivate 111111111111111`

## delete
<img src="https://github.com/brycetriplett/nocbot_v2/blob/main/github_pics/telrad_delete.png" alt="Alt text" width="600"></img>
#### /[telrad or ericsson] delete [imsi]

Removes a sim card from the specified HSS. This clears up IP space and prevents a radio from hopping to the wrong sector, and should be used whenever possible

#### correct example
`/telrad delete 111111111111111`

## view
<img src="https://github.com/brycetriplett/nocbot_v2/blob/main/github_pics/ericsson_view.png" alt="Alt text" width="600"></img>
#### /[telrad or ericsson] view [imsi]

Displays the current configuration details for a sim card in the specified HSS.

#### correct example
`/ericsson view 111111111111111`