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

![image](https://github.com/mufaka/KronoMata/assets/8632538/5192dc2b-2c96-4a04-9a3d-0cec9c86455c)

As with anything, flexibility creates complexity. [ViewComponents](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/view-components?view=aspnetcore-6.0) help simplify the implementation.

## Displaying Configuration Elements
With the help of a ViewComponent, the above form is rendered entirely with the following 7 lines of code in [Configure.cshtml](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Web/Views/ScheduledJob/Configure.cshtml)

	<form action="@Url.Action("SaveConfiguration", "ScheduledJob")" method="post" class="jobconfig-form">
		<input type="hidden" name="scheduledjob-id" value="@Model.ScheduledJob.Id" />
		@for (int x = 0; x < Model.ConfigurationValues.Count; x++)
		{
			@await Component.InvokeAsync("JobConfig", new { configurationValue = Model.ConfigurationValues[x] })
		}
	</form>

The [ScheduledJobController](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Web/Controllers/ScheduledJobController.cs) takes care to ensure that there is a ConfigurationValue provided for each corresponding PluginConfiguration whether there is a persisted version or not.

## Setting up the ViewComponent
![image](https://github.com/mufaka/KronoMata/assets/8632538/79ad533a-5678-467b-964b-1438b8652ce5)

There are some rules for where ViewComponent files reside:

1. Component UI (Razor Views) must be placed in a folder under Shared named Components. Subdirectories are allowed but if they don't exist under /Shared/Components then the runtime will not find them.
2. The [ViewComponent](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/view-components?view=aspnetcore-6.0) implementation can reside anywhere. They are resolved using naming convention or attributes. 

## ViewComponent Data
It is important to understand that ViewComponents are analogous to Controllers and the Component UI is analogous to Views. The ViewComponent can receive parameters at invocation time but also allows for dependency injection as demonstrated in the [JobConfigViewComponent](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Web/ViewComponents/JobConfigViewComponent.cs).

	private readonly IDataStoreProvider _dataStoreProvider;

	public JobConfigViewComponent(IDataStoreProvider dataStoreProvider)
	{
		_dataStoreProvider = dataStoreProvider;
	}

	public IViewComponentResult Invoke(ConfigurationValue configurationValue)
	{
		var pluginConfiguration = _dataStoreProvider.PluginConfigurationDataStore.GetById(configurationValue.PluginConfigurationId);
		var model = new JobConfigViewModel(pluginConfiguration, configurationValue);

		... (view the source to see how the Component UI view to use is specified)

		return View(view, model);
	}

The ViewComponent passes a model to the Component UI as demonstrated in [ConfigTextArea.cshtml](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Web/Views/Shared/Components/JobConfig/ConfigTextArea.cshtml).

	@model KronoMata.Web.Models.JobConfigViewModel

	<div class="row">
		<div class="col-sm-12">
			<div class="form-group">
				@if (Model.PluginConfiguration.IsRequired)
				{
					<i class="fa fa-asterisk"></i>
				}
				<label>@Model.PluginConfiguration.Name</label>
				<textarea class="form-control" rows="3" name="@Model.ControlId" id="@Model.ControlId">@Model.ConfigurationValue.Value</textarea>
				<i>@Model.PluginConfiguration.Description</i>
			</div>
		</div>
	</div>

### A Note on Element Names
Because the form elements are defined dynamically, it is important to have a naming convention for the elements. The [JobConfigViewModel](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Web/Models/JobConfigViewModel.cs) provides a ControlId property that enforces a chosen convention that allows form submission and validation code to identify the relevant PluginConfiguration and ConfigurationValue objects for the submitted value.

	public string ControlId
	{
		get
		{
			var prefix = PluginConfiguration.DataType == Public.ConfigurationDataType.Boolean ? "configcheck-" : "config-";

			return $"{prefix}{PluginConfiguration.Id}-{ConfigurationValue.Id}";
		}
	}

** _Checkboxes are prefixed differently in order to correctly handle the on/off values that serializing a form provides._

### A Note on Deferred JavaScript execution
JavaScript is an interpreted language and will also be run inline with where it is placed in HTML. As such, variable and function definitions must be declared before you use them. For example, code that uses jQuery can only appear after the jQuery library is loaded. 

It is also [best practice](https://developer.yahoo.com/performance/rules.html) to place scripts at the bottom of the HTML page.

Given these constraints, dynamic html generation, and a desire to provide a better UI experience, a slight compromise was made. [Configure.cshtml](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Web/Views/ScheduledJob/Configure.cshtml) allows the Component UI Views to queue anonymous functions to be run after the full page is loaded.

The following is rendered before the ViewComponent is invoked.

	<script type="text/javascript">
		var initFunctions = [];
	</script>

And the following is included afterwards.

	$(function () {
		initFunctions.forEach((initFunction) => {
			initFunction.call();
		});
	});

[ConfigDateTime.cshtml](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Web/Views/Shared/Components/JobConfig/ConfigDateTime.cshtml) provides a working example where a DateTime picker is used.

	<script type="text/javascript">
		if (initFunctions) {
			initFunctions.push(() => {
				$('#@groupId').datetimepicker({ icons: { time: 'far fa-clock' }, sideBySide: true });
			});
		}
	</script>



