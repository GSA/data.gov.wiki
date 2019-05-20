Before we can run ansible, we need to install python on the hosts. _TODO: include python in the AMI so this step isn't necessary._

    $ for host in ...; do ssh $host DEBIAN_FRONTEND=noninteractive apt-get install -y python; done
