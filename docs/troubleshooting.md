# Troubleshooting

This guide explains the status indicators, Smart connect waits, and diagnostic
logs. For profile fields and startup settings, see
[Configuration](configuration.md).

## Start here

| Symptom | Go to |
| --- | --- |
| A profile is missing from the list or will not connect | [Profile missing or unable to connect](#profile-missing-or-unable-to-connect) |
| You also use `wg-quick`, or an unexpected connection named like `wg0` appears | [Tunnels started with wg-quick](#tunnels-started-with-wg-quick) |
| The Deck boots slowly or Steam is stuck on **Logging in...** | [Slow boot or Steam stuck logging in](#slow-boot-or-steam-stuck-logging-in) |
| Smart connect stays waiting or reports a failure | [Smart connect does not activate](#smart-connect-does-not-activate) |
| The status is red or yellow, or not what you expect | [Understand the status](#understand-the-status) and [No fresh peer response](#no-fresh-peer-response) |
| You removed the plugin or need to turn a tunnel off without it | [Removing the plugin or recovering a profile](#removing-the-plugin-or-recovering-a-profile) |
| You want to report a problem | [Diagnostic logging](#diagnostic-logging) |

## Understand the status

| Status | Meaning |
| --- | --- |
| Gray / **Disconnected** | The profile is not active. |
| Gray / **Status unavailable** | The profile refresh failed. The panel reports the error; connection actions remain disabled until a successful refresh. |
| Gray / **Peer status unavailable** | The profile is active, but peer status or probing failed. The panel reports the error; connection actions, including Disconnect, remain available. |
| Yellow / **Verifying peer** | The tunnel is active, but the plugin has not yet observed fresh peer evidence. |
| Green / **Peer verified** | A peer completed a new handshake or sent newly received authenticated traffic during this activation. This does not guarantee ongoing peer health, internet access, or that all traffic is routed through the VPN. |
| Red / **No peer response** | No fresh peer evidence was observed within 30 seconds. This is not proof that the tunnel is broken. A late response can change it to green. |

Missing `wg`, permission failures, probe setup/send failures, and unreadable
peer data produce **Peer status unavailable** with an error rather than a red
timeout. If a connection action times out, refresh its status before retrying;
NetworkManager may still complete the action.

## Profile missing or unable to connect

- The plugin lists profiles managed by NetworkManager with the native
  WireGuard type. Saved `wg-quick` configurations are not listed. Import the
  `.conf` file into the plugin editor or create/import the profile in
  NetworkManager. A *running* `wg-quick` tunnel may appear anyway; see
  [Tunnels started with wg-quick](#tunnels-started-with-wg-quick).
- A new profile is saved disconnected and does not connect until you select
  **Connect** or configure a startup mode.
- Check that the profile has the right keys, tunnel addresses, peer AllowedIPs,
  and endpoint for your VPN. These values are not universally required by
  WireGuard, so the editor does not require every field.
- Profile settings determine routing and DNS; the plugin does not change those
  policies. The plugin is not a kill switch, and no combination of its settings
  makes it one.
- Multiple tunnels can remain active. Their routes may overlap or conflict;
  connecting one does not disconnect another.

The local configuration checks validate syntax and NetworkManager compatibility,
not whether the server has matching settings or is reachable.

## Tunnels started with wg-quick

The plugin only supports WireGuard profiles saved in NetworkManager. Tunnels
started with `wg-quick up` or a `wg-quick@` systemd service are not supported
and can interfere with the plugin:

- **They can appear in the list.** NetworkManager creates a temporary
  connection for interfaces it did not set up, named after the interface (for
  example `wg0`). It records only the peers' public keys, fwmark, and listen
  port, not the private key, endpoints, or Allowed IPs, so the editor shows
  an incomplete configuration.
- **Changing it makes it permanent.** Setting a startup mode or saving the
  editor writes that temporary connection to disk as a regular NetworkManager
  profile. It lacks the `wg-quick` settings and uses the same interface name
  as the `wg-quick` tunnel, so the two can conflict, for example at the next
  boot.
- **Disconnect does not fully undo `wg-quick`.** NetworkManager does not delete
  interfaces it did not create, and it does not know about the routing rules
  and DNS changes that `wg-quick` added. Use `wg-quick down` for these tunnels.
- **Routing can override plugin tunnels.** A `wg-quick` tunnel whose Allowed IPs
  include `0.0.0.0/0` or `::/0` adds policy routing rules that send traffic
  into its own routing table. Traffic may then bypass a tunnel the plugin
  connected, and the plugin's status cannot show this.
- **Smart connect does not apply.** A `wg-quick@` service starts during boot
  regardless of the plugin's startup settings, so it can still cause the
  [slow boot and stuck login](#slow-boot-or-steam-stuck-logging-in) that
  Smart connect is meant to avoid.

To switch a `wg-quick` tunnel to the plugin, run these in Desktop Mode,
replacing `wg0` with your interface name:

```sh
sudo wg-quick down wg0
sudo systemctl disable wg-quick@wg0
```

Then import `/etc/wireguard/wg0.conf` with **Add connection** → **Import .conf
file**. The file must be readable by the Deck user; copy it somewhere you can
read it, and delete the copy after saving. If you already changed a generated
`wg0` connection in the plugin, delete it as described below before
importing.

## Removing the plugin or recovering a profile

Saved connection settings, including keys and **Connect during boot**, belong to
NetworkManager profiles. Reloading or removing the plugin does not delete those
profiles, disconnect active tunnels, or disable NetworkManager autoconnect.
**Smart connect** requires the plugin and cannot start tunnels while it is removed.

You can still manage profiles in Desktop Mode's network settings. For command-line
recovery, find the profile's UUID with `nmcli connection show`. To disable
NetworkManager autoconnect and disconnect that profile:

```sh
nmcli connection modify uuid "<UUID>" connection.autoconnect no
nmcli connection down uuid "<UUID>"
```

> **Warning:** `nmcli connection delete uuid "<UUID>"` permanently deletes the
> profile, including its keys. It cannot be undone. Back up the original
> `.conf` file or note the profile's settings first.
To revert a plugin update, reinstall a known-good release ZIP through Decky
Loader. Reinstalling the plugin does not undo saved profile edits.

## Slow boot or Steam stuck logging in

If a WireGuard profile is set to **Connect during boot** (or was set to
autoconnect in Desktop Mode) and cannot reach its server at boot, SteamOS can
hang on the boot logo for minutes and then stay on Steam's **Logging in...**
screen. See
[ValveSoftware/SteamOS#2373](https://github.com/ValveSoftware/SteamOS/issues/2373).

To recover:

1. On the **Logging in...** screen, open the network menu from the top-right
   network icon. If the tunnel is not shown, turn off Wi-Fi to reveal it.
2. Disconnect the WireGuard connection and turn Wi-Fi back on. Steam should
   finish logging in.
3. In the plugin, switch the profile to **Smart connect** with both wait
   options on, or turn startup off for that profile.

If the Deck is still unusable, use the [command-line
recovery](#removing-the-plugin-or-recovering-a-profile) steps to disable
autoconnect.

## Smart connect does not activate

The management page shows the current wait condition for a pending profile:

- **Waiting for system boot to finish**: activation waits for systemd to report
  `running` or `degraded`.
- **Waiting for Steam login or Offline Mode**: check that Steam has completed
  login and initialized its services. Disable **Wait for Steam login** if this
  requirement is not appropriate.
- **Waiting for internet on a non-VPN connection**: NetworkManager must report
  `full` connectivity on a connected Wi-Fi, Ethernet, Bluetooth, or mobile-data
  device. [Check and enable NetworkManager's connectivity check](configuration.md#enable-the-connectivity-check),
  or disable **Wait for internet** for private/offline-only VPNs.
- **Smart connect failed**: inspect the error in the panel. Readiness and
  activation failures are not retried automatically during that boot.
- **NetworkManager autoconnect is enabled**: an external change re-enabled
  autoconnect for this Smart connect profile. Select a startup mode again to
  resolve the conflict.

Smart connect is evaluated once per profile per boot. Restarting Decky or
reloading the plugin does not repeat the attempt. Enabling Smart connect after
the plugin's first load takes effect next boot. Manual Connect and Disconnect
cancel pending automatic activation for the current boot.

NetworkManager's normal connection-down behavior can temporarily inhibit
autoconnect until reboot or another explicit activation.

## No fresh peer response

Red means the plugin did not observe a fresh response, not necessarily that the
tunnel stopped passing traffic. Try reaching a service behind the tunnel before
switching modes or reconnecting. Check the peer endpoint and AllowedIPs, and
whether the network blocks the probe traffic. A listening peer can learn its
endpoint from authenticated incoming packets; a configured endpoint is not
always required for a listener.

The plugin binds probes to the WireGuard interface. It does not ping a public
endpoint or depend on a public service. A probe destination need not reply:
queuing traffic can prompt a handshake, and an established session can return
an authenticated WireGuard keepalive. Green records successful verification
for the current activation, not continuous health. Disconnecting or reconnecting
starts a new verification period.

## Diagnostic logging

To investigate a failure after sleep:

1. Open **Settings** from the connection list and enable **Diagnostic logging**.
2. Enable **Debug logging** for probe outcomes and peer samples.
3. Open the panel before sleeping and again immediately after waking. Peer
   samples are collected only while the panel is mounted, at most once every
   ten seconds per tunnel, with a fresh sample after a detected resume.
4. Note the `tunnel-N` reference shown at the bottom of the connection's
   management page and the affected peer aliases.
5. Collect the logs described below and note when status changed and whether
   traffic still worked.

Logs are in Decky's WireGuard plugin log directory (`DECKY_PLUGIN_LOG_DIR`,
normally under `~/homebrew/logs/`):

- `wireguard-diagnostics.log`
- `wireguard-diagnostics.log.1`, if present

Each file is capped at about 256 KiB. Diagnostics use local aliases such as
`tunnel-1-peer-2`, which are specific to one backend session. The files do not
include IP addresses, profile names, UUIDs, keys, or raw command output.
Disabling logging stops further recording but does not delete existing files.

Diagnostic logging records activation and verification changes, including
detected resumes. Debug logging adds probe outcomes, handshake ages, whether
receive/send counters changed, and whether a peer endpoint changed or was
missing. These settings persist across reloads.

Real Steam Deck and Decky integration must be checked on the device. See the
[development guide](development.md#testing) for automated test details.
