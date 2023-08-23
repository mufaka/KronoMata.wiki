### TODO for Alpha Release
* ~~Display duration for JobHistory~~
* ~~Only show detail for JobHistory when row clicked~~
* ~~Api endpoint for registering as a host~~
* ~~Configuration for endpoint root URL~~
* ~~Logging configuration in prototype~~
* ~~Host admin; including approval queue for new hosts~~
* ~~ScheduledJob admin~~
* ~~ScheduledJob configuration admin~~
* ~~Plugins admin including package upload~~
* ~~Agent executable~~
* ~~Implement an in memory Data Store and see if it can be persisted when shutting down ... or just use Sqlite.~~
* ~~Api endpoint for serving package file to agents~~
* ~~Allow for Plugins to define default parameter values. <-- can be handled in the plugin itself, no need to be configurable.~~
* ~~Capture hosts last request for jobs in order to determine their online status. Show a different color in hosts view when they are offline.~~
* Brainstorm other potentially breaking interface features (eg: default parameter values, additional host information, admin allowed hosts, anything that would break agent or plugin interfaces)

### TODO for Beta Release
* ~~Dropzone form submission needs to provide feedback in the event of failure.~~
* Need the agent to verify that the plugin being run is what was uploaded. Need to store an MD5 Checksum or something.
* Implement a JobHistory expiration / truncation plugin with configurable days
* Authentication for web app
* API Key protection for agents (allow local host to run agent without key)
* Version API root (/api/v1/xxxx)?
* Run now option for ScheduledJobs? 
* Implement some useful stock plugins (like calling endpoints, system health checks, file transfer, file archiving / cleanup, etc)
* Documentation for Installation and Administration
* Docker configuration to run web app and local agent
* Podman configuration?
* Implement a caching Data Store
* Auto-refresh (configurable) history grid.
* Serilog suport? Would this allow for configuration only logging to external sinks?

### TODO for beyond
* Notifications. Agents call API to save job history, can hook there and probably should include a flag on ScheduledJob for whether or not to notify on error.
* Additional IDataStoreProvider implementations (MySql, MS SQL, Postgres, etc)

### Technical Debt
* ~~Additional error handling / bullet proofing agent~~
* ~~Ensure all Controller methods, including data only, have exception handling and logging.~~
* ~~Cleanup up warning messages.~~
* Additional scheduling test cases
* Revisit nullable HostId on ScheduledJob for running a plugin on all Agents. Should this be allowed versus having a selectable host list that includes an All Hosts option?
* Delete for Package? Cascading delete with warning vs Cascading disable. What about the file system?
* Delete for Host? Plugin? Same issue as package. Probably go the Archive route for all.
* UI cleanup for mobile viewing; jsGrid and jQuery UI modal are not responsive as well as some card layouts.
* select2 drop downs have some 'ugly' logic for setting selected options and DaysOfWeek data for options is inline in razor for ScheduledJob save.