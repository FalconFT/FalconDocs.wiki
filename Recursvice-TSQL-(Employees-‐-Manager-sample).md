How to create a SQL sentence based on Employees table, which has a hierarchy based on EmployeeId and ManagerId.
EmployeeId is unique, represents the ID of an employee.
ManagerId can be NULL if the employee has no manager, and if not, it's the EmployeeId of the manager.

![image](https://github.com/user-attachments/assets/7d377531-5e13-4717-b5f8-4cdff550eea7)

```SQL
DECLARE @EmployeeId INT = 11 --Employee and all its descendants

;with cte as 
(
    SELECT 
		E.EmployeeId, E.EmployeeName, E.ManagerId, E.IsEnabled, 1 AS IsTheBoss
		FROM hr.Employees E
		WHERE E.EmployeeId = @EmployeeId
    UNION all
    SELECT E.EmployeeId, E.EmployeeName, E.ManagerId, E.IsEnabled, 0 AS IsTheBoss
	FROM cte 
        inner join hr.Employees E on cte.EmployeeId = E.ManagerId
)

SELECT * FROM cte 
WHERE cte.IsEnabled = 1
ORDER BY cte.IsTheBoss DESC, cte.EmployeeName
```

Returns

```
EmployeeId	EmployeeName	ManagerId	IsEnabled	IsTheBoss
11	Josep Palomera Carbonell	22	1	1
79	AFA - Autoritat Financera Andorrana	11	1	0
6	Albert Gonzalez Rasilla	11	1	0
88	Andrea Roldan	4	1	0
54	Enric Mestres i Camps	11	1	0
84	Fran Raya	11	1	0
81	Jordi Mora Pifarré	4	1	0
10	Jose Manuel Encontra Garcia	11	1	0
29	Josep Cases Tartera	6	1	0
4	Judith Estopiñan Pascual	11	1	0
59	Laila Hermoso Perillo	11	1	0
21	Leopoldina Magano Brito E Silva	14	1	0
7	Lluis Franco Montanyes	6	1	0
12	Luis San Segundo Guirado	11	1	0
39	Mireia Alonso Casas	11	1	0
13	Miriam Martinez Riera	59	1	0
62	Miriam Martinez Riera (2)	59	1	0
14	Monica Guillen Palazón	59	1	0
5	Nuria Vilardell Pascual	4	1	0
```