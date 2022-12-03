## tldr
* Don't need to "...run the part of the stack that stakes tokens to validate new blocks"
* use Erigon for execution client
* Doesn't look like we need a consensus client for Polygon
    * https://polygon.technology/blog/ethereum-merge-faq-and-common-misconceptions
        * > Polygon validators do not need to do anything specific to prepare for the Merge.
          > 
          > Except for a longer withdrawal and deposit time on the polygon bridge, there will be no impact on Polygon's infrastructure suppliers.

## Polygon on Erigon
* https://www.notion.so/Polygon-RPC-using-Erigon-77a651bd46544df5b59ed49f17289f7e
* https://forum.polygon.technology/t/bor-consensus-support-on-erigon/9338
* https://polygontechnology.notion.site/Erigon-Usage-Guide-64be30e49b894ed8b3c6b3da8300acfb
* https://github.com/ledgerwatch/erigon

## Polygon on Launchpad
* https://github.com/graphops/launchpad-core/blob/main/helmfiles/templates/polygon-mainnet.yaml

Depends on:
* https://github.com/graphops/helm-charts/tree/main/charts/resource-injector
    * > Manage Raw Kubernetes Resources using Helm
* https://github.com/graphops/helm-charts/tree/main/charts/erigon
    * > Deploy and scale [Erigon](https://github.com/ledgerwatch/erigon) inside Kubernetes with ease
* https://github.com/graphops/helm-charts/tree/main/charts/proxyd
    * > Deploy and scale [proxyd](https://github.com/ethereum-optimism/optimism/tree/develop/proxyd) inside Kubernetes with ease. 
      > 
      > [Proxyd](https://github.com/ethereum-optimism/optimism/tree/develop/proxyd) is an EVM-blockchain JSON-RPC router and load balancer developed in Go by [Optimism](https://www.optimism.io/). It is capable of load balancing, automatic failover, intelligent request routing and very basic caching.


## [Technical Requirements](https://wiki.polygon.technology/docs/develop/network-details/technical-requirements)

### Hardware
| Component | Minimum size range | Other |
| --- | --- | --- |
| RAM | 16-32 GB | |
| CPU | 4-8 core | i.e. AWS t3.2xlarge |
| Storage | 2.5TB to 5TB SSD | make sure it is extendable |


---


## Resources
* [What is Polygon](https://wiki.polygon.technology/docs/home/polygon-basics/what-is-polygon)
* [Who is a Validator](https://wiki.polygon.technology/docs/maintain/polygon-basics/who-is-validator)
* [Polygon PoS Architecture](https://wiki.polygon.technology/docs/home/architecture/polygon-architecture)
* [The Architecture of Polygon](https://wiki.polygon.technology/docs/pos/polygon-architecture/)
* [Run a full node with Binaries](https://wiki.polygon.technology/docs/develop/network-details/full-node-binaries)
* [Run a full node with Docker](https://wiki.polygon.technology/docs/develop/network-details/full-node-docker/)
* [Run a full node with Ansible](https://wiki.polygon.technology/docs/develop/network-details/full-node-deployment)

#### [Heimdall](https://wiki.polygon.technology/docs/pos/heimdall/overview/)
* [GitHub Repo](https://github.com/maticnetwork/heimdall)

#### [Bor](https://wiki.polygon.technology/docs/pos/bor/overview/)
* [GitHub Repo](https://github.com/maticnetwork/bor)


