## Extract only filename from full file path

`UPDATE [FalconConsolidations].[consolidations].[Downloads]`

`SET FileName = RIGHT([ResponseTitle], CHARINDEX('\', REVERSE([ResponseTitle])) -1)  `

`WHERE providerid <> 2`