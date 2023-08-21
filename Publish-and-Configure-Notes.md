## Web App

To publish a standalone executable from the command line in the root folder of the web project:

`dotnet publish --output "d:\KronoMata\Publish\Web" --configuration release`

Defining a port binding is done in the appsettings.json file with the Urls property:

	{
	  "Logging": {
		"LogLevel": {
		  "Default": "Information",
		  "Microsoft.AspNetCore": "Warning"
		}
	  },
	  "Urls": "http://0.0.0.0:5002",
	  "AllowedHosts": "*"
	}
## Agent

To publish a standalone executable from the command line in the root folder of the Agent project:

`dotnet publish --output "d:\KronoMata\Publish\Agent" --configuration release`

An API Url must be defined in appsettings.json to connect to the web server to fetch jobs and store results.

	{
	  "Logging": {
		"LogLevel": {
		  "Default": "Debug"
		}
	  },
	  "KronoMata": {
		"APIRoot": "http://localhost:5002/api/"
	  }
	}

## Package Notes
### Upload
1. Package uploaded as a zip file. Filename changed using a new guid and the guid is persisted in the Package.FileName property.
2. Package is extracted to a folder with the guid as the name.
3. Types are discovered in the folder that match the IPlugin interface.
4. Instances of all the types that match are created and then persisted to PluginMetaData. Name, Version, AssemblyName, and ClassName are all inferred.
5. PluginParameters are created using the data provided by the IPlugin

### Download
1. Agent has a ScheduledJob to run for which it doesn't have the IPlugin
2. Agent calls the API with the Id of the ScheduledJob to get the binary.
3. API looks up the Package for the Plugin associated with the ScheduledJob to get the FileName to stream to the Agent.
4. Agent saves the Package file, extracts the archive, and then loads the necessary type to execute.