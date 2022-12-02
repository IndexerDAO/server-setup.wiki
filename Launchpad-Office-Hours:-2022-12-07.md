# Paka's quick-start
## Practical prerequisites
### Read [the docs about Indexers](https://thegraph.com/docs/en/network/indexing/)
It may take a few tries since it's dense material

### Client device to configure your Kubernetes cluster
I'm running Ubuntu 20.04 LTS, but macOS works too

### At least one host machine to deploy your Kubernetes cluster
You must be running Ubuntu 22.04 LTS
* Here's our Hetzner `installimage` script to streamline set-up on our [AX41-NVME](https://www.hetzner.com/dedicated-rootserver/ax41-nvme)
    * `installimage -n slimdexor -r no -i images/Ubuntu-2204-jammy-amd64-base.tar.gz -d nvme0n1,nvme1n1 -p /boot:ext3:512M,lvm:vg0:all -v vg0:root:/:ext4:all`

* SSH access must be configured with public key authentication on root
    * `ssh-keygen -t rsa` to create ssh key pair on your client device
    * `ssh root@148.251.235.145` login to your host(s) via ssh (username/password method)
    * `nano ~/.ssh/authorized_keys` on your host device(s) then paste in your public ssh key from client device
        * `ctrl + x` then `y` to save changes

### GitHub account
Will create a repository to host our version-controlled infrastructure configuration

## Install tooling dependencies on your client device
### Taskfile

