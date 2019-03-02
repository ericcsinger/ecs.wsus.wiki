# Introduction:
This command is used to define your connection to the WSUS database.  This function stores your WSUS database connection settings in a global variable, so that subsequent functions do not require you to specify the connection setting each time.

# Parameters:

## WSUSSQLServerName:
This is the name of the SQL server and SQL instance your WSUS database is hosted on.  

## WSUSDatabaseName:
This is the name of the WSUS database you're querying.

## WSUSDatabaseName:
This is the name of the WSUS database you're querying.

## Credential:
If you want to connect using SQL auth, use "Get-Credential" to store your SQL auth username and password in a PS object

# Examples:
This example connect to the database server named, asi-sql-01

```Powershell
Connect-ECSWSUSDatabase -WSUSSQLServerName asi-sql-01 
```

This example connect to the database server named, asi-sql-01, but using the sql auth credentials in the variable $cred

```Powershell
Connect-ECSWSUSDatabase -WSUSSQLServerName asi-sql-01 -Credential $cred
```