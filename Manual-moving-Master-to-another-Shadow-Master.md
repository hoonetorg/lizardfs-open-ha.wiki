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

## Remove VIP from old master
### f.e.:
`ip a d <VIP/VIPMASK> dev <VIPDEVICE>`

# Starting old Master as shadow
`systemctl start lizardfs-master.service`

or

`mfsmaster -o ha-cluster-managed -o initial-personality=shadow start`
