# Cisco Meraki dashboard by HTTP (with device categories)

A modified copy of the official Zabbix 7.0 template **Cisco Meraki dashboard by HTTP**. Discovered devices can be grouped into host groups with a single macro.

Template file: `cisco_meraki.yaml`

## Changes compared to the official template

- New macro `{$MERAKI.CATEGORY.MAP}` creates host groups from device names
- Discovered devices get a `category` tag
- Static device group is `Cisco Meraki - Devices`
- Organization discovery rule is named `Cisco Meraki discovery`
- Organization host is named `Cisco Meraki <organization name>`

Items and triggers are unchanged.

## Requirements

- Zabbix 7.0 with outbound HTTPS to `api.meraki.com`
- Meraki Dashboard API key
- The stock templates `Cisco Meraki organization by HTTP` and `Cisco Meraki device by HTTP` (shipped with Zabbix) must already be imported

## Installation

1. Back up the official template (export it), because this file updates it in place.
2. **Data collection > Templates > Import**, select `cisco_meraki.yaml`.
3. Link the template to a host and set `{$MERAKI.TOKEN}` (*Secret text*).
4. Optionally set `{$MERAKI.CATEGORY.MAP}`.
5. Run **Execute now** on `Get data` (it otherwise runs once an hour).

## Device categories

```
{$MERAKI.CATEGORY.MAP} = Switch=SW;AP=AP
```

- Format: `Group name=regex on device name`, rules separated by `;`
- Case-insensitive, first match wins
- No match: group `Uncategorized`
- A category group must **not** already exist as a manually created group

Using the same category name as in the [UniFi Site Manager template](../unifi-network-sitemanager/) puts devices from both vendors into one group.

## Origin and license

Based on the official template by Zabbix SIA. It remains under the license of Zabbix (AGPL-3.0 for Zabbix 7.0), **not** under the MIT license of this repository.
