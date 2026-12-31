# UniFi Network by Site Manager (with host discovery)

Zabbix 7.0 templates for monitoring **remote UniFi consoles** through the UniFi Site Manager Cloud Connector (`api.ui.com`). One host with one API key discovers every console and every device as separate Zabbix hosts. No VPN, port forwarding or local user is needed.

Template file: `unifi_network_sitemanager.yaml`. Tested with Zabbix 7.0.32.

## Templates in the file

| Template | Linked | Purpose |
|---|---|---|
| `UniFi Site Manager Discovery` | **manually, to one host** | Discovers consoles and devices |
| `UniFi Network Console by Site Manager` | automatically | Console state, summaries, SSIDs |
| `UniFi Network Device by Site Manager` | automatically | Device health and switch ports |

```
UniFi-SiteManager (manual host, holds the API key)
 |-> console hosts  -> group "Unifi - Controllers" + your categories
 |-> device hosts   -> group "Unifi - Devices" + your categories
```

All discovery runs on one host because Zabbix 7.0 does not support nested host prototypes.

## Requirements

- Zabbix 7.0 server or proxy with outbound HTTPS to `api.ui.com`
- Console firmware 5.0.3 or later with the UniFi Network application
- Site Manager API key from **unifi.ui.com > Settings > API Keys** (a local console API key does not work)
- At least read access to the consoles. Ownership is not required.

## Installation

1. **Data collection > Templates > Import**, select `unifi_network_sitemanager.yaml`.
2. Create one host, e.g. `UniFi-SiteManager`. No interface is required.
3. Link **only** `UniFi Site Manager Discovery`.
4. Set `{$UNIFI.API.KEY}` on the host (*Secret text*).
5. Run **Execute now** on `Site Manager inventory raw`.

Console IDs and Site IDs are discovered automatically.

## Macros on the discovery host

| Macro | Default | Description |
|---|---|---|
| `{$UNIFI.API.KEY}` | none | Site Manager API key, required |
| `{$UNIFI.CATEGORY.MAP}` | empty | Console and device categories, see below |
| `{$UNIFI.CONSOLE.MATCHES}` | `.*` | Regex of console names to include |
| `{$UNIFI.CONSOLE.NOT_MATCHES}` | `CHANGE_IF_NEEDED` | Regex of console names to exclude |
| `{$UNIFI.POLL.DISCOVERY}` | `5m` | Discovery interval |
| `{$UNIFI.SCRIPT.TIMEOUT}` | `90s` | Discovery script timeout |

Polling intervals and thresholds of the console and device templates (`{$UNIFI.POLL.*}`, `{$UNIFI.CPU.HIGH}`, `{$UNIFI.MEM.HIGH}`, `{$UNIFI.DATA.STALE}`) have defaults in those templates.

## Categories (host groups)

`{$UNIFI.CATEGORY.MAP}` applies to **consoles and devices**:

```
{$UNIFI.CATEGORY.MAP} = Switch=SW;HQ=^HQ-;Network=.
```

- Format: `Group name=regex on host name`, rules separated by `;`
- Case-insensitive
- **Every matching rule adds a group**, up to 4 per host
- `^` means start of name, `$` means end of name, `.` matches every host
- No match: group `Uncategorized`
- Do not use apostrophes in the macro
- A category group must **not** already exist as a manually created group, otherwise Zabbix does not link discovered hosts to it
- Using the same name in the [Cisco Meraki template](../cisco-meraki/) puts hosts from both vendors into one group

Zabbix lists such groups with the names of the discovery rules that created them; this is expected.

Discovered hosts also carry the tags `console`, `type` and `category` (first match); devices additionally `model`.

## What is monitored

- **Console:** online state, cloud state, application version, client (WiFi/wired), device and SSID counts, pending devices, SSID state and bands
- **Device:** online state, IP, model, firmware, CPU, memory, uptime, uplink RX/TX
- **Switch ports:** link state, speed, PoE state

Port down and port speed triggers are **disabled by default**.

## Limitations of read access

A read grant reaches only the official Integration API, so these are **not** available:

- clients per SSID
- port RX/TX, errors, discards and PoE watts
- custom port names and uplink role

If a console has several sites, devices are discovered from all of them, but the console summaries cover only the first site.

## Rate limit

The Cloud Connector allows 100 requests per minute per console. With default intervals each device costs about one request per minute, so a console handles roughly 95 devices. Increase the polling macros if you receive HTTP `429`.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `403 forbidden: host not found` | Console or Device template linked manually, without a valid Console ID |
| `401` | Wrong key type or invalid key |
| Console found, no devices | Console offline; check the `Discovery errors` item |
| Device missing | A Zabbix host with the same visible name already exists |

Lost hosts are never disabled immediately and are removed after 30 days.

## Security

The API key reaches every console your account has access to. It is inherited by discovered hosts. Store it only as a *Secret text* macro and never commit it.
