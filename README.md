# Kill Switch for Windows

Keep an individual Windows app from opening direct connections when its VPN drops.
One persistent Windows Firewall rule per executable. No background service, account,
external IP lookup or telemetry.

> [!WARNING]
> This is an experimental per-app control. It cannot guarantee anonymity or prevent
> all leaks. It restricts new outbound connections by local source address. It does
> not inspect packets, identify an encrypted tunnel or create a VPN.

## Quick start

Connect a VPN that creates a virtual network adapter. Close the app you want to
protect. Open PowerShell as Administrator in this folder and list adapter names.

```powershell
Get-NetAdapter | Select-Object Name, Status, HardwareInterface
```

Replace both examples below. Choose the VPN adapter, not a virtual machine switch.
Select the actual network-facing executable, not a shortcut or shell script.

```powershell
$app = 'C:\Apps\Example\Example.exe'
$vpn = 'My VPN'
.\Kill-Switch.ps1 -Program $app -Tunnel $vpn -Action Enable
```

Wait for the active-rule verification message before reopening the app.
No terminal needs to stay open. The rule remains after reboot and VPN disconnect.

| Task | Command |
| --- | --- |
| Preview | `.\Kill-Switch.ps1 -Program $app -Tunnel $vpn -Action Enable -WhatIf` |
| Check without changes | `.\Kill-Switch.ps1 -Program $app -Tunnel $vpn` |
| Refresh after an address change | `.\Kill-Switch.ps1 -Program $app -Tunnel $vpn -Action Enable` |
| Remove even when the VPN is offline | `.\Kill-Switch.ps1 -Program $app -Action Disable` |

If the program moves, remove the old rule using the old path and enable the new one.
To recover manually, open `wf.msc`, find the **App Kill Switch** group under Outbound
Rules, verify the program path and remove only the matching rule. Deleting these
scripts leaves persistent rules in place.

## How it works

The script reads preferred source addresses from the selected adapter, excludes
loopback and link-local addresses, and computes all other IPv4 and IPv6 ranges.
It asks Windows Firewall to block those ranges for one executable on all profiles,
ports and protocols. If the VPN provides only IPv4, the rule blocks all IPv6.
It adds no allow rules and does not change routes or global firewall defaults.
Check compares the active rule with the current addresses. It does not send traffic.

## Limits and verification

- Requires Windows Firewall and local rules enabled on all profiles. A browser
  proxy without a VPN adapter is insufficient. Never target the VPN service itself.
- New VPN addresses may leave the app offline until you refresh. An old pinned
  address reused on another interface could permit traffic outside the VPN.
- Existing connections, system DNS, local proxies, helper processes, VMs and other
  executables can follow different paths. LAN access for the target may also break.
- Restart the target after setup. Test with harmless traffic before relying on it.
  Disconnect your VPN in a controlled setting and confirm new connections fail.
  Reconnect and recheck. Keep sensitive apps closed during this test.
- Keep Windows Firewall enabled. Organization policies can override local rules.
  Avoid posting firewall exports or screenshots containing real addresses and paths.

Run `.\Tests.ps1` without administrator privileges for offline range tests.
The tests do not modify firewall rules. See the
[Windows Firewall rule reference](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule)
for details on local address ranges and program filters.

## License

[MIT](LICENSE)
