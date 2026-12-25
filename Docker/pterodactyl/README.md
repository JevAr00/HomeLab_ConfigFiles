# Important
1. If complete installation will be performed in the same node, use de all in one docker file
2. If panel and wings will be installed in different nodes, traefik configuration file won't work. Wings node will required to create its own SSL certificate to connect properly to the panel. Certbot documentation with cloudflare and autorenewal should be followed
3. It is recommended to use ubuntu as base OS for individual nodes or full installation

## Config file
config.yml file should be created/modified in the following route /etc/pelican/ (wings node), then, node required to be restarted. If installed in a separate node do not forget to change the SSL route, system default won't work due to folder restrictions

## Certbot autorenewal
1. Install the required dependencies
```bash
sudo apt update && sudo apt install certbot python3-certbot-dns-cloudflare -y
```

2. Create the file for certbot dns challenge 
```bash
mkdir -p ~/.secrets
cat <<EOF > ~/.secrets/cloudflare.ini
dns_cloudflare_api_token = TOKEN_HERE
EOF
chmod 600 ~/.secrets/cloudflare.ini
```

__NOTE__: For cloudflare token use DNS zone template ```Zone:DNS:Edit``` with your specific domain

3. Create the certs folder
```bash
sudo mkdir -p /etc/letsencrypt/
```

4. Create the script ```sync-certs.sh```
```bash
#!/usr/bin/env bash
set -euo pipefail

SOURCE="/etc/letsencrypt/live/yourdoamin.com"
DEST="/etc/letsencrypt/live/node.yourdoamin.com"

sudo install -d -m 755 "$DEST"
sudo cp -L "${SOURCE}/fullchain.pem" "${DEST}/fullchain.pem"
sudo cp -L "${SOURCE}/privkey.pem" "${DEST}/privkey.pem"

sudo chown root:root "${DEST}/fullchain.pem" "${DEST}/privkey.pem"
sudo chmod 644 "${DEST}/fullchain.pem"
sudo chmod 600 "${DEST}/privkey.pem"

docker restart pelican-wings
```

5. Make the script executable
```bash
sudo chmod +x ~/scripts/sync-certs.sh
```

6. Run the script
```bash
sudo certbot certonly --dns-cloudflare \
--dns-cloudflare-credentials ~/.secrets/cloudflare.ini \
-d "YOURDOMAIN.com" -d "*.YOURDOMAIN.com" \
--preferred-challenges dns \
--deploy-hook "/home/YOURUSER/scripts/sync-certs.sh"
```

__NOTE__: If wings is not running you will see an error in the console but certificate will be created and autorenewal will be set correctly
