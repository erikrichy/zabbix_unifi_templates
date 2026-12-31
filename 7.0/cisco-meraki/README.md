# Cisco Meraki dashboard by HTTP (with categories)

Modified copies of the official Zabbix 7.0 Cisco Meraki templates, delivered as one complete file. One host with one API token discovers organizations and devices, and a single macro sorts devices into host groups.

Template file: `cisco_meraki.yaml`

## Templates in the file

| Template | Linked | Purpose |
|---|---|---|
| `Cisco Meraki dashboard by HTTP` | **manually, to one host** | Discovers organizations and devices |
| `Cisco Meraki organization by HTTP` | automatically | Administrators, licenses, networks, SAML roles, uplinks, VPN |
| `Cisco Meraki device by HTTP` | automatically | Status, inventory, uplink loss and latency |

## Changes compared to the official templates

- New macro `{$MERAKI.CATEGORY.MAP}` creates host groups from device names
- Firewalls (Meraki product type `appliance`) are always added to `Cisco - Controllers/Firewalls`
- Discovered devices carry only `category` tags, one per group
- Template tags `class` and `target` removed
- Static device group is `Cisco - Devices`
- Organization discovery rule is named `Cisco Meraki discovery`; its host is named `Cisco Meraki Cloud Data` (the organization name is appended when there is more than one organization) and is placed in the group `Cisco Meraki` instead of a cloud region group

Items, item prototypes and triggers are unchanged.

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
