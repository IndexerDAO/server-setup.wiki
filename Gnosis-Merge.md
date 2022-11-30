Tips from Vince:
* Make sure JWT secrets and ports don't clash

---
1. Create JSON Web Token (JWT)
* `openssl rand -hex 32 | tr -d "\n" > "/tmp/jwtsecret"`

Action items for Paka:
* Where do we put `--trace-db` part for nethermind? (we are configuring out of .cfg or .service file and not cli args)

`--TraceStore.Enabled true --TraceStore.BlocksToKeep 0 --TraceStore.TraceTypes Trace,Rewards`



https://docs.nethermind.io/nethermind/first-steps-with-nethermind/running-nethermind-post-merge#jsonrpc-configuration-module

https://github.com/IndexerDAO/server-setup/blob/main/README.md

https://discord.com/channels/438038660412342282/1021729666156994640/1046413366824017952


You need to nuke the db and sync again from scratch
It doesn't retroactively build the trace db


