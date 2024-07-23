## Cause 1

After restarting SQL Server services, FILESTREAM stops working (no access).

This may be caused because Database is in single user mode due the daily process failed

### Solution 1

Execute this script from SQL Server Management Studio

```tsql
ALTER DATABASE Falcon SET MULTI_USER
```

## Cause 2

FILESTREAM may be corrupted for unknown reasons. This means all data in tables is still ok, but SQL Server is unable to mount UNC path to access files and folders. It's also impossible to access from SQL Server Management Studio (Database / Tables / FileTables / Explore FileTable Directory)

### Solution 2

1 - Stop SQL Server service

2 - **WAIT 30 to 60 seconds for unmounting UNC resource**

3 - Execute this script and cross your fingers ;)

```tsql
SELECT DB_NAME(database_id) AS DatabaseName, non_transacted_access_desc
FROM sys.database_filestream_options;
 
EXEC sp_configure 'filestream_access_level', 2;
RECONFIGURE;
 
USE master;
GO
ALTER DATABASE FALCON SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
GO
-- OPTIONAL (uncomment next line only if Filestream is corrupted)
-- DBCC CHECKDB('FALCON', REPAIR_ALLOW_DATA_LOSS);
GO
ALTER DATABASE FALCON SET MULTI_USER;
```