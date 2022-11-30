Show currently running services
* `systemctl --type=service`

Run previous command as `sudo`
* `sudo !!`

Create JSON Web Token (JWT)
* `sudo openssl rand -hex 32 | sudo tee /var/lib/jwtsecretgnosis/jwtgnosis.hex > /dev/null`

Download Lighthouse 3.3.0
* `curl -LO https://github.com/sigp/lighthouse/releases/download/v3.3.0/lighthouse-v3.3.0-x86_64-unknown-linux-gnu.tar.gz`