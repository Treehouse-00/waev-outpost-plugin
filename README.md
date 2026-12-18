<h1 align="center">waev:outpost</h1>

<p align="center">
  <strong>A live MeshCore console for openHop Repeater.</strong><br>
  See what your radio hears, where the airtime goes and what changed while you were away.
</p>

<p align="center">
  <a href="#quick-start"><strong>Install the plugin</strong></a> ·
  <a href="#take-a-tour">Take a tour</a> ·
  <a href="#black-box">Black Box</a> ·
  <a href="https://github.com/Treehouse-00/waev-outpost-plugin/releases/latest">Latest release</a> ·
  <a href="#get-help">Get help</a>
</p>

![waev:outpost dashboard showing 12 hours of traffic by packet type, live signal readings and recent packets at Marina.](docs/images/outpost-dashboard.jpg)

**waev:outpost** is a plugin for [openHop Repeater](https://github.com/openhop-dev/openhop_repeater). It runs on your repeater and opens in a browser on your phone or desktop. You can try it with your existing login and keep the built-in interface as your default.

Spot a burst on the dashboard, compare airtime by packet type, then inspect the hops recorded in a [MeshCore](https://meshcore.io/) packet. The time dial follows you from **HOME** to **Statistics** and **Packet History**. On multi-radio stations, the live receive monitor and noise history each have their own radio selector.

## Quick start

You’ll need administrator access to an openHop Repeater with a working plugin manager. Installing waev:outpost leaves your radio settings, identities and firmware in place.

1. Sign in to the built-in Repeater dashboard and open **System → Plugins → Catalogue**.
2. Find **waev:outpost**, press **Install** and wait for **Complete**. Close the dialog.
3. Under **Installed**, look for **RUNNING** next to **waev:outpost**. Catalogue installs start automatically. If you see **DISABLED**, press **Enable**. The service can run with recording off.
4. Select the **Open UI** icon, sign in if prompted and check that **HOME** shows your station. Bookmark the page or open `/plugins/waev.outpost/` at your usual Repeater address.

**Recommended next step** · [Enable Black Box](#black-box) for faster long-range charts and a record of what happened while the browser was closed.

[Make it your default interface](INSTALL.md#make-waevoutpost-the-default-interface) · [Install a wheel](#install-a-plugin-wheel) · [Migrate from the standalone install](#migrate-from-the-standalone-install) · [Native and Docker prerequisites](INSTALL.md#prerequisite)

## Take a tour

On **HOME**, tap the number wheels beside the time scale. Choose **12h** to match the chart below, or **1h** for a shorter look. Find a busy stretch on **Packets received** and note the time. Statistics uses at least an hour of history, even when the dial reads **20m**.

*The dashboard and walkthroughs show waev:outpost 1.0 with sample stations and traffic.*

### Which packets use the most airtime?

Group texts lead by count in this 12-hour sample. Switch to airtime and the picture changes. Adverts account for **21.3% of packets** and **40% of estimated airtime**.

![Packet Analyzer scrubs through traffic by type, then switches from packet counts to estimated airtime.](docs/images/packet-analyzer.gif)

In **STATS → Statistics → Packet Analyzer**, select **TOTAL** and **STRIP**. Tap a row at the time you noted to read the count for that packet type. Press **DIS** for distribution, then switch between **TOTAL** and **AIRTIME**. If you see icons, **STRIP** and **DIS** are the first and last keys in **View**.

### Which stations can I hear directly?

North Peak and Pine Pass are both about 37 miles from the receiver. North Peak came in directly at **−104 dBm**. Pine Pass’s advert arrived through a relay. The scope says **No direct RF reading** because the receiver could only measure the last hop.

![Link Quality compares two stations on the scope, then the RF Noise Monitor shows how the noise floor changed over time.](docs/images/link-quality.gif)

- **Check a station.** Below Packet Analyzer, select a point on the **Link Quality** scope. Bearing and distance require known positions at both ends.
- **Check the noise floor.** Select **NOISE** and choose a receiver if offered. When the scale reads **Share**, brighter cells show where more of each interval’s readings fell. Tap the plot to compare the interval median with the median for the selected window. **Trend** toggles the line. **Errors** counts receive errors across all radios.
- **Watch live reception.** Press **Receive monitor**, the third button on the radio display. If several radios appear, tap a row. Switch between signal-to-noise ratio (**SNR**) and received signal strength (**RSSI**). **HOLD** freezes the display while reception continues.

### How did this packet reach me?

Juniper’s advert reached Marina through Mesa and Cypress. You can see those two hops in the frame as `0E B5`. The final seven bytes, `4A 75 6E 69 70 65 72`, spell `Juniper`.

![Packet History maps Juniper’s relays and opens the same copy in Wire Inspector for a byte-by-byte inspection.](docs/images/wire-inspector.gif)

1. In **PKTS → History**, open a received **ADVERT** with at least one hop. If you see numbered copies, select one.
2. In **Packet details**, select **HEX** if the bytes are hidden. Press **WIRE** beside **Copy**. This requires the raw frame.
3. Press **PATH** (**PTH** on narrow screens) to jump to the first hop. Tap a byte or drag across the strip to inspect it. Changing the time range keeps this copy, its timestamp and any available signal readings selected.

Already have a frame from another radio? Open **PKTS → Wire Inspector → DECODE** and paste the complete frame in hex, with or without spaces.

## Black Box

**We recommend turning on Black Box**, especially on busy repeaters. It records on your repeater while the browser is closed. When its summaries cover the selected period, **HOME** can chart local traffic for **3 hours to 90 days** without downloading every packet. Opening detailed views can still load the packet log.

1. Choose **Set up Black Box** if prompted on first launch. To start later, open **STATS → Black Box → Status** and press **RECORD** if recording is off.
2. Review what the recorder keeps. Starting it creates a **full-access Repeater API token**. If prompted, choose how much of the existing packet log to import.
3. Press **RECORD** in the dialog to confirm. Check **Status** for recording and disk use. Pressing **RECORD** while recording stops it and revokes the token. Saved history stays on the repeater.

### Did moving the antenna help?

At the time of the move, open **Black Box → Log**, choose **Note**, describe the change and press **Save**. Open the note and choose **Test → More nodes → Start**.

Select **7 days** to compare the average daily number of distinct nodes heard in the weeks before and after the move. Allow a week for the second period to fill. The count uses complete days, so it’s unavailable in the one-day view. It includes relayed adverts. To check direct reception, use the Link Quality scope.

For a daily check, open **Report**. It starts with the last 24 hours and remembers visits in this browser. Use **Report → Find** to search by name, key or path hash. **Log → Incidents** shows packet details saved around events such as a restart or a noise spike.

<details>
<summary><strong>What does the recorder keep? Who can read it?</strong></summary>

The recorder stores traffic and sensor summaries, a directory of nodes heard, notes and compact path history. Path records include ordered hops, time, radio, signal and copies. The recorder keeps up to 14 days of paths within a 16 MiB compressed storage limit. This limit applies only to paths. Incidents keep packet metadata. Wire Inspector still needs the original frame from the repeater’s packet log.

Guest access is off by default. Anyone with a guest link can read shared history, including notes. The guest service uses plain HTTP. Keep it on a trusted network and use a VPN or an HTTPS proxy for remote access. Do not forward the guest port.

Under **Status → Guests**, choose **On**, confirm the port, then select **Add**. Name the guest, press **Create** and copy their read-only link. It’s shown only once. **Off** pauses sharing. **Remove** revokes an individual guest’s link.

</details>

## Map and link history

Open **MESH** to search the directory or select a node on the map. **Paths** shows connections inferred from packet history. **Communities** groups repeaters that often appear on consecutive hops. Select a group to explore its members.

Two copies show that the packet arrived twice. A link between relays needs a recorded path with those relays next to each other. If a short hop identifier matches several repeaters, Communities excludes that path.

- **Look further back.** Open **Map details** (layers icon) → **Layers → Deep analysis → Start analysis**. This can use up to 14 days of Black Box paths. It raises shorter time ranges to **14d** across the console. Loading packet history can take a while.
- **Review direct neighbours.** In **STATS → Link Health**, drag through **Observation history** to see when neighbours appeared or went quiet. Link Health shows **1 hour to 7 days**. **Active within** sets how recently a neighbour must have been heard to count as active.
- **Send a test packet.** On larger screens, select a forwarding node and look for **Path Trace** in its details. **Send path trace** transmits a probe over the radio when a route is available. You can explore recorded paths without sending a probe.

## Companion

**CHAT → Companion** opens the embedded messenger when the separate **waev:companion** plugin is enabled on the same repeater. When the two apps share your sign-in, signing out of either ends the shared session.

If the plugin is missing or disabled, you have two options.

- **Use waev:companion.** Check the [Companion prerequisites](https://github.com/Treehouse-00/waev-companion/blob/main/INSTALL.md#prerequisites), then choose **Install waev:companion** or **Enable waev:companion** and confirm. The current Companion bridge requires a plain HTTP console on a trusted network. Your browser must also reach the engine, normally on TCP port **8792**. With Docker, check that the container publishes that port to your trusted network.
- **Use Repeater’s chat.** Select **Open built-in chat** below **Companion instances**. Add a companion if prompted. This option works without the extra plugin.

## Station tools

| Task | Where to go |
| --- | --- |
| Check the station’s fix and satellites reported by its GPS source | **System → GPS** |
| Compare sensor readings | **System → Sensors** |
| Check host load and free disk space | **System → Resources** |
| Review database sizes and how far the records go back | **System → Storage** |
| Investigate a fault or memory use | **System → Logs** or **System → Diagnostics** |
| Set frequency, power and bandwidth | **Configuration → Repeater → Radio** |
| Adjust forwarding rules | **Configuration → Mesh → Routing & Policy** |
| Change the theme, phosphor colour or display brightness | **Configuration → Preferences → Appearance** |
| Review Model Context Protocol activity and create tokens as owner, with MCP enabled | **Configuration → Access & services → MCP** on supported repeaters |

## Install and update

Before upgrading, back up any Black Box history you want to keep. In **STATS → Black Box → Status**, find **Store**, press **Backup**, select the new backup and press **Download**. Keep the copy on the repeater too. **Restore** uses backups stored there. Repeater’s configuration backup excludes plugin data.

### Catalogue updates

- **From the built-in dashboard**, open **System → Plugins → Catalogue** and use **Refresh** inside that tab. Press **Update** on the waev:outpost card when offered. Wait for **Complete**, then check the version under **Installed**.
- **From waev:outpost**, open the version badge at the top of the expanded sidebar. In **What’s new**, press **Check** if needed. **Update** starts installation immediately. The console reloads on success.

A [GitHub release](https://github.com/Treehouse-00/waev-outpost-plugin/releases) can appear before catalogue approval. The [openHop plugin guide](https://docs.openhop.dev/projects/openhop-repeater/plugins/) explains the manager’s controls and status messages.

### Install a plugin wheel

1. Download the `.whl` file under **Assets** on the [latest release](https://github.com/Treehouse-00/waev-outpost-plugin/releases/latest). Leave it intact.
2. If replacing an existing copy manually, first [switch back to the built-in dashboard](INSTALL.md#recovery) and disable waev:outpost under **System → Plugins → Installed**.
3. In the built-in dashboard, open **System → Plugins → Install wheel**, choose the file and press **Install**.
4. Under **Installed**, press **Enable** for waev:outpost, check for **RUNNING** and select **Open UI**. You can then [make it the default](INSTALL.md#make-waevoutpost-the-default-interface).

A fresh wheel install lacks catalogue metadata, so you may need to upload each update manually. See [wheel installation and updates](INSTALL.md#install-a-plugin-wheel).

### Migrate from the standalone install

**v0.9.394** was the final standalone release. Keep the old files as a fallback. In that version, open **Configuration → Access & Security → Web Frontend** and choose **Default Frontend**. Follow [Quick start](#quick-start) in the built-in interface, then [make the plugin your default](INSTALL.md#make-waevoutpost-the-default-interface). The **openHop Console** entry opens the old standalone copy.

Use the same protocol, host and port to retain browser preferences. The [migration guide](INSTALL.md#migrate-from-the-standalone-install) covers switching back and recovering access.

### Repeater compatibility

waev:outpost 1.0 supports **openHop Repeater 1.1.4** with a working plugin manager. Available controls depend on the capabilities your repeater and modem report.

| Version | What it adds |
| --- | --- |
| openHop Repeater 1.1.5 | Radio preamble settings and installed release notes. If a TCP or KISS modem reports a different transmit power than configured, **Repeater → Radio** flags it for the default radio. |
| Modem firmware 1.5 or later | **System → Sensors** can group readings by radio on Repeater builds that supply the radio identity. |
| MeshCore 1.19 commands | Terminal help and autocomplete cover duty cycle, radio gain, advert location and read-only passwords. The repeater must support a command to run it. |

Upgrading from Repeater 1.1.4 to 1.1.5 changes how packet length is reported. waev:outpost understands both formats when estimating airtime for older and newer packets.

[Full compatibility notes](CHANGELOG.md#firmware-and-upstream-compatibility) · [Release history](CHANGELOG.md) · [Release feed](https://github.com/Treehouse-00/waev-outpost-plugin/releases.atom)

## Get help

- **No Plugins page or plugin manager unavailable?** Check the [native and container prerequisites](INSTALL.md#prerequisite).
- **Missing from the catalogue?** Check **Installed** first. The catalogue hides installed plugins with no available update.
- **The wrong interface opens?** Open `/plugins/waev.outpost/` on the same host. Under **System → Plugins → Installed**, select **Enable** if disabled. If the service shows **FAILED**, check the plugin’s **Logs**. If neither interface opens, follow [Recovery](INSTALL.md#recovery).
- **No live packets?** Check the radio, time range and filters. If the connection stays offline, check Repeater’s logs and confirm your reverse proxy passes WebSocket upgrades for `/ws/packets`.
- **No WIRE button?** Open the packet from **PKTS → History**. If a trace report opens, select **Inspect packet**. Choose an individual copy and open **HEX** on narrow screens. Black Box summaries alone can’t reconstruct a frame.

[Report an issue](https://github.com/Treehouse-00/waev-outpost-plugin/issues) with your waev:outpost and Repeater versions, browser, installation method and steps to reproduce. Redact credentials, guest links, precise locations and private packet contents before sharing screenshots or logs.

[Installation guide](INSTALL.md) · [Automation](INSTALL.md#automation) · [Uninstall](INSTALL.md#uninstall) · [MIT license](LICENSE)

## Credits

- [RightUp](https://github.com/rightup), creator of the original pyMC Repeater and Core projects
- [openHop Repeater](https://github.com/openhop-dev/openhop_repeater), the repeater daemon and the backend waev:outpost plugs into
- [openHop Core](https://github.com/openhop-dev/openhop_core), the MeshCore protocol library
- [MeshCore](https://meshcore.io/), the MeshCore project and community
- [d40cht/meshcore-connectivity-analysis](https://github.com/d40cht/meshcore-connectivity-analysis), the Viterbi HMM approach to path disambiguation
- [meshcore-bot](https://github.com/agessaman/meshcore-bot), recency scoring and dual-hop anchor disambiguation
