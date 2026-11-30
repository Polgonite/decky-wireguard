# WireGuard for Decky

Manage WireGuard VPN connections on your Steam Deck without leaving Gaming
Mode. From the Decky quick-access panel you can:

- connect and disconnect WireGuard tunnels,
- add new connections or import a `.conf` file from your VPN provider,
- edit existing connections, and
- choose how each connection starts after a reboot, including **Smart connect**.

The plugin works with the WireGuard connections stored in NetworkManager, the
same ones you see in Desktop Mode's network settings.

## Why Smart connect?

If a WireGuard connection starts automatically at boot but cannot reach its
server, for example because the Deck has no internet yet or the server is
unreachable, SteamOS can hang on the boot logo for several minutes and then get
stuck on Steam's **Logging in...** screen. This has been reported to Valve in
[ValveSoftware/SteamOS#2373](https://github.com/ValveSoftware/SteamOS/issues/2373),
and it is the problem this plugin was originally built to solve. In the
author's testing, Steam tried to log in through a tunnel that could not reach
the internet, so it hung until the tunnel was disconnected.

**Smart connect** avoids this by connecting the VPN only after:

1. the Deck has finished booting,
2. Steam has logged in (Offline Mode counts), and
3. the Deck has internet access through Wi-Fi, Ethernet, or another non-VPN
   connection.

Both waits are on by default, and keeping both on is recommended. You can turn
either off under **Show advanced settings**, for example **Wait for internet**
for a VPN that only reaches a private network. Smart connect deliberately lets
traffic use your normal connection until the VPN is up, so it is not suitable
if all traffic must go through the VPN; see
[What this plugin does not do](#what-this-plugin-does-not-do). If you only want
a connection to come up at boot regardless of network state, use **Connect
during boot** instead.

## What this plugin does not do

This plugin is not a kill switch, and no combination of its settings makes it
one. Until a tunnel is connected, and whenever it is disconnected, traffic uses
your normal connection. Even while a tunnel is connected, which traffic goes
through it depends on the connection's own routing and DNS settings. If you
need a guarantee that all traffic goes through the VPN, this plugin cannot
provide it.

The connection status shows whether the VPN server has responded. A green
status means the server answered, not that all of your traffic is protected.

## Before you start

You need:

- **A Steam Deck with [Decky Loader](https://decky.xyz/)** installed.
- **Saved keys in each connection.** Connections that ask for a password when
  connecting are not supported.

The plugin relies on these system tools. If one is missing, the panel shows an
error instead of failing silently:

| Tool | Used for | If it is missing or too old |
| --- | --- | --- |
| NetworkManager 1.44 or newer, with matching `nmcli` and `libnm` | Listing, connecting, and editing connections | NetworkManager is required. Older versions are unsupported. |
| `wg` from `wireguard-tools` | Checking whether the VPN server responds | Connecting and disconnecting still work, but the status shows **Peer status unavailable**. |
| systemd's `busctl` | Smart connect's **Wait for internet** check | Smart connect shows an error instead of connecting while that wait is on. |

To check the tool versions, open Konsole in Desktop Mode and run
`nmcli --version`, `wg --version`, and `busctl --version`. For **Wait for
internet**, see [how to check and enable NetworkManager's connectivity check](docs/configuration.md#enable-the-connectivity-check).

The plugin needs root access to manage network connections, so only install
builds from this repository's releases or another source you trust.

## Install

1. Download the latest ZIP from the
   [Releases page](https://github.com/Polgonite/decky-wireguard/releases).
   Pick a release that is **not** marked **Pre-release**; those are
   development builds and may be unstable.
2. In Decky Loader's settings, enable **Developer Mode**.
3. In Decky's **Developer** settings, choose **Install Plugin from ZIP File**,
   select the downloaded ZIP, and approve the installation prompt.
4. Open **WireGuard** from the Decky quick-access panel.

If your Decky version cannot install from a ZIP, extract the archive so the
`decky-wireguard` folder sits directly in `~/homebrew/plugins/`, then restart
Decky Loader. Do not copy the repository's source code there; it must be built
first.

## Get started

**Connect an existing connection**

1. Open **WireGuard** in the Decky panel.
2. Select a connection and choose **Connect**.

**If you use `wg-quick`**

Tunnels started with `wg-quick` (including `wg-quick@` services) are not
supported and can interfere with the plugin. A running one may show up in the
list as an incomplete connection named after its interface, and acting on it
from the plugin can cause unexpected problems. Stop and disable the `wg-quick`
tunnel, then import its `.conf` file as described below. See
[Tunnels started with wg-quick](docs/troubleshooting.md#tunnels-started-with-wg-quick)
for details.

**Add a connection**

1. Get a WireGuard configuration (`.conf`) file from your VPN provider or
   server, and copy it to your Deck.
2. Select **Add connection**, then **Import .conf file**, and choose the file.
   You can also fill in the fields by hand. Some `.conf` files contain
   unsupported directives such as `Table` or `PostUp`; see the
   [import limitations](docs/configuration.md#import-a-conf-file) if a file is
   rejected.
3. Review the settings and select **Save**. Importing only fills in the form;
   nothing is saved or connected until you select **Save**.
4. Select the new connection and choose **Connect**.

**Choose how a connection starts**

Select a connection and turn on one of:

- **Smart connect** (recommended): connects after boot, Steam login, and
  internet access, as [described above](#why-smart-connect).
- **Connect during boot**: NetworkManager connects as early as possible during
  boot.

Leave both off to connect only when you choose **Connect**. To change a
connection's settings, select it and choose **Edit configuration**.

See the [configuration guide](docs/configuration.md) for every option and its
limits.

## Updates

Open **Settings** from the connection list, choose **Update to latest build**,
and approve Decky's installation prompt. This needs an internet connection.
Updates only offer stable releases newer than the installed version; the plugin
never downgrades. To go back to an older version, install its ZIP yourself.

Turn on **Check for updates automatically** to be notified when a new release
is available. It is off by default. When on, it contacts GitHub shortly after
the plugin loads and then about twice a day. It never installs anything by
itself.

To receive development builds as well, enable **Show advanced settings** and
then **Development updates**. These pre-release builds may be unstable.

## Removing the plugin

Your connections belong to NetworkManager, not to the plugin. Removing the
plugin keeps them, leaves connected tunnels connected, and keeps **Connect
during boot** active. **Smart connect** stops working until the plugin is
reinstalled. See
[Troubleshooting](docs/troubleshooting.md#removing-the-plugin-or-recovering-a-profile)
to turn off or delete a connection without the plugin.

## Documentation

- [Configuration](docs/configuration.md): editing, importing, validation, and
  startup options.
- [Troubleshooting](docs/troubleshooting.md): status colors, Smart connect
  waits, recovery, and diagnostic logs.
- [How it works](docs/how-it-works.md): technical details of status checks and
  Smart connect.
- [Development](docs/development.md): building, testing, and releasing.

## License

The plugin's own code is licensed under the [MIT License](LICENSE).
Third-party components keep their own licenses; see the
[third-party notices](THIRD-PARTY-NOTICES.md).
