# Configuration

This guide covers creating and editing NetworkManager WireGuard profiles in
Decky and choosing how they start. For status explanations and failure
diagnosis, see [Troubleshooting](troubleshooting.md).

- [Requirements and profile scope](#requirements-and-profile-scope)
- [Startup options](#startup-options)
- [Add or edit a profile](#add-or-edit-a-profile)
- [Saving, reloading, and conflicts](#saving-reloading-and-conflicts)
- [Import a `.conf` file](#import-a-conf-file)
- [Validation reference](#validation-reference)
- [Advanced properties](#advanced-properties)

## Requirements and profile scope

The plugin lists native NetworkManager WireGuard profiles, including
disconnected profiles. Saved `wg-quick` configurations are not listed, and
tunnels started with `wg-quick` are not supported: a running one can appear as
an incomplete, NetworkManager-generated connection and interfere with the
plugin. See
[Tunnels started with wg-quick](troubleshooting.md#tunnels-started-with-wg-quick).
The plugin supports NetworkManager 1.44 or newer with matching `nmcli` and
`libnm`. Older versions are unsupported. Smart connect's internet check also
uses systemd's `busctl`.
Peer status and probing require `wg` from `wireguard-tools`.

The plugin does not support connections that require interactive password
prompts. Keys must be saved in the NetworkManager profile. The backend runs with
root privileges to manage profiles; install only trusted plugin builds.

## Startup options

Each connection has two mutually exclusive startup modes. Neither is required;
with both off, the profile connects only when you select **Connect**.

- **Smart connect** (recommended) disables NetworkManager autoconnect and lets
  the plugin start the profile once boot has finished, Steam has logged in, and
  the Deck has internet on a non-VPN connection.
- **Connect during boot** enables NetworkManager's `connection.autoconnect`, so
  the tunnel starts as early as NetworkManager can bring it up.

Changing a mode does not immediately connect or disconnect the profile.

### Why Smart connect waits

A WireGuard profile that autoconnects at boot without being able to reach its
server can stall SteamOS on the boot logo for minutes and leave Steam stuck on
**Logging in...**, as reported in
[ValveSoftware/SteamOS#2373](https://github.com/ValveSoftware/SteamOS/issues/2373).
In the plugin author's testing, Steam tried to log in through a tunnel that had
no internet access and hung until the tunnel went down. Once the Deck has
working internet and Steam has logged in, starting the tunnel did not cause
these problems. Smart connect's two waits target exactly those conditions.

### Wait options

With **Show advanced settings** enabled in **Settings**, Smart connect exposes
two independent wait options. Both are on by default, including for profiles
configured before the options existed, and keeping both on is recommended.

- **Wait for Steam login** requires Steam's login services to be ready and
  includes a completed Offline Mode login. This prevents Steam from trying to
  log in through the tunnel.
- **Wait for internet** requires NetworkManager to report `full` connectivity
  on a connected Wi-Fi, Ethernet, Bluetooth, or mobile-data device. The
  NetworkManager connectivity check must be configured and enabled; VPN
  connectivity, Wi-Fi association alone, captive portals, and limited
  connectivity do not qualify. Turn this off for private or offline-only VPNs
  that never need internet access.

The options are saved per profile and retained when Smart connect or the
advanced settings display is turned off. They do not affect NetworkManager
boot autoconnect or manual Connect actions.

### Enable the connectivity check

In Desktop Mode, open Konsole and check NetworkManager's settings:

```sh
nm=org.freedesktop.NetworkManager
nm_path=/org/freedesktop/NetworkManager
busctl --system get-property "$nm" "$nm_path" "$nm" ConnectivityCheckAvailable ConnectivityCheckEnabled
```

The first line tells you whether a check is available; the second tells you
whether it is enabled. If both say `b true`, skip straight to verification.

1. **If the first line says `b false`:** Run
   `sudoedit /etc/NetworkManager/conf.d/90-connectivity.conf` and add the
   settings below. This example makes NetworkManager periodically contact
   Arch Linux's check server. Use your network administrator's check URL and
   expected response instead if provided.

   ```ini
   [connectivity]
   uri=https://ping.archlinux.org/nm-check.txt
   response=NetworkManager is online
   interval=300
   ```

   Save the file, then run `sudo nmcli general reload conf` and repeat the
   `busctl` check.
2. **If the second line says `b false`:** In the same Konsole session, run
   `sudo busctl --system set-property "$nm" "$nm_path" "$nm" ConnectivityCheckEnabled b true`.
   Repeat the check; both lines should now say `b true`.

To verify, run `nmcli networking connectivity check`, then
`nmcli -f TYPE,STATE,IP4-CONNECTIVITY,IP6-CONNECTIVITY device status`. Smart
connect needs `full` on a connected non-VPN device such as Wi-Fi or Ethernet.
If you see `portal`, sign in to the network's portal and check again.

### Traffic before and outside the tunnel

Smart connect is not a kill switch, and no combination of startup modes or wait
options makes the plugin one. While Smart connect waits, and whenever a tunnel
is down, traffic uses the non-VPN connection. Which traffic uses a connected
tunnel depends on the profile's own routes and DNS. If you require that all
traffic always goes through the VPN, this plugin cannot guarantee it.

### Smart connect behavior

The plugin attempts Smart connect once per profile per boot; profiles already
connected or connecting are left alone. When a requirement is unmet, the
management page shows what Smart connect is waiting for and checks again every
five seconds. Activation or readiness-check errors are shown in the panel
without automatic retries. A manual Connect or Disconnect cancels that
profile's pending automatic activation for the current boot. If an external
NetworkManager edit re-enables autoconnect for a Smart connect profile, the
plugin skips it and reports the conflict.

For the boot lifecycle, Steam heartbeat, and exact readiness checks, see
[How it works](how-it-works.md#smart-connect-lifecycle).

## Add or edit a profile

Select **Add connection** to open the editor for a new profile, or **Edit
configuration** on a connection to edit it. A new profile receives a generated NetworkManager interface name, starts
disconnected, and has automatic startup disabled. Its display name can contain
spaces and Unicode.

The editor has **Interface** fields for the private key, addresses, and DNS,
followed by editable **Peer** sections. A peer needs a unique public key; peers,
addresses, DNS, Allowed IPs, endpoints, preshared keys, and keepalive are
otherwise optional. A normal client still needs suitable tunnel addresses,
Allowed IPs, and an endpoint to initiate traffic. A profile without peers cannot
exchange peer traffic, and a peer without Allowed IPs cannot carry IP traffic.
A listening peer can learn its endpoint from authenticated incoming packets.

Peer options not shown by the editor are preserved when an existing peer is
saved. Profile changes take effect the next time the tunnel connects; saving
does not itself connect or disconnect it. Leaving with unsaved edits asks for
confirmation.

## Saving, reloading, and conflicts

| Situation | What happens |
| --- | --- |
| Saving or reloading is in progress | Back is unavailable until it finishes. |
| The save succeeded but reloading failed | The editor keeps the draft visible. **Retry reload** reads the saved profile before you edit again; it does not repeat the write. |
| Another editor changed the profile | **Reload and keep my edits** combines changes to different fields. **Discard edits and reload** asks for confirmation first. |
| Both copies changed the same field differently (including the peer list) | The draft is kept and nothing is written. |
| You edited a key whose storage policy another editor changed | Treated as a conflict. Use NetworkManager's editor for agent-owned or non-saved keys; Decky will not convert them to disk-stored keys. |
| You edited addresses and the IP method changed externally | Treated as a conflict if saving would overwrite that method. |
| A peer is already saved with equivalent settings | Not a conflict, even if Allowed IPs or keepalive were normalized. |
| A save timed out | Check the profile in the connection list before retrying; the complete change may already be on disk. Retrying the same new draft reuses its UUID instead of creating a second profile. |
| The existing profile cannot be verified as an exact match | **Open existing profile** lets you inspect it after confirming that you want to discard the draft. |

## Import a `.conf` file

Select **Import .conf file** in the editor. Import only fills the draft; select
**Save** to create or update the NetworkManager profile. If the name is blank,
the filename (without `.conf`) becomes the name.

Import replaces the private key, addresses, DNS, and entire peer list. Values
omitted from the file are cleared in those fields, including preshared keys.
The profile name and omitted advanced settings (including MTU, listen port,
firewall mark, and other NetworkManager properties) are retained. Fields present
in the file override the draft.

The importer accepts `[Interface]` `PrivateKey`, `Address`, `DNS`, `MTU`,
`ListenPort`, and `FwMark`, as well as the standard `[Peer]` fields `PublicKey`,
`PresharedKey`, `AllowedIPs`, `Endpoint`, and `PersistentKeepalive`. It rejects
unsupported directives such as `Table` and `PostUp`, malformed input, and
duplicate single-value fields without changing the draft. Files must be regular
UTF-8 `.conf` files no larger than 1 MiB and readable by the Decky desktop
user. Import uses `/usr/bin/python3` as that user, not root.

You can also import in NetworkManager's Desktop Mode editor or with:

```sh
nmcli connection import type wireguard file /absolute/path/to/wg0.conf
```

Desktop Mode imports may enable NetworkManager autoconnect. Review their startup
settings before rebooting. Keep configuration files and private keys out of
this repository.

## Validation reference

The editor validates the full draft, including unchanged and imported fields,
before saving. Errors identify the affected field without echoing private or
preshared keys.

| Field | Accepted values |
| --- | --- |
| Private, public, and preshared keys | Canonical base64 for exactly 32 bytes (44 characters ending in `=`). Private keys and each peer's public key are required; preshared keys are optional. |
| Addresses | IPv4 or IPv6 with an optional CIDR prefix (`0-32` or `0-128`). Bare addresses use `/32` or `/128`. Zone IDs such as `%eth0` are rejected. |
| Allowed IPs | IPv4/IPv6 addresses or networks, including `0.0.0.0/0` and `::/0`. Host bits are normalized to the network; zone IDs are rejected. |
| Endpoint | `hostname:port`, `IPv4:port`, or `[IPv6]:port`; decimal port from `1` to `65535`. |
| Listen port | Decimal integer from `0` to `65535`; empty or `0` selects one automatically. |
| Persistent keepalive | Decimal integer from `0` to `65535` seconds; empty, `0`, or `off` disables it. |
| MTU | Unsigned 32-bit decimal integer (`0-4294967295`); empty or `0` uses the default. Kernel and IP version affect usable values. |
| DNS | IPv4/IPv6 server IPs and search domains. `~domain` is a routing domain and `~.` routes all DNS. Existing `dns-data` profiles also support `IP#TLS-server-name`. |
| Firewall mark | Unsigned 32-bit decimal or `0x` hexadecimal; empty, `0`, or `off` disables it. |
| Interface name | 1-15 UTF-8 bytes; not `.` or `..`; no whitespace, `/`, `:`, or NUL. |

Separate lists with commas or whitespace. The plugin generates an interface
name for new profiles. It validates existing interface names and selected
NetworkManager IP settings before applying advanced edits.

## Advanced properties

For native WireGuard, IPv4 methods are limited to `manual` or `disabled`; IPv6
also permits `ignore` and `link-local`. `manual` requires at least one address
of that family. Methods without static addressing cannot be combined with
static addresses or DNS/search domains. DHCP/`auto` and `shared` are not
supported. Existing DNS search and routing domains stay with their IPv4 or
IPv6 family. New domains, or domains whose only family was disabled, go to
IPv4 if it has a tunnel address, otherwise IPv6. UUID, connection type, and
`connection.autoconnect` are managed outside the raw advanced-property editor; use the startup controls for
autoconnect. **Add property** accepts only the following full property names;
other stored settings are left alone. Use NetworkManager's editor for unlisted
properties. Do not enter credentials in these fields.

| Setting | Editable properties |
| --- | --- |
| `connection` | `interface-name`, `zone`, `metered`, `autoconnect-priority` |
| `wireguard` | `fwmark`, `peer-routes`, `ip4-auto-default-route`, `ip6-auto-default-route` |
| `ipv4` and `ipv6` | `method`, `gateway`, `routes`, `routing-rules`, `route-table`, `route-metric`, `never-default`, `dns-priority`, `dns-options`, `ignore-auto-dns`, `ignore-auto-routes`, `may-fail` |
| `ipv6` only | `addr-gen-mode`, `ip6-privacy` |

For example, use `ipv4.dns-priority`. NetworkManager validates the completed
profile, so related changes such as clearing the last address and its gateway
can be saved together. A gateway cannot be combined with `never-default=yes`
for the same IP family. If an edit would implicitly change another routing
property, the editor rejects it; change both properties explicitly instead.
NetworkManager discards `may-fail=no` when the IP method is `disabled` or
`ignore`, so the editor rejects that combination.

These are local compatibility checks, not a connectivity test. They cannot
verify that the remote peer has matching keys, accepts the chosen addresses, or
is reachable.

## References

- [WireGuard configuration format (`wg(8)`)](https://git.zx2c4.com/wireguard-tools/about/src/man/wg.8)
- [NetworkManager WireGuard settings](https://www.networkmanager.dev/docs/api/latest/settings-wireguard.html)
- [NetworkManager IPv4 settings](https://www.networkmanager.dev/docs/api/latest/settings-ipv4.html)
- [NetworkManager WireGuard verifier](https://github.com/NetworkManager/NetworkManager/blob/main/src/libnm-core-impl/nm-setting-wireguard.c)
