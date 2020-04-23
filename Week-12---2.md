**Decommission Active Directory**
1. Backup CA with BackupCARole cmdlet on secondary DC
2. Revoke all issued certificates
3. Uninstall CA role in server manager
4. Demote Secondary DC from DC role
5. uninstall DC role on secondary DC
6. Demote DC role on primary DC 
7. Install DC role on primary DC
8. check henning.local with nslookup for SRV records