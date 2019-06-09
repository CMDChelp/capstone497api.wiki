ssh into the droplet machine

`service nginx stop`

`certbot renew`

`service nginx start`

You should be ready to go. If the renewal fails for any reason, the logs should tell you what to do. The certificate can't be renewed while any server is listening on port 80, so that's why you need to take nginx down momentarily, but the whole renewal should only take like 2 minutes.