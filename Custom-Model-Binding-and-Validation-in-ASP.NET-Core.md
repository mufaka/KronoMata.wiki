## Why?
1. Validate Domain Model, not View Model
2. Allow for Ajax form submission

## How?
### [FluentValidation](https://docs.fluentvalidation.net/en/latest/)
The Domain Model remains untouched with no special attributes or messages. Validation rules are added by implementing an [AbstractValidator](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Model/Validation/ScheduledJobValidator.cs).

	public class ScheduledJobValidator : AbstractValidator<ScheduledJob>
	{
		public ScheduledJobValidator() 
		{
			RuleFor(v => v.PluginMetaDataId).GreaterThan(0);
			RuleFor(v => v.Name).NotEmpty();
			RuleFor(v => v.Interval).GreaterThan(0);
			AddDaysRule();
			AddDaysOfWeekRule();
			AddHoursRule();
			AddMinutesRule();
			RuleFor(v => v.StartTime).NotEmpty();
			RuleFor(v => v.InsertDate).NotEmpty();
			RuleFor(v => v.UpdateDate).NotEmpty();
		}
		
		...
	}

### Controller Validation
Configure the AbstractValidator implementations for Dependency Injection.

	builder.Services.AddValidatorsFromAssemblyContaining<ScheduledJobValidator>();	

Use the AbstractValidator implementation in a Controller.

	public ScheduledJobController(ILogger<ScheduledJobController> logger, IDataStoreProvider dataStoreProvider,
		IConfiguration configuration, IValidator<ScheduledJob> scheduledJobValidator)
	{
		_logger = logger;
		DataStoreProvider = dataStoreProvider;
		Configuration = configuration;
		_scheduledJobValidator = scheduledJobValidator;
	}

Validate the Domain Object in a Controller method.

	[HttpPost]
	public ActionResult Update(ScheduledJob scheduledJob)
	{

		var model = new ScheduledJobSaveViewModel()
		{

			ViewName = "Scheduled Job Update",
			ActionUrl = Url.Action("Update", "ScheduledJob")
		};

		try
		{
			var existing = DataStoreProvider.ScheduledJobDataStore.GetById(scheduledJob.Id);

			if (existing != null)
			{
				scheduledJob.InsertDate = existing.InsertDate;
				scheduledJob.UpdateDate = DateTime.Now;

				var validationResult = _scheduledJobValidator.Validate(new ValidationContext<ScheduledJob>(scheduledJob));

				if (!validationResult.IsValid)
				{
					return GetValidationErrorResponse(validationResult);
				}
				else
				{
					if (scheduledJob.HostId <= 0)
					{
						scheduledJob.HostId = null;
					}

					DataStoreProvider.ScheduledJobDataStore.Update(scheduledJob);
				}
			}
			else
			{
				_logger.LogError("Unable to get ScheduledJob with Id {id}", scheduledJob.Id);
				return new ObjectResult($"Unable to get ScheduledJob with Id {scheduledJob.Id}") { StatusCode = 500 };
			}

			PopulateCommonProperties(model, true);
			model.ScheduledJob = scheduledJob;
		}
		catch (Exception ex)
		{
			LogException(model, ex);
			_logger.LogError(ex, "Error loading data for View {viewname}", model.ViewName);
			return View("Save", model);
		}

		return RedirectToAction("Index");
	}		

