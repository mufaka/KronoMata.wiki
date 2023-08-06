### Development Feature Notes

* Host registration should be done at first run and default to disabled. Capture operating system info, IP, and MAC address. Dashboard should have list of new hosts that need to be reviewed. Think more about how this could be exploited. Perhaps have an IP/Mac blacklist. At any rate, registering should be a black hole and other API calls should return 401 Unauthorized responses until the host is enabled. Never return a list of existing hosts through the API.
* ~~Execution duration should be included in JobHistory.~~
* Create a list of stock plugins to implement.
* Have a better logging / notification strategy than ILogger. Perhaps create some base classes that implement ILogger that provide different mechanisms.
* Have the ability to run plugins on demand from the UI. Probably a trigger table.
* ~~ScheduledJobs should support multiple schedules. eg: run this job every day at 7:00 AM, 12:00 PM, and 6:00 PM ... maybe these are Inferred Triggers and ad hoc ones are Manual Triggers?~~ 
* Need to have an authentication and authorization strategy sooner than later. eg: Auth to dashboard but also API access. Is a Host being enabled enough? Or should a host have specific permissions assigned? Also, how to prevent Host spoofing? 
* There should be log expiration settings. Possibly a stock plugin with configuration for this. 
* ~~GlobalConfiguration should have 'system' configurations that cannot be deleted. Update the model to support this.~~
* ~~Use a status icon for job history instead of coloring whole row.~~
