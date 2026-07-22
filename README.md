# azure-network-automation
PowerShell automation scripts for deploying Azure VNets, subnets, and network security controls
$rg = "rg-test-demo"
$loc = "eastus"

# 1. Create VNet 1 (10.0.0.0/16)
$sub1 = New-AzVirtualNetworkSubnetConfig -Name "snet-workload" -AddressPrefix "10.0.1.0/24"
$vnet1 = New-AzVirtualNetwork -ResourceGroupName $rg -Name "vnet-test-demo" -Location $loc -AddressPrefix "10.0.0.0/16" -Subnet $sub1

# 2. Create VNet 2 with non-overlapping range (10.1.0.0/16) and matching subnet
$sub2 = New-AzVirtualNetworkSubnetConfig -Name "snet-workload" -AddressPrefix "10.1.1.0/24"
$vnet2 = New-AzVirtualNetwork -ResourceGroupName $rg -Name "vnet-test-demo-02" -Location $loc -AddressPrefix "10.1.0.0/16" -Subnet $sub2

# 3. Create 2-Way Peering
Add-AzVirtualNetworkPeering -Name "peer-vnet1-to-vnet2" -VirtualNetwork $vnet1 -RemoteVirtualNetworkId $vnet2.Id -AllowVirtualNetworkAccess
Add-AzVirtualNetworkPeering -Name "peer-vnet2-to-vnet1" -VirtualNetwork $vnet2 -RemoteVirtualNetworkId $vnet1.Id -AllowVirtualNetworkAccess

Write-Host "SUCCESS: Both VNets created and peered without portal errors!" -ForegroundColor Green
