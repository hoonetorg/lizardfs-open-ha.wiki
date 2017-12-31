# Settings in mfsmaster.cfg
```
PERSONALITY = ha-cluster-managed
ADMIN_PASSWORD = hoonetorg
MASTER_HOST = <VIP>
```
# Stopping old Master

## Slow and clean
`systemctl stop lizardfs-master.service`

or

`mfsmaster -o ha-cluster-managed stop`

## Quick, but therefore probably dirty
`lizardfs-admin stop-master-without-saving-metadata localhost 9421`

# Remove VIP from old master
## f.e.:
`ip a d <VIP/VIPMASK> dev <VIPDEVICE>`

# Starting old Master as shadow
`systemctl start lizardfs-master.service`

or

`mfsmaster -o ha-cluster-managed -o initial-personality=shadow start`

# Checking transaction counter on all hosts and decide where to start new master
```
lizardfs-admin metadataserver-status --porcelain <server1> 9421 (old master)
shadow	disconnected	0
lizardfs-admin metadataserver-status --porcelain <server2> 9421 (new master)
shadow	disconnected	2416308
lizardfs-admin metadataserver-status --porcelain <server3> 9421
shadow	disconnected	2416308
```
## master can be started on <server2> or <server3>

# promote master
`echo "hoonetorg"|lizardfs-admin promote-shadow <new_master_IP_or_hostname> 9421`

# assign VIP to new master
`ip a a <VIP/VIPMASK> dev <VIPDEVICE>`