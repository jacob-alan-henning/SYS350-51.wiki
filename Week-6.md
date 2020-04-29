**PowerCLI**

_New-VM -Name 'TestVM' –VMHost 'VMHost-1' -Datastore 'TestDatastore' -DiskGB 40 -MemoryGB 8 -NumCpu 2 -NetworkName 'Virtual Machine Network_

_New-Template -VM 'TestVM' -Name "Server2012R2Template" -Datastore 'TestDatastore' -Location 'TestLocation'_

_New-OSCustomizationSpec -Name 'WindowsServer2012' -FullName 'TestName'_

_$OSSpecs = Get-OSCustomizationSpec -Name 'WindowsServer2012'_
_$VMTemplate = Get-Template -Name 'Server2012R2Template'_
_New-VM -Name 'TestVM' -Template $VMTemplate -OSCustomizationSpec $OSSpec -VMHost 'VMHost-1' -Datastore 'TestDatastore_

