### Technical Debt
* ~~Additional error handling / bullet proofing agent~~
* ~~Ensure all Controller methods, including data only, have exception handling and logging.~~
* ~~Cleanup up warning messages.~~
* Additional scheduling test cases
* ~~Revisit nullable HostId on ScheduledJob for running a plugin on all Agents. Should this be allowed versus having a selectable host list that includes an All Hosts option?~~
* Delete for Package? Cascading delete with warning vs Cascading disable. What about the file system?
* Delete for Host? Plugin? Same issue as package. Probably go the Archive route for all.
* UI cleanup for mobile viewing; jsGrid and jQuery UI modal are not responsive as well as some card layouts.
* select2 drop downs have some 'ugly' logic for setting selected options and DaysOfWeek data for options is inline in razor for ScheduledJob save.