Create an Http Error response with validation messages if validation fails. See [BaseController](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Web/Controllers/BaseController.cs) for an example of getting validation messages from the ValidationResult, mapping to a View model used for notifications, serializing as Json for the response text, and returning an Http Status Code of 422. Note that the Detail value is being used to store the PropertyName.

	protected List<NotificationMessage> GetNotificationsFromValidationResult(ValidationResult validationResult)
	{
		var result = new List<NotificationMessage>();

		foreach (ValidationFailure validationFailure in validationResult.Errors)
		{
			result.Add(new NotificationMessage()
			{
				MessageType = NotificationMessageType.Error,
				Message = validationFailure.ErrorMessage,
				Detail = validationFailure.PropertyName
			});
		}

		return result;
	}

	protected ActionResult GetValidationErrorResponse(ValidationResult validationResult)
	{
		return GetValidationErrorResponse(GetNotificationsFromValidationResult(validationResult));
	}

	protected ActionResult GetValidationErrorResponse(BaseViewModel model)
	{
		return GetValidationErrorResponse(model.Messages);
	}

	protected ActionResult GetValidationErrorResponse(List<NotificationMessage> messages)
	{
		var validationJson = JsonSerializer.Serialize(messages);
		return new ObjectResult(validationJson) { StatusCode = 422 };
	}

### Ajax Form Submission with Model Binding and Validation

**Binding requires a naming convention of [prefix][camel cased property name]** and, of course, checkbox field manipulation. See the [ScheduledJob Save Form](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Web/Views/ScheduledJob/Save.cshtml) for a complete example. ASP.NET will bind a Json object with appropriate properties to a class. The following method creates an object that matches what ASP.NET Core binder expects for ScheduledJob, assuming the form fields are correct.

	function submitForm() {
		var data = {};
		$(".scheduledjob-form").serializeArray().map(function (x) {
			if (x.name.startsWith('scheduledjob-')) {
				let dataKey = x.name.substring(x.name.indexOf('-') + 1);
				let dataValue = x.value;

				if (dataKey === 'isEnabled') {
					dataValue = dataValue == 'on' ? true : false;
				}

				if (data[dataKey]) {
					data[dataKey] += ',' + dataValue;
				} else {
					data[dataKey] = dataValue;
				}
			}
		}); 
		
		var actionUrl = $(".scheduledjob-form").attr("action");

		PostData(actionUrl, data, 
			success = function () {
				location.href = '@Url.Action("Index", "ScheduledJob")';
			},                
			error = function (req) {
				if (req.status == '422') {
					showValidationErrors(JSON.parse(req.responseText), 'scheduledjob-');
				}
			}
		);
	}

Validation errors are shown (and cleared) with the following code found in [site.js](https://github.com/mufaka/KronoMata/blob/master/KronoMata.Web/wwwroot/js/site.js). Note that we are using template specific css classes for displaying the validation messages.

	function clearValidationErrors() {
		$('[class*=" is-invalid"]').each(function () {
			$(this).removeClass('is-invalid');
		});

		$('.invalid-feedback').each(function () {
			$(this).remove();
		});
	}

	// errorList is a Json serialized list of NotificationMessage
	function showValidationErrors(errorList, controlPrefix) {
		clearValidationErrors();

		for (let i = 0; i < errorList.length; i++) {
			let validationError = errorList[i];
			let controlId = controlPrefix + camelCaseString(validationError.Detail);
			let element = $('#' + controlId);

			element.addClass('is-invalid');

			let errorMessageHtml = '<span id="' + controlId + '-error" class="error invalid-feedback">' + validationError.Message + '</span>';

			element.closest('.form-group').append(errorMessageHtml);
		}
	}

	function camelCaseString(string) {
		return string.charAt(0).toLowerCase() + string.slice(1);
	}

### Example of form field naming convention.

	<div class="form-group">
		<label>Frequency</label>
		<select class="form-control" name="scheduledjob-frequency" id="scheduledjob-frequency">
			@foreach (var frequency in Model.Frequencies)
			{
				var selected = (int)Model.ScheduledJob.Frequency == frequency.Value;
				<option value="@frequency.Value" selected="@selected">@frequency.Name</option>
			}
		</select>
	</div>

The name and id should be the same and have a suffix that matches the camel cased property name to bind to. The prefix is used by the mapping to determine if the field should be bound. In this case, the prefix _scheduledjob-_ is used. The suffix _frequency_ is mapped to the Frequency property. 
