# Basics

## 1. Setup Time

```sh
dpkg-reconfigure tzdata # select Etc/UTC
service rsyslog restart
service cron restart
service ssh restart
service ntp restart
```

## 2. Update Out-of-date Packages

```sh
apt-get update
apt-get upgrade -y
```

## 3. Install Firewall

```sh
apt-get install -y ufw
ufw allow OpenSSH
ufw enable
```

## 4. Setup Unattended Upgrades

```sh
apt-get install -y unattended-upgrades
```

Edit `/etc/apt/apt.conf.d/50unattended-upgrades`:

```
// Automatically upgrade packages from these (origin:archive) pairs
Unattended-Upgrade::Allowed-Origins {
        "${distro_id}:${distro_codename}-security";
        "${distro_id}:${distro_codename}-updates";
//      "${distro_id}:${distro_codename}-proposed";
//      "${distro_id}:${distro_codename}-backports";
};
```

Edit `/etc/apt/apt.conf.d/10periodic`:

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Download-Upgradeable-Packages "1";
APT::Periodic::AutocleanInterval "7";
APT::Periodic::Unattended-Upgrade "1";
```

For more information, see <https://help.ubuntu.com/12.04/serverguide/automatic-updates.html>.


## 5. Setup Automatic Apt Cache Cleaning

```sh
cat <<-EOF > /etc/cron.daily/apt-clean
#!/bin/sh
apt-get clean
EOF
chmod a+x /etc/cron.daily/apt-clean
```

## 6. Install Apache

Install the package:

```sh
apt-get install -y apache2
```

Enable it on the firewall:

```
ufw allow Apache Full
```

## 7. Install Postfix

```sh
apt-get install -y postfix mailutils
```

When prompted, select `Internet Site` and use `vps.suttacentral.net` as the hostname.

## 8. Install MySQL

Install the packages:

```sh
apt-get install -y mysql-server mysql-client
```

Set a password for root. Put the password into `/root/mysql-root-password`:

```sh
touch /root/mysql-root-password
chmod 600 /root/mysql-root-password
echo '...' > /root/mysql-root-password
```
