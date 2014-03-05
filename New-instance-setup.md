This is *far* too manual.

The first few steps are the same for all instances, regardless of their role.

## create new instance

1. clone the `puppet-config` repo; `cd` to it
2. export your AWS config: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_EC2_REGION`
3. `fab list_amis`; get the AMI ID of the most recent `ASL CentOS 6` image
4. `fab launch_instance:$AMI_ID,<name>,<role>,<environ>[,<instance_type]`  
After this, the new instance will be up and running and the initial `puppet apply` will have been run.  It's not ready to roll, yet, tho.
5. stop basically everything: docker, services, databases, etc.
6. `rm -rf /var/lib/docker && mkdir /var/lib/docker`
7. modify `/etc/fstab` so that the ephemeral volume is mounted at `/var/lib/docker`  
from  
`/dev/xvdb       /mnt    auto    defaults,nofail,comment=cloudconfig     0       2`  
to  
`/dev/xvdb       /var/lib/docker    auto    defaults,comment=cloudconfig     0       2`
8. `umount /mnt && mount /var/lib/docker`
9. `rm -rf /var/lib/docker_container_data` -- _ONLY DO THIS FOR A NEW INSTANCE_
10. attach a new EBS volume to the instance at `/dev/sdf`; 10G is probably sufficient. use `lsblk` to ensure it's mounted and to determine its proper block device name.
11. format and label it: `mkfs.ext4 -L docker_data $BLOCK_DEVICE`
12. Create an `/etc/fstab` entry for it and mount it at `/var/lib/docker_container_data`  
`LABEL=docker_data /var/lib/docker_container_data ext4 defaults 0 2`
13. `mount /var/lib/docker_container_data`