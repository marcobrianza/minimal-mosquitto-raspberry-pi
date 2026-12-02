# Minimal Mosquitto on Raspberry Pi

A baseline MQTT broker tested on an original Raspberry Pi 1 with Raspberry Pi OS Lite 32-bit, a 16 GB SanDisk SD card, and Ethernet. The reference deployment passed a local publish/subscribe test, a simulated certificate renewal, and external MQTT and secure WebSocket tests.

| TCP port | Service |
|---|---|
| 1883 | Plain MQTT for legacy clients |
| 8883 | MQTT over TLS |
| 8084 | MQTT over secure WebSocket at `/mqtt` |
| 80 | Certbot standalone HTTP-01 validation |

This baseline allows anonymous MQTT on all three listeners. TLS encrypts traffic and authenticates the server. Application-specific users, passwords and topic ACLs are phase two. Use a trusted network for the anonymous baseline, and apply access controls before using it for private data or device commands. Keep SSH on the LAN.

## 1. Prepare and boot the Pi

[Download Raspberry Pi OS Lite 32-bit](https://downloads.raspberrypi.org/raspios_lite_armhf_latest). In Balena Etcher, select the compressed image and the correct SD card. Flashing erases the card.

For a headless first boot, reinsert the flashed card in the Mac. With Homebrew available, run this in Terminal while the card is mounted as `bootfs`. Use a unique password when prompted.

```sh
(
  set -e
  boot=/Volumes/bootfs
  test -f "$boot/config.txt" && test -f "$boot/cmdline.txt" || {
    echo "Raspberry Pi boot partition not found at $boot" >&2
    exit 1
  }
  openssl_bin="$(brew --prefix openssl)/bin/openssl"
  if [ ! -x "$openssl_bin" ]; then
    brew install openssl
    openssl_bin="$(brew --prefix openssl)/bin/openssl"
  fi
  hash="$("$openssl_bin" passwd -6)"
  test -n "$hash"
  printf 'mqtt-manager:%s\n' "$hash" > "$boot/userconf.txt"
  touch "$boot/ssh"
)
```

Eject the card, insert it into the Pi, connect Ethernet and power it on. Leave Ethernet on DHCP and reserve the Pi's address on the router. From the Mac, connect with `ssh mqtt-manager@raspberrypi.local` or use the reserved IP. If macOS forwards an unsupported `LC_CTYPE=UTF-8`, disable **Set locale environment variables on startup** under **Terminal → Settings → Profiles → Advanced** and open a new window.

On the Pi:

```sh
sudo raspi-config nonint do_hostname mqtt && sudo reboot
```

Reconnect as `mqtt-manager@mqtt.local` or use the reserved IP. Run the remaining setup commands on the Pi.

## 2. Install and test Mosquitto

```sh
sudo apt update && sudo apt install -y mosquitto mosquitto-clients certbot unattended-upgrades

sudo tee /etc/mosquitto/conf.d/10-mqtt.conf >/dev/null <<'EOF'
allow_anonymous true

listener 1883
protocol mqtt
EOF

sudo systemctl enable mosquitto &&
sudo systemctl restart mosquitto &&
systemctl is-active mosquitto
```

Keep the public MQTT forwards closed while setting up. Expect `active`, then run:

```sh
(
  set -e
  topic="setup/smoke-test/$(cat /proc/sys/kernel/random/uuid)"
  trap 'mosquitto_pub -h 127.0.0.1 -t "$topic" -r -n' EXIT
  mosquitto_pub -h 127.0.0.1 -t "$topic" -r -m "broker ok"
  mosquitto_sub -h 127.0.0.1 -t "$topic" -C 1 -W 5
)
```

Expect `broker ok`.

## 3. Issue the certificate and enable TLS

Replace `mqtt.example.com` everywhere below with your public DNS name. Point its DNS record at your public connection and forward WAN TCP 80 to the Pi. If an AAAA record exists, make sure TCP 80 also reaches the Pi over IPv6. Certbot standalone needs port 80 free on the Pi during validation and renewal.

```sh
sudo certbot certonly --standalone --cert-name mqtt.example.com -d mqtt.example.com
```

After successful issuance, install the deployment hook:

```sh
sudo install -d -m 0755 /etc/letsencrypt/renewal-hooks/deploy

sudo tee /etc/letsencrypt/renewal-hooks/deploy/50-mosquitto >/dev/null <<'EOF'
#!/bin/sh
set -eu
case "${RENEWED_LINEAGE:-}" in
  /etc/letsencrypt/live/mqtt.example.com) ;;
  *) exit 0 ;;
esac
install -d -o root -g mosquitto -m 0750 /etc/mosquitto/certs
install -o root -g mosquitto -m 0640 "$RENEWED_LINEAGE/fullchain.pem" /etc/mosquitto/certs/fullchain.pem
install -o root -g mosquitto -m 0640 "$RENEWED_LINEAGE/privkey.pem" /etc/mosquitto/certs/privkey.pem
systemctl restart mosquitto
EOF

sudo chmod 0755 /etc/letsencrypt/renewal-hooks/deploy/50-mosquitto
sudo env RENEWED_LINEAGE=/etc/letsencrypt/live/mqtt.example.com \
  /etc/letsencrypt/renewal-hooks/deploy/50-mosquitto
```

After the hook succeeds, add the TLS listeners:

```sh
sudo tee /etc/mosquitto/conf.d/20-mqtt-tls.conf >/dev/null <<'EOF'
listener 8883
protocol mqtt
certfile /etc/mosquitto/certs/fullchain.pem
keyfile /etc/mosquitto/certs/privkey.pem

listener 8084
protocol websockets
certfile /etc/mosquitto/certs/fullchain.pem
keyfile /etc/mosquitto/certs/privkey.pem
EOF

sudo systemctl restart mosquitto &&
systemctl is-active mosquitto &&
sudo ss -ltnp '( sport = :1883 or sport = :8883 or sport = :8084 )'
```

## 4. Verify renewal and external access

```sh
sudo systemctl enable --now certbot.timer
sudo certbot renew --cert-name mqtt.example.com --dry-run --run-deploy-hooks
```

The hook restarts Mosquitto, so clients briefly reconnect. Keep the WAN TCP 80 forward in place for future HTTP-01 renewals. For Internet access, forward WAN TCP 8883 and 8084 to the same ports on the Pi’s reserved LAN IP. Forward TCP 1883 only if a legacy client needs it from outside the LAN. Keep TCP 22 on the LAN. Apply access controls before exposing private data or device commands. From a separate network, use an MQTT client to publish and subscribe on TCP 8883 and repeat via `wss://mqtt.example.com:8084/mqtt`. Test TCP 1883 externally only if your deployment explicitly needs the legacy listener there.

## 5. Enable automatic updates

```sh
sudo dpkg-reconfigure -plow unattended-upgrades
sudo systemctl enable --now apt-daily.timer apt-daily-upgrade.timer
sudo unattended-upgrade --dry-run --verbose
```

Select **Yes** and review **Allowed origins**. Verify that Debian security updates are included and check whether Raspberry Pi's package origin is covered. Apply updates manually for sources outside those rules. For troubleshooting, use `systemctl status mosquitto` and check `/var/log/mosquitto/mosquitto.log` if enabled by your package configuration.

## Phase two

Add separate credentials and topic ACLs for each application. Define which topics each client can publish to and subscribe to, then test both permitted and denied operations. If a legacy client needs anonymous MQTT, scope that listener to the required topics and networks. Keep private keys, passwords and deployment logs out of the repository.

[Raspberry Pi headless setup](https://www.raspberrypi.com/documentation/computers/getting-started.html) · [Mosquitto configuration](https://mosquitto.org/man/mosquitto-conf-5.html) · [Certbot documentation](https://eff-certbot.readthedocs.io/en/stable/using.html)
