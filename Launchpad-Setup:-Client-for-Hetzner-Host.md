## Client device
Paka's Asus laptop running Ubuntu 20.04 

## Steps
1. Install Taskfile (on Ubuntu)

    ```
    wget https://github.com/go-task/task/releases/download/v3.17.0/task_linux_amd64.tar.gz
    tar zxvf task_linux_amd64.tar.gz
    sudo ln -s /home/alex/task /usr/local/bin
    ```
    1. adjust `sudo ln ...` step to your `task` download path

1. Use `launchpad-starter` as declarative infrastructure template

    ```
    cd code/IndexerDAO
    git clone https://github.com/graphops/launchpad-starter launchpad-infra
    cd launchpad-infra
    git remote remove origin
    ```
    1. Create repo in GitHub (or comparable). Mine is called "IndexerDAO/launchpad-infra"

    ```
    git remote add origin https://github.com/IndexerDAO/launchpad-infra.git
    git push origin main
    ```

1. Install `launchpad-core` and remaining local dependencies

    ```
    sudo task launchpad:setup
    git add .
    git commit -m "feat: added launchpad-core submodule"
    git push origin main
    ```

1. Update `inventory/inventory.yaml` with our host IP, port, and username
Using [`single_node.sample.yaml`](https://github.com/graphops/launchpad-starter/blob/main/inventory/samples/single-node.sample.yaml) template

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
1. Remove old fingerprint from `~/.ssh/known_hosts`
    ```
    nano `~/.ssh/known_hosts`
    ctrl + k
    crtl + x
    y
    ```

1. Bootstraps host with Kubernetes

    ```
    task hosts:apply-base -- -e ansible_ssh_port=22 -e ansible_user=root
    task hosts:apply-k0s
    mkdir -p ~/.kube
    mv ~/.kube/config ~/.kube/config.backup.$(date +%s)
    cp inventory/artifacts/k0s-kubeconfig.yml ~/.kube/config
    chmod 600 ~/.kube/config
    ```

1. Install non-Graph components of our stack

    ```
    task releases:apply-base
    ```

1. Configure Graph Goerli Indexer Stack to connect with existing Erigon node (Alchemy)

    Generate a SealedSecret encryptedData key with the "utils:seal-secrets" task
    * `task utils:seal-secrets -- -n graph-goerli -s graph-operator-mnemonic -k mnemonic -v "your mnemonic words"`


    Update the configuration files in the helmfiles/release-values/graph-goerli folder to ensure they are correct.
    * [./helmfiles/release-values/graph-goerli/graph-operator-mnemonic.yaml](https://github.com/graphops/launchpad-starter/blob/main/helmfiles/release-values/graph-goerli/graph-network-indexer.yaml)
        * `resources`: "RECOMMENDED, safe to commit" option
    * [./helmfiles/release-values/graph-goerli/graph-node.yaml](https://github.com/graphops/launchpad-starter/blob/main/helmfiles/release-values/graph-goerli/graph-node.yaml)
        * `chains.mainnet.provider.url`: Alchemy Node URL
    * [./helmfiles/release-values/graph-goerli/graph-network-indexer.yaml](https://github.com/graphops/launchpad-starter/blob/main/helmfiles/release-values/graph-goerli/graph-network-indexer.yaml)
        * `indexerDefaults.config.ethereum`: Do I need to change this?
        * `indexerDefaults.config.indexer-address`: Indexer wallet address
        * `indexerAgent.config.public-indexer-url`: Alchemy Node URL
        * `indexerAgent.config.network-subgraph-deployment`: QmeTrzKtD7fuNScLZFE4QtcmFqNfcePRumkHNdZhoZSA3G
        * `indexerAgent.config.dai-contract`: 0x9e7e607afd22906f7da6f1ec8f432d6f244278be
        * `indexerAgent.config.epoch-subgraph-endpoint`: https://api.thegraph.com/subgraphs/name/graphprotocol/goerli-epoch-block-oracle
        * `indexerService.config.client-signer-address`: 0xe1EC4339019eC9628438F8755f847e3023e4ff9c



1. Install the Graph Goerli Indexer Stack

    `task releases:apply -- graph-goerli`
