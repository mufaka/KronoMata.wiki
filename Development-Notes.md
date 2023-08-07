### PeriodicTimer
### WebApi Binary Transfer
### jsGrid Custom Load Parameters
You can add additional parameters to the loadParams by overriding the prototype. pageIndex and pageSize are standard but in this example, status is added:

	function customizeGridLoadParams() {
		jsGrid.loadStrategies.PageLoadingStrategy.prototype.loadParams = function () {
			var grid = this._grid;
			return {
				pageIndex: grid.option("pageIndex"),
				pageSize: grid.option("pageSize"),
				status: getSelectedStatus()
			};
		}
	}

Note that the property value can actually be a function call. For my purpose, I wanted to add a dynamic status filter.

	var _status = -1;

	function getSelectedStatus() {
		return _status;
	}

I wanted the status to be set by clicking on an external html element and have that reload the grid with the updated status filter.

	function setGridStatusFilter(status) {
		_status = status;
		$("#history-grid").jsGrid("reset");
		$('#history-grid').jsGrid("loadData");
	}

The call to _reset_ will reset grid parameters for paging. The call to _loadData_ will update the data using the newly set _status_ value.
