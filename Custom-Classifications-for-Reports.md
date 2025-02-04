## Custom Asset Classifications for Reports Overview

When creating <strong>custom classifications</strong> for reports such as <strong>Portfolio Composition, Performance Attribution</strong>, etc., Falcon allows us to extend the **system custom list 39 (Asset Portfolios Classification)**. 
This classification corresponds to the table **[list].[ListItemNames]**:

```sql
SELECT TOP (1000) [ListItemNameId]`
    ,[ListNameId]`
    ,[Name]`
    ,[Description]`
    ,[Priority]`
    ,[MultiselectBitValue]`
FROM [Falcon].[list].[ListItemNames]`
WHERE [ListNameId] = 39`
```

![image](https://github.com/user-attachments/assets/c2a0a7c5-44f1-48ce-841c-eab5cb9062a9)

> [!NOTE]
The new items created will have an ID greater than 1,000,000.

### Steps for Classification and Translation

To ensure correct classification and avoid issues where new items appear as **#NT** (not translated) in reports, follow these steps:

### Classify New Items
Each newly created item must be classified with new ID and order position it within the report groups in the following tables:

1. Create a record with a <strong>unique ID (Default Position)</strong> for each list item.

- [analysis].[MapAssetPortfolioClassificationToAssetReportIdGroup]

![image](https://github.com/user-attachments/assets/12e4b173-e530-4a93-98fc-92225a890954)
(new list items with new created unique IDs 25 and 26)

2. Create a record specifying the order (Default Position) for each list item.

- [analysis].[MapAssetPortfolioClassificationToAssetReportOrderGroup]

![image](https://github.com/user-attachments/assets/4cc1bb73-9d81-4f7b-a887-3c197527e681)
(new list items with custom order position 25 and 26)

3. Provide Translations

After classification, translations must be added to ensure they display correctly in reports. The translations should be inserted into the table [analysis].[LocalizationServiceReportsItems] with the following properties:

- ObjectId → Unique ID assigned during classification.
- ObjectName → "ResolveAssetTypeGroupName"
- ReportTypeName → Since this column does not allow NULL values, an empty string should be used.

<h2>Important Notes</h2>
<ul>
<li>If translations are not provided, the items will appear as <strong><code inline="">#NT</code> (not translated)</strong> in reports.</li>
<li>Ensure that all newly created classification items have corresponding translation records.</li>
<li>Follow the correct order for classification and translation to maintain consistency in reports.</li>
</ul>
<p>By following these steps, Falcon's reporting system will properly recognize and display custom classifications. 🚀</p></body></html><!--EndFragment-->
</body>
</html>