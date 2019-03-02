# Introduction:
This provides a report of data similar to what you might find in the web console of WSUS.

# Parameters:

## ComputerTargetObject:
This is the computer target object that you'll pipe from a command such as Get-ECSWSUSComputerTarget or the Get-ECSWSUSComputerTargetInTargetGroup

## IncludeNonApplicableUpdates:
By default, we only grab applicable updates.  There may be a reason i can't forsee thatto see ALL updates for a given computer, using this switch if that's the case.

## UpdateApprovalAction:
This is to influence whether you only want to report on updates that are approved, not approved or any status.  We default to any.

## DetailedReport:
By default, we only show a high level summary, which does not include the updates themselves.  If you want to see the individual updates installation state, use this switch.

# Examples:

This example gets any computer with adm in the name, shows applicable updates only, that were set to install and we'll see details as well.

```Powershell
Get-ECSWSUSComputerTarget -ComputerTargetName *adm* | Get-ECSWSUSComputerTargetReport -UpdateApprovalAction Install -DetailedReport
```

This example, we'll get any adm computer, any approval action, and we'll also include the update status of ALL updates for this system.  We'll only show a summary report.

```Powershell
Get-ECSWSUSComputerTarget -ComputerTargetName *adm* | Get-ECSWSUSComputerTargetReport -IncludeNonApplicableUpdates 
```