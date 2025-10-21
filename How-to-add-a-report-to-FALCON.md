# Report Development Workflow in FALCON

## 1) Create Database Objects  

The first step is to create database objects on the server to retrieve data from the **FALCON** database.  
These objects can be **Stored Procedures (SP)** or **Table-Valued Functions (TVF)**.  

> ⚠️ Direct access to database tables or views is **not recommended**.

The database object should accept parameters from the FALCON application, such as:  

- One or more dates (e.g., value date, start and end date)  
- A boolean flag indicating whether the user selected operation date or value date  
- An integer representing the user level (typically `1` for completed or `3` for pending)  
- A table-type parameter (`system.IDS_LIST_TYPE`) containing a list of selected IDs and their types:

(e.g., portfolio = 3, asset = 5)  

Example Stored Procedure:  

```sql
ALTER PROCEDURE analysis.GetPortfolioStructureReport
(
  @FinalDate DATE,
  @ByOperationDate BIT,
  @MovementLevel INT,
  @Agregated INT = 0,
  @IdsTable system.IDS_LIST_TYPE READONLY, 
  @AppLanguageId INT = NULL
)
AS
/* REST OF THE SP */
```

This procedure returns data in a tabular format:  

![SPSampleData](https://github.com/FalconFT/FalconDocs/assets/6582934/38f67158-a8ae-4064-961b-b9191b64a46f)

---

## 2) Create Data Transfer Objects (DTOs)  

Once the database objects are created and tested, we define **DTO classes** to match the structure of the returned data.  

- Class **properties must match column names**, since **Dapper** (the micro ORM used) automatically maps database fields to class properties.  
- DTOs are located under the `Persistence` folder in the **Falcon Solution**.  
- In most cases, they are placed inside the `Falcon.Model.DTO` project (other projects are used only for client-specific objects).  

![SolutionExplorerModelDTOProject](https://github.com/FalconFT/FalconDocs/assets/6582934/4bd2a813-c5a2-4dc2-8509-af900f71ccb8)

A DTO it's just a class that typically contains **only properties** and no complex logic:  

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
    /* REST OF THE DTO */
}
```

In this example, the DTO inherits from `PortfolioBaseHeaderReportDTO`, which holds common header fields shared across portfolio reports (e.g., portfolio code, language info).  

Later, the **repository layer** will map database columns to DTO properties automatically.  

### Advanced Reports  

For reports combining multiple datasets (e.g., lists, charts, or auxiliary tables), create **one main/master DTO** that aggregates other DTOs:  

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

This **master class** groups all related DTOs and is usually populated by a service that orchestrates calls to repositories.  

---

## 3) Repositories  

Repositories encapsulate database access.  

- They contain methods that call database objects and return **lists of DTOs**.  
- Some repositories may also perform `INSERT`, `UPDATE`, or `DELETE` operations.  
- They are located in the `Persistence` folder, typically under `Falcon.Model.Analysis`.  
- Most reporting logic resides in the **ReportsRepository** class.  

![SolutionExplorerRepositories](https://github.com/FalconFT/FalconDocs/assets/6582934/f875c632-3924-4cb6-8ef3-c8a2326a046e)

Example repository method:  

```csharp
public async Task<List<PortfolioStructureReportDTO>> GetPortfolioStructureReportAsync(
    DateTime finalDate, bool byOperationDate, int level, 
    int aggregated, List<IDS_LIST_TYPE> keyList, int appLanguageId, 
    CancellationTokenSource sourceToken = null)
{
    if (sourceToken == null) sourceToken = new CancellationTokenSource();
    var keysParam = keyList.ToTVP();

    using (var con = CreateConnection(ConnectionString))
    {
        var sql = @"EXEC [analysis].[GetPortfolioStructureReport] 
                    @FinalDate, @ByOperationDate, @MovementLevel, 
                    @Agregated, @IdsTable, @AppLanguageId";

        var commandDefinition = CreateCommand(sql, new
        {
            @FinalDate = finalDate,
            @ByOperationDate = byOperationDate,
            @MovementLevel = level,
            @Agregated = aggregated,
            @IdsTable = keysParam,
            @AppLanguageId = appLanguageId
        }, cancellationToken: sourceToken.Token);

        return await con.QueryCmdAsync<PortfolioStructureReportDTO>(commandDefinition);
    }
}
```

This method calls the stored procedure asynchronously, maps the result to DTOs, and returns the list.  

---

## 4) Services  

Simple reports do not use services, they only need to use the previous repository, but in advanced cases reports can have an associated **Service** class that orchestrates data retrieval.  

- It calls one or more repositories.  
- Defines the **ServiceParameters** class with report input parameters.  
- Exposes a `RefreshDataAsync()` method that retrieves and prepares the data.  
- Stores results in a `ReportData` property.  

![SolutionExplorerReportService](https://github.com/FalconFT/FalconDocs/assets/6582934/2f623b9c-19df-4610-b167-300233f9ed44)

Example parameters class:  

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

Example service method:  

```csharp
public async Task<IList<PortfolioStructureMasterRow>> RefreshDataAsync()
{
    if (Repo == null)
        Repo = new ReportsRepository(
            Model.Helpers.SqlHelper.GetConnectionString(),
            SynchronizationContext.Current);

    try
    {
        if (Parameters == null || Parameters.KeyList == null || Parameters.KeyList.Count == 0) 
            return ReportData;

        var portfolioStructure = await Repo.GetPortfolioStructureReportAsync(
            Parameters.ValuationDate, Parameters.UseOperationDate, 
            Parameters.Level, Parameters.Aggregated, Parameters.KeyList, LanguageId,
            CancellationToken);

        // REST OF THE METHOD
        return ReportData;
    }
    catch (TaskCanceledException)
    {
        // Log cancellation
        return null;
    }
    catch (Exception)
    {
        return null;
    }
}
```

In complex cases, the service may aggregate results from multiple repositories and prepare grouped data for the report.  

> If translation (localization) is required, consider adding a **LocalizationService**.  

---

## 5) Report  

_(Content pending — describes how the report consumes service data and presents it in the UI.)_

---

## 6) Report Custom Parameters Bar  

_(Content pending — defines the custom filters/controls available for the report UI.)_

---

## 7) Publishing the Report  

Before testing, the report must be published so it can be accessed from within the **FALCON application**.  

- Add a record in the `analysis.AnalysisTreeItems` table.  
- This table defines which items appear in the **Analysis Items Viewer**.  

![FalconAnalysisItemsViewer](https://github.com/FalconFT/FalconDocs/assets/6582934/1c7f7057-85b0-4734-9675-b67efb173b25)

### Important Notes on `analysis.AnalysisTreeItems`

- **AnalysisTreeItemId**:  
  - `< 1,000,000` → System reports (available to all clients)  
  - `> 1,000,000` → Custom reports (client-specific)  

- **ParentId**:  
  - Defines the folder/container for the report  
  - Can be `NULL`, but using folders is recommended  

- **AnalysisItemTypeId**:  
  - `0 = Folder`  
  - `1 = Grid`  
  - `2 = Pivot`  
  - `3 = Report`  
  - `4 = Report Group`  
  - `5 = Chart`  

- **SourceControlName**:  
  - Must be the **full class name** of the new report, including namespaces  
  - Example:  

```
Falcon.Client.Analysis.Modules.Reports.Portfolio.PortfolioStructureReport
```

---

## 8) Report Custom Translations 

_(Content pending — how the report UI is localized.)_

---

*Lluis Franco*  
*September 2023*  
