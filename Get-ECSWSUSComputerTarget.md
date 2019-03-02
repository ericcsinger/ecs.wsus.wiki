# Introduction:
This gets a computer target from the WSUS Database.  This object is needed for other commands, but can be used for standalone information. 

# Parameters:

## ComputerTarget:
This is the naming pattern of the systems you're querying.  Don't forget that WSUS stores the FQDN of most systems, so you might want to specify computername*.
    
You can also specify other naming patterns like compu*Name*

# Examples:

This is an example gets any computer with wks in the name

```Powershell
Get-ECSWSUSComputerTarget -ComputerTarget "*wks*"
```

This example uses an array of objects

```Powershell
Get-ECSWSUSComputerTarget -ComputerTarget @("*wks*","*pc-*") 
```

This example gets a list of computer names with wks or pc- in the name.

```Powershell
Get-ECSWSUSComputerTarget -ComputerTarget @("*wks*","*pc-*")
```
