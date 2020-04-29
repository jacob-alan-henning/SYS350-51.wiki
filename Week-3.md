Enable esxconsole on the esxi host from vcenter web interface
Ssh into the esxconsole to the esxi server - regular port
Ran the esxstop command but produced an unreadable table - TERM=xterm esxtop outputted a readable table that showed system information
Created a host profile from the existing esxi host in vcenter web interface
Edited the host profile with the following 
Added Administrator account 
Changed NTP servers to time.nist.gov and pool.ntp.org
Enabled FTP on the firewall
Edited the log level of the agent to verbose from info
Edited etc.motd
Applied the profile to the host
Ran a compliance check on the host - was not compliant - clicked the screen to remediate
