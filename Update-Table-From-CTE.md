Update records from a table using a CTE as a filter (join several tables):

```SQL
;WITH CTE_GBP_PRICES AS
(
SELECT 
PD.*
FROM assets.PhotoDetails PD
INNER JOIN assets.Assets A
ON A.AssetIdGUID = Pd.ItemIdGUID
WHERE PD.ItemTypeId = 1 AND A.AssetTypeId = 1 AND A.AssetCurrencyId = 34 AND PD.DetailValueDate > '20241231'
)

/*
--Uncomment this part
UPDATE CTE_GBP_PRICES
SET Quote = Quote / 100
*/

SELECT * FROM CTE_GBP_PRICES
```