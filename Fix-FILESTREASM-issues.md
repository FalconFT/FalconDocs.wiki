## Cause: 

After restarting SQL Server services, FILESTREAM stops working (no access).

This may be caused because Database is in single user mode due the daily process failed

## Solution:

Execute this script from SQL Server Management Studio

`ALTER DATABASE Falcon SET MULTI_USER`