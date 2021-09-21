# IRosterService.GetInUseUserDataAsync Method 
 

Get the in user user data.

**Namespace:**&nbsp;<a href="a29e027e-fd88-df2d-c651-321cf8d58669">FiveOhFirstDataCore.Data.Services</a><br />**Assembly:**&nbsp;FiveOhFirstDataCore.Data (in FiveOhFirstDataCore.Data.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
Task<(HashSet<int> , HashSet<string> )> GetInUseUserDataAsync()
```


#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.threading.tasks.task-1" target="_blank" rel="noopener noreferrer">Task</a>(<a href="https://docs.microsoft.com/dotnet/api/system.valuetuple-2" target="_blank" rel="noopener noreferrer">ValueTuple</a>(<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.hashset-1" target="_blank" rel="noopener noreferrer">HashSet</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>), <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.hashset-1" target="_blank" rel="noopener noreferrer">HashSet</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>)))<br />\[Missing <returns> documentation for "M:FiveOhFirstDataCore.Data.Services.IRosterService.GetInUseUserDataAsync"\]

## Remarks
This method returns a <a href="https://docs.microsoft.com/dotnet/api/system.tuple-2" target="_blank" rel="noopener noreferrer">Tuple(T1, T2)</a> value where T1 is an <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.hashset-1" target="_blank" rel="noopener noreferrer">HashSet(T)</a> of <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>s and T2 is a <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.hashset-1" target="_blank" rel="noopener noreferrer">HashSet(T)</a> of <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>s. T1 is the used User IDs for the unit, while T2 is the non-archived nicknames for the unit.

## See Also


#### Reference
<a href="ba450c8b-f666-2e10-c6ff-e06618dc47e5">IRosterService Interface</a><br /><a href="a29e027e-fd88-df2d-c651-321cf8d58669">FiveOhFirstDataCore.Data.Services Namespace</a><br />