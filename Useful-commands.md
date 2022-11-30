Show currently running services
* `systemctl --type=service`

Run previous command as `sudo`
* `sudo !!`

Create JSON Web Token (JWT)
* `sudo openssl rand -hex 32 | sudo tee /var/lib/jwtsecretgnosis/jwtgnosis.hex > /dev/null`
