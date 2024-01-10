## Extract only filename from full file path

`''
UPDATE [TABLE]
SET FileName = RIGHT([FullFilePath], CHARINDEX('\', REVERSE([FullFilePath])) -1)
WHERE providerid <> 2
`''