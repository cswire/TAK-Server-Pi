# TAK-Server-Pi
how to install a TAK server on a Raspberry Pi
# Running a TAK Server on a Raspberry Pi

## What you need

- **Raspberry Pi 4 or 5 with 8 GB of RAM.** 4 GB technically works, but TAK Server is a Java app with a PostgreSQL database behind it, and it uses all the memory it can get.
- **A good SSD over USB 3.** SD cards are slow and wear out under database writes.
- **Ubuntu Server 22.04 LTS (64-bit)**, flashed with Raspberry Pi Imager.
- **The TAK Server `.deb` package** from [tak.gov](https://tak.gov). You'll need a free account to download it.

## 1. Prep the OS

Flash Ubuntu Server, enable SSH in the Imager settings, boot, and update:

```bash
sudo apt update && sudo apt full-upgrade -y
```

TAK Server opens a lot of connections, so raise the file limit:

```bash
echo -e "* soft nofile 32768\n* hard nofile 32768" | sudo tee -a /etc/security/limits.conf
```

## 2. Install the dependencies

TAK Server needs Java 17 and PostgreSQL with PostGIS. Add the official PostgreSQL repo to get a supported version:

```bash
sudo apt install -y openjdk-17-jdk curl ca-certificates
sudo install -d /usr/share/postgresql-common/pgdg
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc https://www.postgresql.org/media/keys/ACCC4CF8.asc
echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt jammy-pgdg main" | sudo tee /etc/apt/sources.list.d/pgdg.list
sudo apt update
sudo apt install -y postgresql-15 postgresql-15-postgis-3
```

Check the release notes for your TAK Server version: newer versions may want a newer PostgreSQL.

## 3. Install TAK Server

Copy the `.deb` to the Pi and install it:

```bash
sudo apt install -y ./takserver_*_all.deb
sudo systemctl daemon-reload
sudo systemctl enable takserver
```

The installer creates a `tak` user, puts everything under `/opt/tak`, and sets up the database.

## 4. Make your certificates

TAK uses client certificates rather than passwords. Switch to the `tak` user and edit the cert metadata (country, state, organization) first:

```bash
sudo su tak
cd /opt/tak/certs
nano cert-metadata.sh
```

Then create a root CA, a server cert and an admin client cert:

```bash
./makeRootCa.sh --ca-name my-tak-ca
./makeCert.sh server takserver
./makeCert.sh client admin
exit
```

Restart, then give the admin cert admin rights:

```bash
sudo systemctl restart takserver
sudo java -jar /opt/tak/utils/UserManager.jar certmod -A /opt/tak/certs/files/admin.pem
```

## 5. Log in

Copy `/opt/tak/certs/files/admin.p12` to your computer and import it into your browser (the default password is `atakatak`, so change it in `cert-metadata.sh` before you make certs you'll use for real). Then go to:

```
https://<pi-ip-address>:8443
```

You should see the TAK Server admin console. From there you can create users and groups and build connection packages for your devices.

## 6. Connect a device

Make a client cert for each user (`./makeCert.sh client alice`), bundle it with `truststore-root.p12` into a data package, and load that into ATAK. Point it at the Pi on port **8089** (TLS streaming). Once it connects, everyone on the server shares the same map.

## Tips

- **Give the Pi a static IP** or a DHCP reservation, so certs and connection packages stay valid.
- **Don't open it to the internet** unless you have to. For remote users, a VPN like WireGuard or Tailscale is much safer than port forwarding.
- **Expect a slow first start.** On a Pi, TAK Server can take a few minutes to come up. `sudo journalctl -u takserver -f` and the logs in `/opt/tak/logs` will tell you what's happening.
- **Want something lighter?** [FreeTAKServer](https://github.com/FreeTAKTeam/FreeTakServer) is an open-source Python alternative that's easier to install on a Pi, but it doesn't support everything the official server does.
