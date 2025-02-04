<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Custom Classifications for Reports in Falcon</h1>
<p>When creating <strong>custom classifications</strong> for reports such as <strong>Portfolio Composition, Performance Attribution</strong>, etc., Falcon allows us to extend the <strong>system custom list 39 (Asset Portfolios Classification)</strong>. This classification corresponds to the table <strong><code inline="">[list].[ListItemNames]</code></strong> and can be queried using the following SQL statement:</p>
<pre><code class="language-sql">SELECT TOP (1000) [ListItemNameId]
      ,[ListNameId]
      ,[Name]
      ,[Description]
      ,[Priority]
      ,[MultiselectBitValue]
  FROM [Falcon].[list].[ListItemNames]
  WHERE [ListNameId] = 39
</code></pre>
<h2>System Classification Overview</h2>

ListNameId | ListTypeId | Name | Description | IsSystem
-- | -- | -- | -- | --
39 | 0 | Asset Portfolios Classification | Asset Portfolios Classification | 1


<p>The <strong>new items</strong> created will have an <strong>ID greater than 1,000,000</strong>.</p>
<hr>
<h2>Steps for Classification and Translation</h2>
<p>To ensure correct classification and avoid issues where new items appear as <strong><code inline="">#NT</code> (not translated)</strong> in reports, follow these steps:</p>
<h3>1. Classify New Items</h3>
<p>Each newly created item must be classified by retrieving its <strong>new ID</strong> and <strong>positioning it within the report groups</strong> in the following tables:</p>
<ul>
<li><strong><code inline="">[analysis].[MapAssetPortfolioClassificationToAssetReportIdGroup]</code></strong>
<ul>
<li>Create a record with a <strong>unique ID (Default Position)</strong> for each list item.</li>
</ul>
</li>
<li><strong><code inline="">[analysis].[MapAssetPortfolioClassificationToAssetReportOrderGroup]</code></strong>
<ul>
<li>Create a record specifying the <strong>order (Default Position)</strong> for each list item.</li>
</ul>
</li>
</ul>
<h3>2. Provide Translations</h3>
<p>After classification, translations must be added to ensure they display correctly in reports. The translations should be inserted into the table <strong><code inline="">[analysis].[LocalizationServiceReportsItems]</code></strong> with the following properties:</p>
<ul>
<li><strong><code inline="">ObjectId</code></strong> → Unique ID assigned during classification.</li>
<li><strong><code inline="">ObjectName</code></strong> → <code inline="">'ResolveAssetTypeGroupName'</code>.</li>
<li><strong><code inline="">ReportTypeName</code></strong> → Since this column <strong>does not allow NULL values</strong>, an empty string (<code inline="">''</code>) should be used.</li>
</ul>
<hr>
<h2>Important Notes</h2>
<ul>
<li>If translations are not provided, the items will appear as <strong><code inline="">#NT</code> (not translated)</strong> in reports.</li>
<li>Ensure that all newly created classification items have corresponding translation records.</li>
<li>Follow the correct order for classification and translation to maintain consistency in reports.</li>
</ul>
<p>By following these steps, Falcon's reporting system will properly recognize and display custom classifications. 🚀</p></body></html><!--EndFragment-->
</body>
</html>