The base AMI is used to build "real" AMIs via Packer.  There's not much more to this image than a barebones CentOS 6 install.

1. Launch an EC2 instance; any RedHat-based instance should do
2. attach a 10G EBS volume to the new instance; note its volume id and the block device it is attached as
3. log in as root
4. [enable the epel repo](http://fedoraproject.org/wiki/EPEL#How_can_I_use_these_extra_packages.3F) if not already installed
4. install the following packages via yum: `python-pip`, `jq`, `git`, `python-imgcreate`
5. install `awscli` via `pip`
6. clone [blalor/ami-creator](https://github.com/blalor/ami-creator)
7. clone [autosportlabs/vm-image-configs](https://github.com/autosportlabs/vm-image-configs)
8. export your `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` variables
9. cd to `vm-image-configs/kickstart/centos6-minimal`
10. run `/path/to/ami-creator/utils/create-ami.sh ./amazon.cfg "ASL CentOS 6 $( date +%s )" <block device> <volume id>`

The resulting AMI is *very* stripped down.  Like ssh and that's about it.  It's ideal for feeding into Packer, however.