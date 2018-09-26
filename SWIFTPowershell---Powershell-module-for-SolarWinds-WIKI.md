Welcome to the SWIFTPowershell wiki!

SWIFTPowershell makes SolarWinds Powershell features easy. Not only is it easy it is advanced.

Examples

## Get a List of Nodes
`
Get-SWNode
`

## Get a List of Groups
`
Get-SWGroup
`

## Get a List of Application Templates
`
Get-SWApp
`

## Add a Computer and test
`
Add-SWNodeWin -ComputerName Computer.example.com
`

## Remove a Computer
`
Remove-SWNode -ComputerName Computer.example.com
`

## Add Group
`
Add-SWGroup -Group mygroup
`

## Add a subgroup
`
Add-SWGroup -Parent mygroup -Group mygroup2
`

## Add a SubGroup with app nodes that have custom property App equal to SolarWinds
```
$App="SolarWinds"
$GroupMembers = @(
 @{ Name = "My Lookup"; Definition = "filter:/Orion.Nodes[CustomProperties.App='$App']" } 
) 
Add-SWGroup -Parent mygroup -Group mygroup2 -GroupMembers=$GroupMembers
```

## Remove a Group
`
Remove-SWGroup -Group mygroup
`


