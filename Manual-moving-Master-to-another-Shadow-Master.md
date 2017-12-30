# Settings in mfsmaster.cfg
```
PERSONALITY = ha-cluster-managed
ADMIN_PASSWORD = hoonetorg
```
# Stopping old Master

## Slow and clean
`systemctl stop lizardfs-master.service`

## Quick, but therefore probably dirty
`stop-master-without-saving-metadata localhost 9421`

# Starting old Master as shadow
``