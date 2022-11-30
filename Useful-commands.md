Show currently running services
* `systemctl --type=service`

Run previous command as `sudo`
* `sudo !!`

Create JSON Web Token (JWT)
* `openssl rand -hex 32 | tr -d "\n" > "/tmp/jwtsecret"`
