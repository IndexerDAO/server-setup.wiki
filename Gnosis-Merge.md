## Useful files/folders
Erigon Lighthouse Beacon Service file
* `/etc/systemd/system/lighthousebeacon.service`

All service files
* `/etc/systemd/system/ `

All binaries
* `/usr/local/bin`

All datafiles
* `/var/lib`

---
## Nethermind

[Nethermind 1.14.6](https://github.com/NethermindEth/nethermind/releases/tag/1.14.6)

Add `--TraceStore.Enabled true --TraceStore.BlocksToKeep 0 --TraceStore.TraceTypes Trace,Rewards` to `/etc/systemd/system/nethermind.service` 

```service
[Unit]
Description=Nethermind Execution Client (Gnosis)
After=network.target
Wants=network.target
[Service]
User=nethermind
Group=nethermind
Type=simple
Restart=always
LimitNOFILE=1000000
RestartSec=5
WorkingDirectory=/var/lib/nethermind
Environment="DOTNET_BUNDLE_EXTRACT_BASE_DIR=/var/lib/nethermind"
ExecStart=/usr/local/bin/nethermind/Nethermind.Runner \
  --config gnosis_archive_rpc \
  --datadir /var/lib/nethermind \
  --Metrics.Enabled true \
  --TraceStore.Enabled true \
  --TraceStore.BlocksToKeep 0 \
  --JsonRpc.Enabled true \
  --JsonRpc.Timeout 20000 \
  --TraceStore.TraceTypes Trace,Rewards \
  --Network.P2PPort 40403 \
  --Network.DiscoveryPort 40403
  --JsonRpc.EnginePort=9951 \
  --JsonRpc.EngineHost="127.0.0.1" \
  --JsonRpc.JwtSecretFile="/var/lib/jwtsecretgnosis/jwtgnosis.hex" \
[Install]
WantedBy=default.target
```

---

## Lighthouse

[Lighthouse v3.3](https://github.com/sigp/lighthouse/releases/tag/v3.3.0)

[Run Beacon Node: Lighthouse](https://docs.gnosischain.com/node/guide/beacon/lighthouse)

`/etc/systemd/system/lighthousegnosis.service`

``` service
[Unit]
Description=Lighthouse Consensus Client BN (Mainnet)
Wants=network-online.target
After=network-online.target
[Service]
User=lighthousegnosis
Group=lighthousegnosis
Type=simple
Restart=always
RestartSec=5
ExecStart=/usr/local/bin/lighthousegnosis bn \
  --datadir /var/lib/lighthousegnosis \
  --http \
  --http-address=0.0.0.0
  --enr-udp-port=9001 \
  --enr-tcp-port=9001 \
  --discovery-port=9001 \
  --execution-endpoint http://localhost:9951 \
  --checkpointSyncUrl https://checkpoint.gnosischain.com/ \
  --execution-jwt /var/lib/jwtsecretgnosis/jwtgnosis.hex \
  --network gnosis \
  --metrics
[Install]
WantedBy=multi-user.target
```



---

## Resources
* https://docs.nethermind.io/nethermind/nodes-and-the-merge/nethermind-changes
* https://docs.nethermind.io/nethermind/first-steps-with-nethermind/running-nethermind-post-merge
* https://github.com/kw1knode/nethermind_gnosis_bash/blob/main/xdai_start.sh
* https://thegraphfoundation.notion.site/Phase-1-5-Preparing-for-Gnosis-merge-and-The-Graph-s-decentralized-network-48f4f5d684ed4379abe2256579d93ae3
