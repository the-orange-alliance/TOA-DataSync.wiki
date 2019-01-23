# Basics
There will be 3 instances of the TOA DataSync running. One for the "Master" division, then one for each competition division.
# Configuration
1. Setup all of the teams and generate match schedules for each division.
2. Start up the first DataSync instance and configure it for the "Master" division. The event code will look something like this: `<your-event-code>_0`
3. Upload the Teams. The teams list should have the combined teams lists from each individual division.
4. Start up the second and third DataSync instance and configure them for the competition divisions.(Their Event codes will look like `<your-event-code>_1` and `<your-event-code>_2`)  You may follow the instructions on [this wiki page](https://github.com/orange-alliance/TOA-DataSync/wiki/DataSync-Documentation) if you are unsure how to do that.
5. If your event has interdivisional finals, where the winners of each division come together and compete, that is also handled through the "Master" DataSync instance.
6. Awards should be uploaded through the first instance of the DataSync, as they will be accessed through the "Master" division in the scoring system.