# Introduction:
This gets a computer target group from the WSUS Database.  

# Parameters:

## ComputerTargetGroupName:
This is the naming pattern of the groups you're querying.  

# Examples:

This gets a list of computer target groups with the patter wksgroup

```Powershell
Get-ECSWSUSComputerTargetGroup -ComputerTargetGroupName "*wksgroup*"
```

This gets a list of any computer target group with the pattern wks or srv in the name.

```Powershell
Get-ECSWSUSComputerTargetGroup -ComputerTargetGroupName @("*wks*","*srv*")
```
