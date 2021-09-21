# INotificationService.UpdateReportViewDateTimeAsync Method (Guid, Int32, DateTime)
 

Update the last viewed date time for report notification trackers.

**Namespace:**&nbsp;<a href="a29e027e-fd88-df2d-c651-321cf8d58669">FiveOhFirstDataCore.Data.Services</a><br />**Assembly:**&nbsp;FiveOhFirstDataCore.Data (in FiveOhFirstDataCore.Data.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
Task UpdateReportViewDateTimeAsync(
	Guid report,
	int user,
	DateTime view
)
```


#### Parameters
&nbsp;<dl><dt>report</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.guid" target="_blank" rel="noopener noreferrer">System.Guid</a><br />The report to find trackers in.</dd><dt>user</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />The user to update notification trackers for.</dd><dt>view</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.datetime" target="_blank" rel="noopener noreferrer">System.DateTime</a><br />The date time to set the last view time to.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.threading.tasks.task" target="_blank" rel="noopener noreferrer">Task</a><br />A task for this action.

## See Also


#### Reference
<a href="3cbe4d0e-1863-922f-5890-10ca69b3aff0">INotificationService Interface</a><br /><a href="1ebf19d0-b8ef-d16f-b6f8-dfa0a6c7290b">UpdateReportViewDateTimeAsync Overload</a><br /><a href="a29e027e-fd88-df2d-c651-321cf8d58669">FiveOhFirstDataCore.Data.Services Namespace</a><br />