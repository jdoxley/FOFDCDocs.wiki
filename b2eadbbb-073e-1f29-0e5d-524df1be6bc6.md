# IReportService.GetTrooperReportCountsAsync Method 
 

Gets the ammount of active trooper reports.

**Namespace:**&nbsp;<a href="a29e027e-fd88-df2d-c651-321cf8d58669">FiveOhFirstDataCore.Data.Services</a><br />**Assembly:**&nbsp;FiveOhFirstDataCore.Data (in FiveOhFirstDataCore.Data.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
Task<int> GetTrooperReportCountsAsync(
	Object[] args
)
```


#### Parameters
&nbsp;<dl><dt>args</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a>[]<br />Optional args. Expectes 0 or 1 items. Item should be a <a href="e69bfcb1-4fdf-85ee-cb17-bdab51f4aa3a">Slot</a> to filter results by.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.threading.tasks.task-1" target="_blank" rel="noopener noreferrer">Task</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>)<br />A task the returns an <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a> that indicates the ammount of reports that are active.

## See Also


#### Reference
<a href="42bdbe47-9326-1b84-bba4-cbb2af0ccd5d">IReportService Interface</a><br /><a href="a29e027e-fd88-df2d-c651-321cf8d58669">FiveOhFirstDataCore.Data.Services Namespace</a><br />