# Introduction:
This gets a computer target that is located in a given computer target group(s)

# Parameters:

## ComputerTargetGroupName:
This is the naming pattern of the groups you're querying.  

## TargetIsExplicitMember:
This is used to determine if you want to get computers that are inderect or direct members of a given group.

1 = direct member

0 = indirect member.

Example of a direct member would be ".\Production\SQL\app1", would only show computer groups that are located in the app1 group.

Example of an indirect member would be if you specified ".\Production\SQL\app1", you would get all computer in production + SQL + app1

# Examples:

This example gets a direct membership for all computers that are members of a group name wks-p*

```Powershell
Get-ECSWSUSComputerTargetInTargetGroup -ComputerTargetGroupName "wks-p*" -TargetIsExplicitMember 1
```

This example will get any group with a naming pattern of wks-p and any of it's parent computer group targets.

```Powershell
Get-ECSWSUSComputerTargetInTargetGroup -ComputerTargetGroupName "wks-p*" -TargetIsExplicitMember 0
```
