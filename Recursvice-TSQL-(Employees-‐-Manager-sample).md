
'''csharp
DECLARE @EmployeeId INT = 19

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
'''