How to create a SQL sentence based on Employees table, which has a hierarchy based on EmployeeId and ManagerId.
EmployeeId is unique, represents the ID of an employee.
ManagerId can be NULL if the employee has no manager, and if not, it's the EmployeeId of the manager.

```csharp
DECLARE @EmployeeId INT = 19 --Employee 19 and all its descendants

;with cte as 
(
    SELECT 
		E.EmployeeId, E.EmployeeName, E.ManagerId
		FROM hr.Employees E
		WHERE E.EmployeeId = @EmployeeId
    union all
    select E.EmployeeId, E.EmployeeName, E.ManagerId
	FROM cte 
        inner join hr.Employees E on cte.EmployeeId = E.ManagerId
)

SELECT * FROM cte 
ORDER BY cte.EmployeeName
```