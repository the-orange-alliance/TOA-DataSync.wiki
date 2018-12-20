## Command Line Arguments
The Data Sync supports configuration through the command line, so users can write batch/bash scripts to have the DataSync automatically configure itself on launch.
***

### Available Arguments
* `-skip-config` : Skip initial dialog asking for config file
* `-event-key=<toa_event_key>` : TOA Event Key
* `-api-key=<toa_api_key>` : TOA API Key
* `-scoring-ip=<scoring_ip>` : IP address for scoring system
* `-scoring-event=<first_event_key>` : Event Key from FIRST scoring system
* `-test-toa` : Attempt connection to TOA with given credentials
* `-test-first` : Attempt connection to Scoring System with given data
* `-load-first` : Attempt to load event from FIRST scoring system provided the `scoring_ip` and `first_event_key` are valid