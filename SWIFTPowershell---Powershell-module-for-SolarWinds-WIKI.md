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

## Add a Computer and test to see if it is working.
`
Add-SWNodeWin -ComputerName Computer.example.com
`

##Add a group 
`
Add-SWGroup -Group mygroup
`

##Add a Subgroup
`
Add-SWGroup -Parent mygroup -Group mygroup2
`

##Add a SubGroup with filter with app custom property equal to SolarWinds

`
App="SolarWinds"
$GroupMembers = @(
 @{ Name = "My Lookup"; Definition = "filter:/Orion.Nodes[CustomProperties.App='$App']" } 
) 
Add-SWGroup -Parent mygroup -Group mygroup2 -GroupMembers=$GroupMembers
`
This are just a few functions. It can do so much more.








