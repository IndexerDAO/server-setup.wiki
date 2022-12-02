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
    * (Optional): `nano ~/.ssh/known_hosts`, `ctrl + k`, `ctrl + x`, `y` to remove old host ssh fingerprint(s) from `known_hosts` on client
    * `ssh root@148.251.235.145` login to your host(s) via ssh (username/password method)
    * `nano ~/.ssh/authorized_keys` on your host device(s) then paste in your new public ssh key from client device
        * `ctrl + x` then `y` to save changes

### GitHub account
Will create a repository to host our version-controlled infrastructure configuration

## Install tooling dependencies on your client device
### Taskfile
Releases can be found here: https://github.com/go-task/task/releases

Steps on my Ubuntu client with `v3.17.0`:
``` bash
cd ~
wget https://github.com/go-task/task/releases/download/v3.17.0/task_linux_amd64.tar.gz
tar zxvf task_linux_amd64.tar.gz
sudo ln -s /home/alex/task /usr/local/bin # change depending on your download path
```

### Launchpad-Starter
Clone Launchpad-Starter to your client device

``` bash
cd code/IndexerDAO/LOH
git clone https://github.com/graphops/launchpad-starter launchpad-office-hours
cd launchpad-office-hours
git remote remove origin
```

Create GitHub repo to host your infrastructure configuration and commit initial files
``` bash
git remote add origin https://github.com/IndexerDAO/launchpad-office-hours.git
git push origin main
```

### Launchpad-Core
Install launchpad-core submodule, commit changes to git, and push to GitHub

``` bash
sudo task launchpad:setup
git add .
git commit -m "feat: added launchpad-core submodule"
git push origin main
```

Update `inventory/inventory.yaml` with our host IP, port, and username using [single_node.sample.yaml](https://github.com/graphops/launchpad-starter/blob/main/inventory/samples/single-node.sample.yaml) template

``` yaml
# Example of an inventory for single host that will be configured
# as both the Kubernetes master and as a Kubernetes worker node

all:
  vars:
    hardened_ssh_port: &hardened-ssh-port 1500
  hosts:
    slimdexor: # you can customise the name of your host
      ansible_host: 148.251.235.145

init_group:
  hosts:
    slimdexor:
  vars:
    ansible_user: root
    hardened_ssh_port: *hardened-ssh-port
    main_user: &main-user paka
    enable_sshd_config: true # change to true to enable ssh hardening and lock port 22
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
        slimdexor:
      vars:
        # --no-taints removes node-role.kubernetes.io/master taint
        # so that k8s workloads can be provisioned on the controller node
        # konnectivity-server is not required in a one node flat network cluster
        extra_args: "--enable-worker --no-taints --disable-components konnectivity-server"
```

Bootstraps host with Kubernetes

``` bash
task hosts:apply-base -- -e ansible_ssh_port=22 -e ansible_user=root
task hosts:apply-k0s
mkdir -p ~/.kube
mv ~/.kube/config ~/.kube/config.backup.$(date +%s)
cp inventory/artifacts/k0s-kubeconfig.yml ~/.kube/config
chmod 600 ~/.kube/config
```

Install non-Graph components of our stack

``` bash
task releases:apply-base
```

Polygon?!?!