## Small guide for adding a SQL SERVER user to 'FALCON'

### On SQL SERVER

Open SQL Server Management Studio and connect to the server.

> Note: Every server should have a system user named: debugger/debugger (for admin pourposes). You can use this user to connect to the server.

Once connected, go to Security/Logins and create a new login using 'SQL Server authentication'.

* Login name: user_name (**without spaces**)
* Password: The user's password
* Also, **remember to uncheck** 'Enforce password policy' in order to avoid complex password policy or expiration issues.

![image](https://user-images.githubusercontent.com/6582934/186689393-52a168c4-c88a-40c5-bf25-ab27442610b7.png)

Then, go to second tab 'Server Roles' and check sysadmin role
![image](https://user-images.githubusercontent.com/6582934/186690673-c9300d78-9b2e-4251-8004-947c387f830e.png)

Login should be created successfully.

### On FALCON

Now, open 'FALCON' as an admin user and create an employee that matches the previous login.

In 'FALCON' go to ADMINISTRATION/Employees to open the employees list. Then, click 'new'.

Fill the 'Name' with the full name of the employee and 'User Login' with the name of the SQL Login previously created.

Then assign the employee to a company, department and job if needed.
![image](https://user-images.githubusercontent.com/6582934/186692573-4a2b04ec-94a9-4268-9c14-8f6a76917c15.png)

> Note: Remember the new employee ID for later configuring 'FALCON';)

And that's all.
Remember to change 'FALCON' configuration to set this employee as the default 'FALCON' employee in the user's computer.

You can see [how to change the default configuration here](Change-FALCON-server-and-security-configuration).



