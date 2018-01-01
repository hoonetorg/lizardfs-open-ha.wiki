# Settings in mfsmaster.cfg (on all LFS - Master - servers)
```
PERSONALITY = ha-cluster-managed
ADMIN_PASSWORD = hoonetorg
MASTER_HOST = <VIP>
```
# Stopping old Master (on old Master:master)

## Slow and clean
`systemctl stop lizardfs-master.service`

or

`mfsmaster -o ha-cluster-managed stop`

## Quick, but therefore probably dirty (possible to run this command on any of the master servers)
`lizardfs-admin stop-master-without-saving-metadata <old-Master:master-IP> 9421`

# Remove VIP from old Master (on old Master:master)
## f.e.:
`ip a d <VIP/VIPMASK> dev <VIPDEVICE>`

# Checking max transaction counter with mfsmetarestore (on each Master) 
`mfsmetarestore -g -d /var/lib/mfs`

# Additionally restore metadata at best with mfsmetarestore (on old Master:master)
`mfsmetarestore -a -d /var/lib/mfs`

# Starting old Master as shadow (on old Master:master)
`systemctl start lizardfs-master.service`

or

`mfsmaster -o ha-cluster-managed -o initial-personality=shadow start`

# Checking transaction counter on all hosts and decide where to start new master (on any Master server)
```
lizardfs-admin metadataserver-status --porcelain <server1> 9421 (old master)
shadow	disconnected	0
lizardfs-admin metadataserver-status --porcelain <server2> 9421 (possible new master)
shadow	disconnected	2416308
lizardfs-admin metadataserver-status --porcelain <server3> 9421 (possible new master)
shadow	disconnected	2416308
```

## master can be started on `<server2>` or `<server3>`

# promote master (on any Master server)
`echo "hoonetorg"|lizardfs-admin promote-shadow <new_master_IP_or_hostname> 9421`

# assign VIP to new master (on new Master:master)
`ip a a <VIP/VIPMASK> dev <VIPDEVICE>`