# IReportService Interface
 

\[Missing <summary> documentation for "T:FiveOhFirstDataCore.Data.Services.IReportService"\]

**Namespace:**&nbsp;<a href="a29e027e-fd88-df2d-c651-321cf8d58669">FiveOhFirstDataCore.Data.Services</a><br />**Assembly:**&nbsp;FiveOhFirstDataCore.Data (in FiveOhFirstDataCore.Data.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public interface IReportService
```

The IReportService type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="6be330c8-4175-fa0e-7634-26196d428fb6">CreateReportAsync</a></td><td>
Create a new report.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="159f68d6-9ee7-bbcf-dcc7-423f51db8879">ElevateToBattalionAsync</a></td><td>
Elevates a trooper report to battalion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="500faa1a-722f-e3f7-1eae-284f410292e2">GetNotifyingReportCountsAsync</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="e16160a9-cafb-fe1f-a56a-8ff35553f9d4">GetNotifyingReportsAsync</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="e9884898-9795-b9ff-1cd7-5715a2c28806">GetParticipatingReportCountsAsync</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="5de2d8d6-01f9-74a4-b24f-67314c4235db">GetParticipatingReportsAsync</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2290250d-bd9e-76e2-c364-b2bf09cd7111">GetPersonalReportCountsAsync</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="930137ed-0ff9-5971-871f-77412cdae633">GetPersonalReportsAsync</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="b2eadbbb-073e-1f29-0e5d-524df1be6bc6">GetTrooperReportCountsAsync</a></td><td>
Gets the ammount of active trooper reports.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="3123e956-dad8-1553-1f3f-ae81b5c364a6">GetTrooperReportIfAuthorized</a></td><td>
Get a trooper report for a user to view if they have permission to do so.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="46e116cf-8e33-8537-043b-2ad8f8210e74">GetTrooperReportsAsync</a></td><td>
Get all trooper reports in a range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="a34362f3-34a6-3179-ca9a-25635224c5ba">ToggleResolvedAsync</a></td><td>
Toggles the resolved state of a report.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="9cb5d3cf-14ca-9ab8-4c5c-1234492f9c6b">UpdateReportLastUpdateAsync</a></td><td>
Sets the last update for a report to <a href="https://docs.microsoft.com/dotnet/api/system.datetime" target="_blank" rel="noopener noreferrer">DateTime</a>.UtcNow</td></tr></table>&nbsp;
<a href="#ireportservice-interface">Back to Top</a>

## See Also


#### Reference
<a href="a29e027e-fd88-df2d-c651-321cf8d58669">FiveOhFirstDataCore.Data.Services Namespace</a><br />