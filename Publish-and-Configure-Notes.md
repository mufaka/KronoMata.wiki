### Web App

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
