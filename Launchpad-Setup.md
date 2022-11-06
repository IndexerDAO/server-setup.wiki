# Host device

1. Login to host device via ssh (username/password method)

2. Run [`installimage`](https://docs.hetzner.com/robot/dedicated-server/operating-systems/installimage/) script while in ([Rescue System](https://docs.hetzner.com/robot/dedicated-server/troubleshooting/hetzner-rescue-system))

```
installimage -n slimdexor -r no -i images/Ubuntu-2204-jammy-amd64-base.tar.gz -d nvme0n1,nvme1n1 -p /boot:ext3:512M,lvm:vg0:all -v vg0:root:/:ext4:all
```

3. configure ssh key access from controller machine



---

## Install Ubuntu (From [Rescue System](https://docs.hetzner.com/robot/dedicated-server/troubleshooting/hetzner-rescue-system))
[`installimage`](https://docs.hetzner.com/robot/dedicated-server/operating-systems/installimage/) 

`Ubuntu`

[`Ubuntu-2004-focal-64-minimal`](https://docs.hetzner.com/robot/dedicated-server/operating-systems/standard-images/)

```
SWRAIDLEVEL 0
...

HOSTNAME <Our Name>
...

PART swap swap 128G 
PART /boot ext3 1024M
PART / ext4 all
```
* MODIFY WITH UPDATED VALUES FOR PART(s)

`F10` -> `yes` -> `yes`

`reboot`

`hostname -I`
* copy IP address for use in Launchpad configuration
* we'll use 167.235.254.232 for this example

## Set up basic dependencies

```
apt update && apt upgrade
apt install build-essential
apt install git
apt install unzip
```

## User management

```
adduser paka
usermod -aG sudo paka
su paka
cd ~
mkdir .ssh
touch .ssh/authorized_keys
chmod 700 .ssh
chmod 600 .ssh/authorized_keys
cd .ssh
nano authorized_keys
```
* add public key(s) to `authorized_keys`, one key per line

`sudo nano /etc/ssh/sshd_config`
* set `PasswordAuthentication no` if not already set as such

# Client device
## Install Taskfile (on Ubuntu)
```
wget https://github.com/go-task/task/releases/download/v3.17.0/task_linux_amd64.tar.gz
tar zxvf task_linux_amd64.tar.gz
sudo ln -s /home/alex/task /usr/local/bin
```
* adjust `sudo ln ...` step to your `task` download path

## Use `launchpad-starter` as declarative infrastructure template

```
git clone https://github.com/graphops/launchpad-starter my-new-infra
cd my-new-infra
git remote remove origin
git remote add origin git@github.com:you/your-infra.git
git push origin main
```
* update `my-new-infra` and `git@github.com:you/your-infra.git` to match your real values

## Install `launchpad-core` and remaining local dependencies

```
task launchpad:setup
git add .
git commit -m "feat: added launchpad-core submodule"
git push origin main
```

## Update `inventory/inventory.yaml` with our host IP, port, and username
Using [`single_node.sample.yaml`](https://github.com/graphops/launchpad-starter/blob/main/inventory/samples/single-node.sample.yaml) template

``` yaml
# Example of an inventory for single host that will be configured
# as both the Kubernetes master and as a Kubernetes worker node

all:
  vars:
    hardened_ssh_port: &hardened-ssh-port 22
  hosts:
    my-first-host: # you can customise the name of your host
      ansible_host: 167.235.254.232

init_group:
  hosts:
    my-first-host:
  vars:
    ansible_user: root
    hardened_ssh_port: *hardened-ssh-port
    main_user: &main-user paka
    enable_sshd_config: false # change to true to enable ssh hardening and lock port 22
    enable_lvm_config: false

k0s:
  vars:
    ansible_user: *main-user
    become: true
    k0s_version: v1.24.6+k0s.0
    k0s_use_custom_config: false
    ansible_ssh_port: *hardened-ssh-port
  children:
    initial_controller:
      hosts:
        my-first-host:
      vars:
        # --no-taints removes node-role.kubernetes.io/master taint
        # so that k8s workloads can be provisioned on the controller node
        # konnectivity-server is not required in a one node flat network cluster
        extra_args: "--enable-worker --no-taints --disable-components konnectivity-server"
```

## Bootstraps host with Kubernetes

```
task hosts:apply-base
task hosts:apply-k0s
mkdir -p ~/.kube
mv ~/.kube/config ~/.kube/config.backup.$(date +%s)
cp inventory/artifacts/k0s-kubeconfig.yml ~/.kube/config
chmod 600 ~/.kube/config
```

## Install non-Graph components of our stack

```
task releases:apply-base
```

## Install Erigon, Nimbus, and Proxyd for Ethereum Goerli
Update the configuration files in the helmfiles/release-values/eth-goerli folder to ensure they are correct. 

You will need to generate a JWT and configure Erigon and Nimbus with it.

`task releases:apply -- eth-goerli`

## Install The Graph Goerli Indexer stack
Update the configuration files in the helmfiles/release-values/graph-goerli folder to ensure they are correct.

`task releases:apply -- graph-goerli`

## Use remote-toolbox to allocate to subgraphs and begin serving requests
TODO

