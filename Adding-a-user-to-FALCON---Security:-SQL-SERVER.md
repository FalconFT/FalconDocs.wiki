# SQL SERVER

To add a SQL SERVER user to 'FALCON' you must:

Open SQL Server Management Studio and connect to the server

> **Note**
> Check our [public documentation](https://github.com/FalconFT/FalconDocs/wiki)

Once connected, go to Security/Logins and create a new login using 'SQL Server authentication'.

Login name: user_name (without spaces)
Password: The user's password
Also, remember to uncheck Enforce password policy in order to avoid complex password policy or expiration issues.

![image](https://user-images.githubusercontent.com/6582934/186689393-52a168c4-c88a-40c5-bf25-ab27442610b7.png)

Go to second tab 'Server Roles' and check sysadmin role
![image](https://user-images.githubusercontent.com/6582934/186690673-c9300d78-9b2e-4251-8004-947c387f830e.png)

