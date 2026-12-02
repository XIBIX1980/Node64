# Node64 für Unraid

[English version below](#english)

Community-Template für [Node64](https://node64.de), den Homelab-Container von ipv64.net. Es nutzt das offizielle Image `ghcr.io/ipv64net/node64:latest`.
Dies ist kein offizielles Template von ipv64.net.

## Installation

Die Installation läuft über **Community Applications** (Tab **Apps**).

1. Freie IP-Adresse im LAN wählen, außerhalb des DHCP-Bereichs deines Routers.
2. In Unraid den Tab **Apps** öffnen und nach **node64** suchen.
3. Bei node64 auf **Install** klicken.
4. Bei **Fixed IP address** die Adresse aus Schritt 1 eintragen und **Apply** klicken.
5. `https://<Container-IP>:8080` öffnen, das selbstsignierte Zertifikat bestätigen und das Admin-Konto anlegen. Es gibt kein Standardpasswort.

Soll der Unraid-Server selbst Node64 erreichen (z. B. als DNS-Server), schalte unter **Settings → Docker** die Option *Host access to custom networks* ein.

## Netzwerk

| Modus | Geeignet für | Hinweis |
|---|---|---|
| **br0** (Standard) | alle Module | Eigene LAN-IP, keine Portfreigaben, kein Konflikt mit der Unraid-WebGUI. Ohne br0 das passende Netz wählen, z. B. bond0 oder eth0. |
| **bridge** | Healthchecks, DynDNS | Für weitere Module Ports selbst ergänzen, siehe unten. |
| **host** | nicht empfohlen | 80/443 sind meist durch die Unraid-WebGUI belegt. `--sysctl` muss entfernt und durch `--cap-add=NET_RAW` ersetzt werden. |

Ports für bridge über *Add another Path, Port, Variable…*:

| Container-Port | Modul |
|---|---|
| 53/tcp, 53/udp | DNS64 |
| 853/tcp, 853/udp | DNS64 mit DoT/DoQ |
| 80/tcp, 443/tcp, 443/udp | PROXY64, DoH, Let's Encrypt |

## Extra Parameters

| Parameter | Zweck |
|---|---|
| `--user 0:0` | Node64 übergibt `/data` beim Start an `NODE64_UID`/`NODE64_GID` (99/100) und legt root danach ab |
| `--read-only --tmpfs /tmp` | Schreibgeschütztes Dateisystem, nur `/data` ist beschreibbar |
| `--sysctl net.ipv4.ping_group_range="0 65535"` | Ping-Checks ohne root |
| `--restart unless-stopped` | Node64 beendet sich nach einer Wiederherstellung selbst und muss neu starten |

## Docker-Socket (optional)

Für Docker-Labels und den lokalen Docker-Host in Monitor64 braucht Node64 Zugriff auf die Docker-API. **Wer den Socket hat, kann den Server steuern, auch bei „Read Only“.** Deshalb ist er nicht im Template.

- Pfad ergänzen: `/var/run/docker.sock` → `/var/run/docker.sock`, *Read Only*
- Extra Parameters ergänzen: `--group-add <GID>`; die GID liefert `stat -c %g /var/run/docker.sock`

Sicherer ist ein docker-socket-proxy, den du als Variable `NODE64_DOCKER_HOST` einträgst (z. B. `tcp://<IP>:2375`).

## Backup

Sichere `/mnt/user/appdata/node64` vollständig. Ohne `secret.key` lassen sich gespeicherte Geheimnisse nicht mehr entschlüsseln.

## Hilfe

- Probleme mit dem Template: [Issues](https://github.com/XIBIX1980/Node64/issues)
- Fragen zu Node64: [Dokumentation](https://node64.de/docs/), [ipv64net/node64](https://github.com/ipv64net/node64)

---

## English

Community template for [Node64](https://node64.de), the homelab container by ipv64.net. It uses the official image `ghcr.io/ipv64net/node64:latest`. This is not an official ipv64.net template.

Install it through **Community Applications** (**Apps** tab).

1. Pick a free LAN address outside your router's DHCP range.
2. Open the **Apps** tab in Unraid and search for **node64**.
3. Click **Install** on node64.
4. Enter the address in **Fixed IP address** and click **Apply**.
5. Open `https://<container IP>:8080`, accept the self-signed certificate and create the admin account. There is no default password.

- **Network:** br0 is the default because the Unraid WebGUI usually occupies ports 80 and 443. Without br0, choose the matching network (e.g. bond0 or eth0). Bridge is fine for health checks and DynDNS; add the ports from the table above for other modules.
- **Host access:** enable *Host access to custom networks* in **Settings → Docker** if the Unraid server itself must reach Node64.
- **Permissions:** the container starts as root only to hand `/data` to 99:100, then drops root.
- **Docker socket:** not included on purpose, since it grants control over the server.
- **Backup:** save the whole appdata folder including `secret.key`.

## Lizenz / License

Template und Dokumentation / template and documentation: [MIT](LICENSE). Node64: Apache-2.0, © ipv64.net.
