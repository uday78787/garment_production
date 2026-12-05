# Production deployment (Ubuntu VPS + HTTPS)

This guide publishes this Django project on a cloud virtual server using the
existing Docker Compose stack: Django/Gunicorn, PostgreSQL, and Nginx. Caddy
runs on the server as the public HTTPS endpoint and obtains/renews TLS
certificates automatically.

You do not need to own physical server hardware. You do need a rented cloud VM
and a domain name. The VM provider manages the hardware; you manage the
application and server software. VM and domain prices vary by provider and
region. A VM with Ubuntu 24.04 LTS, 2 vCPUs, 4 GB RAM, and at least 25 GB disk
is a reasonable starting point for this project. The database is included in
Compose, so you do not need to purchase a separate database service.

## 1. Create the cloud VM and domain

1. Create an Ubuntu 24.04 LTS VM with a **static public IPv4 address**. Save
   the VM's public IP address and SSH connection details.
2. Register a domain name, or use one you already own.
3. In the domain's DNS settings, add an `A` record for the hostname you will
   use (for example, `app.example.com`) pointing to the VM's public IP.
4. In the cloud provider's firewall/security-group settings, allow inbound
   TCP ports **22**, **80**, and **443**. Do not expose PostgreSQL port 5432
   or the app's internal ports publicly.
5. Connect to the VM over SSH. The following commands are for Ubuntu and run
   on the VM, not in Windows PowerShell.

Wait until the DNS record resolves to the VM before requesting HTTPS
certificates. You can check it from your computer with
`nslookup app.example.com`.

## 2. Install Docker Compose and Caddy

Update the VM and install Docker Engine from its official Ubuntu repository:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker compose version
```

Install Caddy's official Ubuntu package. Its system service listens on ports
80 and 443 and manages HTTPS certificates:

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl gnupg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
  | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
  | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo chmod o+r /usr/share/keyrings/caddy-stable-archive-keyring.gpg
sudo chmod o+r /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install -y caddy
sudo systemctl stop caddy
```

Stop Caddy until the application is running. The packaged default site may
otherwise occupy port 80 before the Compose stack starts.

If you use UFW on the VM, allow SSH and web traffic:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

Keep the cloud firewall rules from step 1 as well. This Compose configuration
binds its Nginx port to `127.0.0.1` by default, so it is only reachable by
Caddy on the same VM.

## 3. Download the project and create production secrets

Clone the repository into your home directory:

```bash
mkdir -p ~/apps
cd ~/apps
git clone https://github.com/uday78787/garment_production.git
cd garment_production
cp .env.example .env
```

Generate two different secrets. Run this command twice and use one output for
`DJANGO_SECRET_KEY` and the other for `POSTGRES_PASSWORD`:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(64))"
```

Edit the production environment file:

```bash
nano .env
```

Set at least these values, replacing the example hostname and generated
secrets:

```dotenv
DJANGO_SECRET_KEY=<first-generated-secret>
DEBUG=False
RESET_DEMO_DATA_ON_STARTUP=False
ALLOWED_HOSTS=app.example.com
NGINX_BIND_ADDRESS=127.0.0.1
TIME_ZONE=Asia/Kolkata

SECURE_SSL_REDIRECT=True
SESSION_COOKIE_SECURE=True
CSRF_COOKIE_SECURE=True
SECURE_HSTS_SECONDS=31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS=True
SECURE_HSTS_PRELOAD=True

