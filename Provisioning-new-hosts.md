## Ansible

Before we can run ansible, we need to install python on the hosts. _TODO: include python in the AMI so this step isn't necessary._

    $ for host in ...; do ssh $host DEBIAN_FRONTEND=noninteractive apt-get install -y python; done


## Disk mounts

All hosts are provisioned with a 16G volume for `/var/log`. The disk must be manually initialized and mounted. Some instances (solr, jenkins) have additional volumes for data which also must be manually initialized and mounted.

_TODO: add specific commands here or a script. [initialize-stateful.sh](https://github.com/GSA/datagov-infrastructure-modules/blob/master/modules/stateful/bin/initialize-stateful.sh) is a good place to start._

_Note: for newer t3 instances, NVMe virtual devices are used instead of SATA, which look like `/dev/nvme0n1p1`, `/dev/nvme1n1p1`, etc._