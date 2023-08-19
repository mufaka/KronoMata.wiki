## Purpose
[IPlugin](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Public/IPlugin.cs) implementations provide KronoMata with implementation specific meta data for configuration parameters. The [EchoPlugin](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Samples/EchoPlugin.cs) sample defines it's parameters as follows:

	private const string MESSAGE_PARAMETER_NAME = "EchoMessage";
	private const string DETAIL_PARAMETER_NAME = "EchoDetail";

	public string Name { get { return "Echo Plugin"; } }
	public string Version { get { return "1.0";  } }
	public string Description { get { return "A plugin that echoes configured text."; } }

	public List<PluginParameter> Parameters
	{
		get
		{
			var parameterList = new List<PluginParameter>
			{
				new PluginParameter()
				{
					Name = MESSAGE_PARAMETER_NAME,
					Description = "The message to echo to the log.",
					DataType = ConfigurationDataType.String,
					IsRequired = true
				},

				new PluginParameter()
				{
					Name = DETAIL_PARAMETER_NAME,
					Description = "The detail to echo to the log.",
					DataType = ConfigurationDataType.String,
					IsRequired = true
				}
			};

			return parameterList;
		}
	}

Administrators can then provide the configuration values when they schedule jobs to be run. For an improved user experience, form elements should respect the PluginParameter DataType and basic validation should be provided as follows:

** _Additional parameters added for demonstration_
![image](https://github.com/mufaka/KronoMata/assets/8632538/954d827e-16f3-400d-881f-a3de3fe50733)

## Data Model
KronoMata allows for defining configuration values per scheduled job. In order to do so, the data model separates the configuration parameters ([PluginConfiguration](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Model/PluginConfiguration.cs)) and configuration values ([ConfigurationValue](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Model/ConfigurationValue.cs)).
