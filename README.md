# Nextcloud Docker with Self-Signed HTTPS

#### Prerequisites

- Docker and Docker Compose installed;
- Ports 80 and 443 open on the server (if external access is needed);
- Terminal access to the server.

#### Docker Container Structure

- **nextcloud** → Main Nextcloud container (HTTP internal);
- **nginx** → Reverse proxy container handling HTTPS with self-signed certificate;
- **mariadb** → Optional database container.

---

## Configuration

Setup Folder and Files

 1. Create a folder for your Nextcloud Docker setup:
 ```sh
 mkdir -p ~/nextcloud_docker
 cd ~/nextcloud_docker
 ```
 2. Place the following files in this folder:
    - docker-compose.yml → your docker-compose configuration;
    - nginx.conf → your Nginx configuration;
    - in `docker-compose.yml` change `MYSQL_ROOT_PASSWORD` and `MYSQL_PASSWORD`.

_All subsequent commands should be run from this folder_.

#### Generate a Self-Signed Certificate

In the same folder with docker-compose run:

```sh
mkdir -p ./certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout ./certs/nextcloud.key \
  -out ./certs/nextcloud.crt \
  -subj "/C=IT/ST=Italy/L=Home/O=SelfSigned/CN=nextcloud.local"
chmod 644 ./certs/nextcloud.key ./certs/nextcloud.crt
```

- Run as root if necessary;
- Certificate is valid for 1 year;
- Nginx will use these files to serve HTTPS.

#### Locate Nextcloud Data Path on Host

Find where is stored nextcloud volume:

```sh
docker inspect nextcloud | grep Source
# Example output: "/var/lib/docker/volumes/nextcloud_docker_nextcloud_data/_data"
```

```sh
cd /var/lib/docker/volumes/nextcloud_docker_nextcloud_data/_data
```

#### Configure Nextcloud

In `./config/config.php` in the first external array add:

```php
  'overwriteprotocol' => 'https',
  'trusted_proxies' => ['127.0.0.1'],
```

If you want add other trusted address:

```php
  'trusted_domains' => 
  array (
    0 => 'ip_locale',
    1 => 'other_ip',
    ...
  ),
```

- **overwriteprotocol** → forces HTTPS links;
- **trusted_proxies** → required if using a reverse proxy;
- **trusted_domains** → allowed domains/IPs to access Nextcloud:
  - You can add domains such as [No-IP](https://www.noip.com) by configuring your machine’s IP on the No-IP website and then adding that domain to the list. (Yeah this is free).

#### Start the Containers

Start:

```sh
docker-compose up -d
```

or restart:

```sh
docker restart nextcloud
```

- Access Nextcloud at: https://< your-server >;
- Browser will show a warning because the certificate is self-signed.

--- 

###  Important Notes

- Data is encrypted; security remains intact.
- Browser warnings are normal for self-signed certificates.
- For a valid certificate without warnings, use Let’s Encrypt or a recognized CA.
- Nginx is required for HTTPS; Nextcloud alone only serves HTTP internally.


