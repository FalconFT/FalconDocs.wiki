## 1) Create database objects 

First we must create objects in the database server for retrieving data from the FALCON database. These SQL objects can be Stored Procedures (SP) or tabled valued functions (TVF). Accessing database tables or views it's not recommended.

The database object would receive some parameters from the FALCON app, like one or more dates (value date or start and end date) or a  boolean indicating if user has selected operation or value date, or an integer with the user level (typically 1 or 3). This parameters are sligthly different for each report.

In most cases will also receive a table type parameter with the list of selected IDS from the application. This parameter is a list of a custom TYPE system.IDS_LIST_TYPE which contains Ids and types (portfolio = 3, asset = 5, etc.)

A typical Store Procedure should looks like:

```sql
ALTER PROCEDURE analysis.GetPortfolioStructureReport
(
  @FinalDate DATE,
  @ByOperationDate BIT,
  @MovementLevel INT,
  @Agregated INT=0,
  @IdsTable system.IDS_LIST_TYPE READONLY, 
  @AppLanguageId INT = NULL
)
AS
/* REST OF THE SP*/
```

And returns some data in a tabular format:

![SPSampleData](https://github.com/FalconFT/FalconDocs/assets/6582934/38f67158-a8ae-4064-961b-b9191b64a46f)

## 2) Create Data Transfer Objects (DTO)

Once created (and tested) the database objects, we have to create one or more classes with the same structure of the data returned by the database object. Class properties must match column names, because Dapper (the micro ORM we're using) shines mapping data to classes :D

These classes must been created under the Persistence folder, in the Falcon Solution. There're several projects here, and 99% of times we're going to use Falcon.Model.DTO project (for client custom objects we'll use other projects).

![SolutionExplorerModelDTOProject](https://github.com/FalconFT/FalconDocs/assets/6582934/4bd2a813-c5a2-4dc2-8509-af900f71ccb8)

The final location of these classes should be a folder (or subfolder if needed) in the project depending on the area of the classes. For example most of the reports are saved into the Analysis/Reports folder. 

A typical report DTO should not have complex code (just properties) and looks like: 

```csharp
public class PortfolioStructureReportDTO : PortfolioBaseHeaderReportDTO
{
	public int AssetAllocationId { get; set; }
	public string AssetAllocationName { get; set; }
	public string AssetAllocationNameLocalized { get; set; }
	public decimal TotalAmount { get; set; }
	public decimal TotalPortfolio { get; set; }
	public decimal PercentPortfolio { get; set; }
	public decimal TotalEUR { get; set; }
	public decimal PercentEUR { get; set; }
	public decimal TotalUSD { get; set; }
	public decimal PercentUSD { get; set; }
	public decimal TotalGBP { get; set; }
	public decimal PercentGBP { get; set; }
	public decimal TotalOthers { get; set; }
	public decimal PercentOthers { get; set; }
	public decimal MaximalPercent { get; set; }
	public decimal NominalCommitted { get; set; }
	public decimal NominalCommittedPercent { get; set; }
	/* REST OF THE DTO*/
}
```

Following with the previous sample (Portfolio Structure) the first thing we notice is this class have to inherit from PortfolioBaseHeaderReportDTO class, which contains header information (this is shared across all portfolio reports, like portfolio code or language info).

Later in the repository, each column retrieved in the database object will be mapped 'automagically' to a property of the DTO class in the repository. We will discuss more over this in the next parts of this post.

### Advanced reports

When building reports with several data (not only lists but charts and other tables) it could be necessary create more than one simple DTO. Usually one main DTO and other auxiliary DTOs for charting and other lists and tables. Once all the necessary classes have been created is recommended to create a MAIN or MASTER CLASS ROW for grouping the rest of the classes:

```csharp
public class PortfolioStructureMasterRow : PortfolioBaseHeaderReportDTO
{
	public List<PortfolioStructureReportDTO> PortfolioStructure { get; set; }
	public List<PortfolioDistributionHistoricalByAssetAllocationDTO> PortfolioDistributionHistoricalByAssetAllocation { get; set; }
	public List<PortfolioByAssetAllocationReportDTO> PortfolioByAssetAllocation { get; set; }
	public List<PortfolioBySectorReportDTO> PortfolioBySector { get; set; }
	public List<PortfolioByCurrencyReportDTO> PortfolioByCurrency { get; set; }
	public List<PortfolioByGeographicAreaReportDTO> PortfolioByGeographicArea { get; set; }
	public List<PortfolioByFixedIncomeAssetTypeDTO> PortfolioStructureByFixedIncomeAssetType { get; set; }
	public List<PortfolioByFixedIncomeExpirationRangeDTO> PortfolioStructureByFixedIncomeExpirationRange { get; set; }
	public List<PortfolioByFixedIncomeExpirationRangeAccumulatedDTO> PortfolioStructureByFixedIncomeExpirationRangeAccumulated { get; set; }
}
```

This main or master class contains a series of lists (collections) of other DTOs which will contain all the related data. Eventually this class will be populated by a service that will make use of the repositories for calling the necessary database objects, reading the returned data and mapping them into each class. Finally all the necessary information will be returned in form of one or more master rows which will contain all the data associated.

> Instead of a service, the process of calling all the repositories and combine all the data, sometimes can be done in the own report. This is especially common in old reports.

## 3) Repositories

Repositories contains methods, that are small pieces of code that call to the related database objects and return lists of DTOs to the application. Sometimes repositories also contains action methods that perform inserts, updates or deletes in the database.

![SolutionExplorerRepositories](https://github.com/FalconFT/FalconDocs/assets/6582934/f875c632-3924-4cb6-8ef3-c8a2326a046e)

They are located in the Persistence folder in the Falcon.Model project. Most of the existing repositories are located under the Analysis folder in the ReportsRepository class. 

> In fact, **it has become a huge class and maybe should be refactored in some small classes.**

Let's see how a repository method calls a database object:

```csharp
public async Task<List<PortfolioStructureReportDTO>> GetPortfolioStructureReportAsync(
	DateTime finalDate, bool byOperationDate, int level, 
	int agreggated, List<IDS_LIST_TYPE> keyList, int appLanguageId, 
	CancellationTokenSource sourceToken = null)
{
	if (sourceToken == null) sourceToken = new CancellationTokenSource();
	var keysParam = keyList.ToTVP();
	using (var con = CreateConnection(ConnectionString))
	{
		var sql =
			@"EXEC [analysis].[GetPortfolioStructureReport] 
			@FinalDate, @ByOperationDate, @MovementLevel, 
			@Agregated, @IdsTable, @AppLanguageId";
		var commandDefinition = CreateCommand(sql, new
		{
			@FinalDate = finalDate,
			@ByOperationDate = byOperationDate,
			@MovementLevel = level,
			@Agregated = agreggated,
			@IdsTable = keysParam,
			@AppLanguageId = appLanguageId
		}, cancellationToken: sourceToken.Token);
		return await con.QueryCmdAsync<PortfolioStructureReportDTO>(commandDefinition);
	}
}
```

Here, a method called GetPortfolioStructureReportAsync (async suffix is used for asynchronous operations) receive some parameters needed for calling the database object as well as a cancellation token, which is necessary in long operations that can be cancelled by the user of the application. Then makes a the call to the database object using an extension method (QueryCmdAsync) defined in other project and returns a list of flat DTO objects.

## 4) Service

Each recent report has a related service. This service is a class responsible for calling all needed repositories and return the data to the report. It is usually saved in the same folder of the report and is named like the report with the suffix 'Service'.

![SolutionExplorerReportService](https://github.com/FalconFT/FalconDocs/assets/6582934/2f623b9c-19df-4610-b167-300233f9ed44)

This service must contains:

- A reference to the report
- A ServiceParamenters class that defines the parameters the report needs
- A RefreshDataAsync method for calling the deferent methods of the repositories
- A ReportData property which contains the report data

The reference to the report is passed in the class constructor. The service parameters class is different in each report so, this is a sample of the PortfolioStructureReportService class:

```csharp
public class ServiceParameters
{
    public DateTime ValuationDate { get; set; }
    public bool UseOperationDate { get; set; }
    public int Level { get; set; }
    public int Aggregated { get; set; }
    public List<Model.Types.IDS_LIST_TYPE> KeyList { get; set; }
}
```

The most important part of this class is the RefreshDataAsync method. This method must call all the different methods in the repositories and return all the data in a collection of rows of the main/master row we discussed before:

```csharp
public async Task<IList<PortfolioStructureMasterRow>> RefreshDataAsync()
{
	if (Repo == null)
		Repo = new ReportsRepository(
			Model.Helpers.SqlHelper.GetConnectionString(),
			SynchronizationContext.Current);
	try
	{
		const int MANAGED = 1;
		if (Parameters == null) return ReportData;
		if (Parameters.KeyList == null || Parameters.KeyList.Count == 0) return ReportData;
		var portfolioStructure = await Repo.GetPortfolioStructureReportAsync(
		   Parameters.ValuationDate, Parameters.UseOperationDate, 
		   Parameters.Level, Parameters.Aggregated, Parameters.KeyList, LanguageId,
		   CancellationToken);
		//REST OF THE METHOD
		return ReportData;
	}
	catch (TaskCanceledException ex)
	{
		//log
		return null;
	}
	catch (Exception ex)
	{
		return null;
	}
}
```

The complexity of the method is different in each report. Sometimes can be only a single call to a method and sometimes is a group of calls to different methods and then a series of grouping operations in order to prepare this data for the report.

> In case it's necessary perform some translations over the data (assets names or classifications) can be useful crating a special service called LocalizationService.

## 5) Report

## 6) Report custom parameters bar

## 7) Publishing Report 

Before testing the report it must be published, and this should be done before finishing the final design in order to test it inside the FALCON application. There's a system table named analysis.AnalysisTreeItems in Falcon database which contains all the items that will be appear in the analysis items viewer inside the analysis workspace module, and it's necessary to add a new record with the metadata of the new report.

![FalconAnalysisItemsViewer](https://github.com/FalconFT/FalconDocs/assets/6582934/1c7f7057-85b0-4734-9675-b67efb173b25)

### A closer look to analysis.AnalysisTreeItems columns

If the new report is a system report, this is, will be available to all clients, the ID value of the AnalysisTreeItemId column must be less than 1.000.000, but if is a custom report only available to a client, the ID must be greater 1.000.000

The parent item (usually the folder that contains the item) is represented by the ParentId column and can be null if you want to publish a root item. Not recommended for individual items like reports.

The column AnalysisItemTypeId defines the type of this record. Allowed values are (0 = Folder, 1 = Grid, 2 = Pivot, 3 = Report,  4 = Report group and 5 = Chart).

The most important column is SourceControlName, which must be the class name of the new report. FALCON will create a report instance dynamically from this value. The report class name must contains the full path to the class, including namespaces:

Falcon.Client.Analysis.Modules.Reports.Portfolio.PortfolioStructureReport


Lluis Franco
Sept 2023