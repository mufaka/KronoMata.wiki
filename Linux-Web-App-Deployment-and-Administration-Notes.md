## Deployment

You can configure a Linux host to run both the Web Application and Agent to act as a standalone appliance for running scheduled jobs. It is recommended that you use the latest release if installing a new instance. If upgrading, be sure to review the release notes for any breaking changes.

### Prerequisites

Any Linux distribution that supports .NET 6 can run KronoMata. [Install .NET on Linux](https://learn.microsoft.com/en-us/dotnet/core/install/linux)

### Installation

**!!IMPORTANT!! If you are upgrading, make sure you backup the existing KronoMata.db file. It is located at /path/to/KronoMata/Web/Database/KronoMata.db**

1. Extract the KronoMata.Web-version.zip file to a location of your choice. These instructions assume a path of /path/to/KronoMata/Web/ where /path/to/ is your chosen root path for KronoMata.
2. Review the appsettings.json file for any changes you may need. The relevant default release configuration is as follows:

```
"Urls": "http://0.0.0.0:5002",
"AllowedHosts": "*",
"KronoMata": {
	"SQLite": {
		"DatabaseRootPath": "Database",
		"DatabaseFileName": "KronoMata.db",
		"DatabaseOptions": "Pooling=True;Cache Size=4000;Page Size=1024;FailIfMissing=True;Journal Mode=Off;"
	},
	"PackageRoot": "PackageRoot"
}
```
|Key      |Description                           |Note                     |
|---------|--------------------------------------|-------------------------|
|Urls     |The scheme, interface, and port to listen on|Default is any interface, port 5002|
|AllowedHosts|A filter for hosts that can connect|See [Kestrel Documentation](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel?view=aspnetcore-6.0)|
|KronoMata:PackageRoot|The folder for package files.||
|KronoMata:SQLite:DataseRootPath|The folder for the database file.||
|KronoMata:SQLite:DatabaseFileName|The filename for the database.||
|KronoMata:SQLite:DatabaseOptions|Used in the connection string for the database.|See options at [ConnectionStrings.com](https://www.connectionstrings.com/sqlite/)|

#### Logging
There are various default configurations for Logging. Visit [Configure Logging](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-7.0#configure-logging) to learn more about the options available.

3. Verify that you can run the KronoMata Web application. From a shell, navigate to the folder you extracted the web application to and run the following command:

```
dotnet KronoMata.Web.dll
```

4. Verify that the web application started correctly.

```
bnickel@flash3r:~/KronoMata/Publish/Web$ dotnet KronoMata.Web.dll
11:39:39 info: Microsoft.AspNetCore.DataProtection.KeyManagement.XmlKeyManager[62] User profile is available. Using '/home/bnickel/.aspnet/DataProtection-Keys' as key repository; keys will not be encrypted at rest.
11:39:39 info: Microsoft.Hosting.Lifetime[14] Now listening on: http://0.0.0.0:5002
11:39:39 info: Microsoft.Hosting.Lifetime[0] Application started. Press Ctrl+C to shut down.
11:39:39 info: Microsoft.Hosting.Lifetime[0] Hosting environment: Production
11:39:39 info: Microsoft.Hosting.Lifetime[0] Content root path: /home/bnickel/KronoMata/Publish/Web/
```

5. If all looks good, you should be able to browse the the configured Url. 

### Running as a Service

1. Create and edit a file named /etc/systemd/system/KronoMata.Web.service. KronoMata.Web will be the name of your service.

```
touch KronoMata.Web.service
nano KronoMata.Web.service
```
```
[Unit]
Description=KronoMata Web Application
After=network.target

[Service]
WorkingDirectory=/path/to/KronoMata/Web
ExecStart=/usr/bin/dotnet /path/to/KronoMata/Web/KronoMata.Web.dll
SyslogIdentifier=KronoMataWeb

[Install]
WantedBy=multi-user.target
```


2. Start the service and check it's status.

```
sudo systemctrl start KronoMata.Web
sudo systemctrl status KronoMata.Web
```

3. Enable the service to start on reboot

```
sudo systemctrl enable KronoMata.Web
```

#### Administration Notes

1. Stopping the service
```
sudo systemctrl stop KronoMata.Web
```

2. Viewing the last lines of logging for the service

```
sudo journalctl -e -u KronoMata.Web.service
```
