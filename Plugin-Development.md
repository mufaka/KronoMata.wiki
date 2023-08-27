This page is a work in progress. Jotting down notes as I develop some plugins.

1. Use dotnet publish for the plugin if there are dependencies and include everything in the publish directory in the zip file.
2. If there is an error uploading the package, try removing the KronoMata.Public dll from the package. I may just have package upload remove that from the output dir because I've had errors both ways. The package upload already has access to KronoMata.Public and so does the Agent.