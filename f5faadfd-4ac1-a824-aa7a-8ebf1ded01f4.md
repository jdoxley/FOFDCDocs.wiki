# IMessageService.PostMessageAsync Method 
 

Post a new message for this service.

**Namespace:**&nbsp;<a href="a29e027e-fd88-df2d-c651-321cf8d58669">FiveOhFirstDataCore.Data.Services</a><br />**Assembly:**&nbsp;FiveOhFirstDataCore.Data (in FiveOhFirstDataCore.Data.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
Task<ResultBase> PostMessageAsync(
	TrooperMessage message
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="865aecbd-d8fb-88a5-a09a-d1325035c455">FiveOhFirstDataCore.Data.Structures.Message.TrooperMessage</a><br />The <a href="865aecbd-d8fb-88a5-a09a-d1325035c455">TrooperMessage</a> to post.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.threading.tasks.task-1" target="_blank" rel="noopener noreferrer">Task</a>(<a href="7af892eb-d7c0-40bc-14cb-bfaa7c926a4d">ResultBase</a>)<br />A task that returns a <a href="7af892eb-d7c0-40bc-14cb-bfaa7c926a4d">ResultBase</a> for this action.

## Remarks
The <a href="865aecbd-d8fb-88a5-a09a-d1325035c455">TrooperMessage</a> object requires the AuthorId, MessageFor, and Message fields to have values. All other values will be generated automatically.

## See Also


#### Reference
<a href="75c34a75-15c5-4b0c-2d61-807916dfa4a0">IMessageService Interface</a><br /><a href="a29e027e-fd88-df2d-c651-321cf8d58669">FiveOhFirstDataCore.Data.Services Namespace</a><br />