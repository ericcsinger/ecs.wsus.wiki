# Introduction:
his gets a update from the WSUS Database.  This object is needed for other commands, but can be used for standalone information.

# Parameters:

## Update:
This is the naming pattern of the update you're querying.  

It can be the updateid, the kb number, a security builtin, or a pattern of general text in the default title of a given update

# Examples:

This example gets any update with KB3150513 in the default title or the specific update with the id 423E965F-7870-457C-8C29-18D74EAC29B0

```Powershell
Get-ECSWSUSUpdate -Update @("*KB3150513*","423E965F-7870-457C-8C29-18D74EAC29B0")
```