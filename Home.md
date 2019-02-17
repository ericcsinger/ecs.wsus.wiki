# Introduction:
This Powershell module is a collection of functions related to WSUS.  I was unhappy with how slow the WSUS web API's were and the lack of native WSUS powershell commands, so I wrote a module that queries the information from the database.  

# How this module will be used:
This module can be used to report on various aspects of your WSUS environment.  

# How the versioning works:

**Magor version:**
I will only increment the major version if there are breaking changes in this module.

**Minor version:**
I will only increment the minor version if there are new features.  New features could be anything from new functions, to something as small as adding a parameter.

**Revision version:**
This will only be incremented when there are bug fixes, spelling fixes, or even performance improvements.  

# How to retrieve this module:
The easiest way to access this module is to retrieve it from the Powershell public repository.  Fire up Powershell, and run the following commands depending on which action you attempting to perform.

If you only want to install this module or update this module, use the following:

**Install Module:**
```Powershell
Install-Module -Name ECS.WSUS
```
**Upgrade and existing module:**
```Powershell
Update-Module -Name ECS.WSUS
```

# Dependent modules:
* SqlServer

# Contributions:
Presuming someone wants to help make this module better, by all means it's appreciated.    Feel free to submit a pull request, and if everything checks out, I'll commit it, and also provide credit for your contributions.



