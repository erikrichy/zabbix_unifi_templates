# Cisco Meraki dashboard by HTTP (with categories)

Modified copies of the official Zabbix 7.0 Cisco Meraki templates, delivered as one complete file. One host with one API token discovers organizations and devices, and a single macro sorts devices into host groups.

Template file: `cisco_meraki.yaml`

## Templates in the file

| Template | Linked | Purpose |
|---|---|---|
| `Cisco Meraki dashboard by HTTP` | **manually, to one host** | Discovers organizations and devices |
| `Cisco Meraki organization by HTTP` | automatically | Administrators, licenses, networks, SAML roles, uplinks, VPN, HA, uplink usage |
| `Cisco Meraki device by HTTP` | automatically | Status, inventory, uplink loss and latency, MX utilization |

## Changes compared to the official templates

- New macro `{$MERAKI.CATEGORY.MAP}` creates host groups from device names
- Firewalls (Meraki product type `appliance`) are always added to `Cisco - Controllers/Firewalls`
- Discovered devices carry only `category` tags, one per group
- Template tags `class` and `target` removed
- Static device group is `Cisco - Devices`
- Organization discovery rule is named `Cisco Meraki discovery`; its host is named `Cisco Meraki Cloud Data` (the organization name is appended when there is more than one organization) and is placed in the group `Cisco Meraki` instead of a cloud region group

The original items, item prototypes and triggers are unchanged. The following were added.

## Added monitoring

| What | Where | Triggers |
|---|---|---|
| MX utilization (`perfScore`) | security appliance hosts | above `{$MERAKI.PERF.UTIL.MAX.WARN}` (80 %) for 15 minutes |
| Warm spare (HA): active unit, primary and spare state | organization host, one set per HA network | traffic on spare, both active, none active, spare not ready |
| WAN uplink data sent and received, average rate | organization host, per network and uplink | none |

| Macro | Default | Meaning |
|---|---|---|
| `{$MERAKI.PERF.INTERVAL}` | `5m` | utilization update interval |
| `{$MERAKI.PERF.UTIL.MAX.WARN}` | `80` | utilization warning threshold, % |
| `{$MERAKI.UPLINK.USAGE.INTERVAL}` | `600` | uplink usage interval and time window, seconds |

Notes:

- The HA state is derived from uplink statuses: the spare is expected to report `ready` while passive and `active` after a failover. A switchover shorter than the polling interval of the network data (3 minutes) can be missed.
- The API provides utilization for primary appliances only, so the item of a spare MX may stay without data or be reported as not supported.
- HA and uplink usage discovery follow `{$MERAKI.LLD.UPLINK.NETWORK.NAME.MATCHES}` / `NOT_MATCHES`.

## Requirements

- Zabbix 7.0 with outbound HTTPS to `api.meraki.com`
- Meraki Dashboard API key

## Installation

1. If the official Meraki templates are already imported, export them first as a backup, because this file updates them in place.
2. **Data collection > Templates > Import**, select `cisco_meraki.yaml`.
3. Create one host, link **only** `Cisco Meraki dashboard by HTTP` and set `{$MERAKI.TOKEN}` (*Secret text*).
4. Optionally set `{$MERAKI.CATEGORY.MAP}`.
5. Run **Execute now** on `Get data` (it otherwise runs once an hour).

## Categories (host groups)

```
{$MERAKI.CATEGORY.MAP} = Switch=SW;HQ=^HQ-;Network=.
```

- Format: `Group name=regex on device name`, rules separated by `;`
- Case-insensitive
- **Every matching rule adds a group**, up to 4 per device (the firewall group does not count)
- No match: group `Uncategorized`
- A category group must **not** already exist as a manually created group

Using the same name in the [UniFi Site Manager template](../unifi-network-sitemanager/) puts devices from both vendors into one group.

## Origin and license

Based on the official templates by Zabbix SIA. They remain under the license of Zabbix (AGPL-3.0 for Zabbix 7.0), **not** under the MIT license of this repository.
