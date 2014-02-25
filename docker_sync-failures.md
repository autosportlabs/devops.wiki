Docker seems to unmount layers in the wrong order sometimes, making it so that you can't delete a container.  This causes our `docker_sync.py` script to fail.

## symptom

   Error: container_delete: Cannot destroy container rclive-backend: Driver devicemapper failed to remove root filesystem bc77f4904608162b94b0f3407a235b073de1c2eb9d4f7716197c2f0d31b25978: device or resource busy

## resolution

As root: 

* stop running containers (`docker ps -a -q | xargs docker stop`)
* `service docker stop`
* `for i in /dev/mapper/docker-*; do umount -l $i; dmsetup remove $i; done`
* `service docker start`
* `docker_sync.py`