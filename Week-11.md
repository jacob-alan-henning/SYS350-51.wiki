**Sites and Services**
1. Use Sites and services snap in to create the relevant sites and subnets.
2. Both partners create DNS forwarder entries in the DNS snap in for each respective domain
3. one partner creates a two way trust in the domains and trusts snap-in

**CA and ADFS**
1. Install enterprise root CA role on secondary DC
2. check that the CA issued certs for dcs
3. Request/issue web cert that for adfs.henning.local
4. create DNS entry for adfs.henning.local
5. install ADFS role
6. enable DRS
7. enable test page