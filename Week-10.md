**ADDS LAB**
1. Install ADDS role on two DCS.
2. In Vcenter web interface create an affinity rule to prevent them from being on the same host
Note: Jackson stole one esxi host so I can't see one of the DC's but its on the same network so doesn't matter

**PowerCli**
1. Install-Module -Scope localuser VMWare.PowerCLI in PS
2. use cmdlts like Get-Vm