POSTGRES_DB=garment_production
POSTGRES_USER=garment_user
POSTGRES_PASSWORD=<second-generated-secret>
```

Keep the generated PostgreSQL password URL-safe as in the command above:
Compose embeds it in `DATABASE_URL`. Set the SMTP variables in `.env` if you
want password-reset OTP emails to be delivered. Do not put `.env` in Git,
share it, or use the example placeholder values in a live deployment.

## 4. Start the application

Build and start all three Compose services:

```bash
sudo docker compose build
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail=100 web
```

On startup, the web container applies migrations, initializes the application
roles, and collects static files. Database, static files, and uploaded media
are stored in named Docker volumes. Do not enable
`RESET_DEMO_DATA_ON_STARTUP` for this production database: it is destructive
and requires `DEBUG=True`.

Create the first administrator:

```bash
sudo docker compose exec web python manage.py createsuperuser
```

Sign in to `/admin/` with that account and set its `UserProfile` role to
**Admin** before setting up factory data and users.

## 5. Configure HTTPS in Caddy

Replace `app.example.com` with the same hostname used in DNS and
`ALLOWED_HOSTS`, and replace `203.0.113.10` with the VM's public IPv4 address.
Edit Caddy's configuration:

```bash
sudo nano /etc/caddy/Caddyfile
```

Use this configuration:

```caddyfile
app.example.com {
    bind 203.0.113.10
    encode zstd gzip
    reverse_proxy 127.0.0.1:80
}
```

The explicit `bind` is important: Compose publishes Nginx on
`127.0.0.1:80`, so Caddy must listen on the VM's public IP instead of
competing for the same loopback address. This assumes the VM has that public
IP configured directly on a network interface.

Validate the configuration and start Caddy:

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl enable --now caddy
sudo systemctl status caddy --no-pager
```

Caddy will request and renew the TLS certificate when the DNS record points to
this VM and ports 80/443 are reachable from the internet. Caddy forwards the
HTTPS protocol information through Nginx to Django, as required by the
project's secure-proxy settings.

## 6. Verify the live deployment

Open `https://app.example.com` and sign in with the superuser. Confirm that
static assets load and that the browser shows a valid HTTPS certificate. Then
run Django's production checks:

```bash
cd ~/apps/garment_production
sudo docker compose exec web python manage.py check --deploy
```

Resolve any reported warnings before using the system with real production
data. In particular, keep `DEBUG=False`, use the real hostname in
`ALLOWED_HOSTS`, and verify that HTTP redirects to HTTPS.

## 7. Backups and updates

Create a database backup using the credentials configured in the database
container:

```bash
mkdir -p ~/backups
sudo docker compose exec -T db sh -c \
  'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' \
  > ~/backups/garment-db-$(date +%F).sql
```

Store backups somewhere other than this VM as well. Database dumps do **not**
include user-uploaded media; back up the `media_data` Docker volume separately
if uploaded images and documents must be retained. Find the volume name with
`sudo docker volume ls`, then replace the example volume name below if your
Compose project uses a different one:

```bash
sudo docker run --rm \
  -v garment_production_media_data:/data:ro \
  -v "$HOME/backups:/backup" \
  alpine tar -czf "/backup/garment-media-$(date +%F).tar.gz" -C /data .
```

Periodically test restoring backups. The included `docker/backup_db.sh` script
can also be used from the repository directory; it retains the latest 14
database dumps.

To deploy a later Git revision, first take a backup, then run:

```bash
cd ~/apps/garment_production
git pull
sudo docker compose up -d --build
sudo docker compose ps
sudo docker compose logs --tail=100 web
```

Migrations and static-file collection run as part of the web container startup.
Review logs after each update.

## Troubleshooting

- **Certificate not issued:** verify the DNS `A` record, cloud firewall, and
  VM firewall allow ports 80 and 443; check
  `sudo journalctl -u caddy --no-pager -n 100`.
- **Bad Request (400):** confirm the browser hostname is included in
  `ALLOWED_HOSTS` in `.env`, then run `sudo docker compose up -d`.
- **Redirect loop or CSRF errors:** keep HTTPS enabled in Caddy, preserve the
  forwarded protocol headers, and verify `SECURE_SSL_REDIRECT=True` and
  `CSRF_COOKIE_SECURE=True`.
- **App does not start:** inspect `sudo docker compose ps` and
  `sudo docker compose logs --tail=200 web db nginx`.

## Official installation references

- [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Caddy installation](https://caddyserver.com/docs/install)
- [Caddy automatic HTTPS](https://caddyserver.com/docs/automatic-https)
