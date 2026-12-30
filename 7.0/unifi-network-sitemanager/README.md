# UniFi Network API by Site Manager (read-only)

Zabbix 7.0 template for monitoring **remote UniFi consoles** through the UniFi Site Manager Cloud Connector (`api.ui.com`). No VPN, port forwarding or local user is needed.

Template file: `unifi_network_sitemanager.yaml`
Template name in Zabbix: `UniFi Network API by Site Manager read-only`

Tested with Zabbix 7.0.32 and UniFi Network 11.1.65.

## Requirements

- Zabbix 7.0 server or proxy with outbound HTTPS to `api.ui.com`
- Console online, firmware 5.0.3 or later, with the UniFi Network application running
- Site Manager API key from **unifi.ui.com > Settings > API Keys** (a local console API key does not work with `api.ui.com`)
- At least read access to the console. Ownership is not required.

## Find your Console ID and Site ID

The commands work in `zsh` (macOS) and `bash`. They require `curl` and `jq`.

### 1. Load the API key

The key is not echoed and does not end up in shell history.

```bash
printf 'API key: '; read -rs KEY; echo
```

### 2. Console ID

```bash
curl -s -H "X-API-KEY: $KEY" https://api.ui.com/v1/hosts |
  jq -r '.data[] | [.reportedState.name, .id] | @tsv'
```

Output: console name and Console ID. Copy the whole ID, including any part after a colon.

### 3. Site ID

Replace `<consoleId>` with the value from step 2.

```bash
CONSOLE='<consoleId>'
curl -s -H "X-API-KEY: $KEY" \
  "https://api.ui.com/v1/connector/consoles/$CONSOLE/proxy/network/integration/v1/sites?limit=200" |
  jq -r '.data[] | [.name, .id] | @tsv'
```

Output: site name and Site ID (UUID).

### 4. Clean up

```bash
unset KEY CONSOLE
```

## Installation

1. **Data collection > Templates > Import**, select `unifi_network_sitemanager.yaml`.
2. Create one host per console (and per site, if a console has several). No interface is required.
3. Link the template and set the host macros:

| Macro | Value |
|---|---|
| `{$UNIFI.API.BASE}` | `https://api.ui.com/v1/connector/consoles/<consoleId>` |
| `{$UNIFI.API.KEY}` | Site Manager API key (*Secret text*) |
| `{$UNIFI.SITE.ID}` | Site ID from step 3 |

4. Run **Execute now** on the raw items, then check **Monitoring > Latest data**.

## Optional macros

| Macro | Default | Description |
|---|---|---|
| `{$UNIFI.API.TIMEOUT}` | `20s` | HTTP item timeout |
| `{$UNIFI.SCRIPT.TIMEOUT}` | `90s` | Script item timeout |
| `{$UNIFI.POLL.INFO}` | `5m` | Application info |
| `{$UNIFI.POLL.SITES}` | `30m` | Sites |
| `{$UNIFI.POLL.DEVICES}` | `2m` | Devices and pending devices |
| `{$UNIFI.POLL.CLIENTS}` | `2m` | Clients |
| `{$UNIFI.POLL.WIFI}` | `10m` | WiFi broadcasts |
| `{$UNIFI.POLL.DEVICE.STATS}` | `2m` | Per-device statistics |
| `{$UNIFI.POLL.PORTS}` | `5m` | Switch ports |
| `{$UNIFI.DATA.STALE}` | `10m` | No-data threshold (port data uses a fixed 15m) |
| `{$UNIFI.CPU.HIGH}` | `90` | CPU trigger threshold, % |
| `{$UNIFI.MEM.HIGH}` | `90` | Memory trigger threshold, % |

## What is monitored

- **Summary:** application version, device, client (WiFi/wired) and SSID counts, pending devices, AP, switch and Smart Power online/offline
- **Devices (LLD):** online state, IP, firmware, CPU, memory, uptime, uplink RX/TX
- **WiFi (LLD):** SSID enabled state and bands
- **Switch ports (LLD):** link state, speed, PoE state

## Triggers

- Info, device, client or port data not updated
- Pending devices awaiting adoption
- Device communication lost, high CPU, high memory
- SSID disabled
- Port down and port speed changed (**disabled by default**, enable per port)

## Limitations of read access

A read grant reaches only the official Integration API. The classic API returns `403`, so these are **not** available:

- clients per SSID
- port RX/TX, errors, discards and PoE watts
- custom port names (ports appear as `Port N`)

## Rate limit

The Cloud Connector allows 100 requests per minute per console. Approximate load with default intervals:

`requests/min = 2 + devices / 2 + (switches + 1) / 5`

Increase the polling macros for large sites or if you receive HTTP `429`.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `401` | Wrong key type or invalid key |
| `403` | No access to the console, or a private API path |
| `404` with body `OK` | Console offline, or Network application not running |
| `429` | Rate limit exceeded |

## Security

The API key reaches every console your account has access to, with your permissions. Store it only as a *Secret text* macro and never commit it to the repository.
