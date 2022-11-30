Tips from Vince:
* Make sure JWT secrets and ports don't clash

---
1. Create JSON Web Token (JWT)
* `openssl rand -hex 32 | tr -d "\n" > "/tmp/jwtsecret"`

Action items for Paka:
* Where do we put `--trace-db` part for nethermind? (we are configuring out of .cfg or .service file and not cli args)
Looks like we have trace enabled already


https://docs.nethermind.io/nethermind/first-steps-with-nethermind/running-nethermind-post-merge#jsonrpc-configuration-module

https://github.com/IndexerDAO/server-setup/blob/main/README.md