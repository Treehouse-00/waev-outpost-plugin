<h1 align="center">waev:outpost</h1>

<p align="center">
  <strong>A live MeshCore console for openHop Repeater.</strong><br>
  Watch a burst of traffic, follow a packet across the mesh and see what changed overnight.
</p>

<p align="center">
  <a href="#quick-start"><strong>Install the plugin</strong></a> ·
  <a href="#take-a-tour">Take a tour</a> ·
  <a href="#black-box">Black Box</a> ·
  <a href="https://github.com/Treehouse-00/waev-outpost-plugin/releases/latest">Latest release</a> ·
  <a href="#get-help">Get help</a>
</p>

![Marina’s Home dashboard with 12 hours of traffic stacked by packet type beside the live packet list.](docs/images/outpost-dashboard.jpg)

**waev:outpost** runs on your [openHop Repeater](https://github.com/openhop-dev/openhop_repeater). Open it in a browser with your existing login. You can keep the built-in interface as your default.

On **Home**, a burst in the chart and the packets arriving beside it tell two parts of the same story. Choose **Stack** to see which packet types grew, **Heat** to spot a pattern, or **Airtime** to compare receive and transmit activity in five-minute intervals. The chart remembers your choice.

## Quick start

**Updating from 1.0.0?** [Check chat before upgrading](INSTALL.md#check-chat-before-upgrading). Copy unsent text before reloading. If you send messages, update waev:companion to **1.0.13635 or later** first. Version 1.0.13634 can receive messages while blocking sends on openHop. For manual repeater transmissions, keep access to [native openHop](#sharing-radio-airtime).

You’ll need administrator access to an openHop Repeater with a working plugin manager. Installing waev:outpost leaves your radio settings, identities and firmware in place.

1. Sign in to the built-in Repeater dashboard and open **System → Plugins → Catalogue**.
2. Find **waev:outpost**, press **Install** and wait for **Complete**. Close the dialog.
3. Under **Installed**, look for **RUNNING** next to **waev:outpost**. Catalogue installs start automatically. If you see **DISABLED**, press **Enable**. The service can run with recording off.
4. Select the **Open UI** icon, sign in if prompted and check that **Home** shows your station. Bookmark the page or open `/plugins/waev.outpost/` at your usual Repeater address.

**Recommended next step** · [Enable Black Box](#black-box) for faster long-range charts and a record of what happened while the browser was closed.

[Make it your default interface](INSTALL.md#make-waevoutpost-the-default-interface) · [Install a wheel](#install-a-plugin-wheel) · [Migrate from the standalone install](#migrate-from-the-standalone-install) · [Native and Docker prerequisites](INSTALL.md#prerequisite)

## Take a tour

The desktop screenshots show waev:outpost 1.0.2 at **Marina**, a sample station with simulated radios and traffic.

Use the time selector in the header to change the window. The chip beside each linked chart shows its range. **Vitals** opens the station readouts without leaving the page.

### Which packets use the most airtime?

Open **Statistics → Traffic**. In **Packet Analyzer**, choose **Bars** and select an interval. Switch between **Total** and **Airtime** to compare packet counts with estimated time on air. A few long adverts can occupy more airtime than a much larger number of short acknowledgements.

![Packet Analyzer shows a day of traffic in 18-minute intervals above four aligned noise floor charts for Ridge, Valley, Mesa and Summit.](docs/images/traffic-and-noise.jpg)

### Did every radio hear the same noise?

Look just before noon in **Noise floor** above. All four receivers show a rise. Around 3 PM, only Valley shows a second rise. That difference gives you a reason to check Valley’s antenna, cabling and local surroundings first.

**Compare** puts up to four radios on the same time axis. For one receiver, choose **Distribution** to see how readings cluster or **Baseline** to check the same hours against yesterday or the eight-week reference.

### How did this packet reach me?

In the Home screenshot, Juniper’s advert arrived at **11:51:15 PM** after two hops. Open **Packets → Packet history**, choose **Filter** to narrow the list, then open the advert. If it arrived more than once, select the copy you want to follow.

![Packet details for Juniper’s advert, showing the route through Mesa and Cypress to Marina beside the raw frame.](docs/images/packet-route.jpg)

The route reads **Juniper → Mesa → Cypress → Marina**. Press **Wire** beside the raw frame, then **Path** in the inspector. The first hop, Mesa, is byte `0E` at offset `0x02`. The next byte, `B5`, is Cypress.

![Wire Inspector with Mesa’s first hop selected in the 120-byte advert, its binary representation and signal readings.](docs/images/wire-hop.jpg)

Select a byte to see its bits and field. The last seven bytes, `4A 75 6E 69 70 65 72`, spell `Juniper`. To inspect a frame from another radio, open **Packets → Wire inspector**, choose **Inspector → Decode**, and paste the complete frame in hex.

## Black Box

**We recommend turning on Black Box**, especially on busy repeaters. It records on your repeater while the browser is closed. When its summaries cover the selected period, **Home** can chart local traffic for **3 hours to 90 days** without downloading every packet. Opening detailed views can still load the packet log.

1. Choose **Set up Black Box** if prompted on first launch. To start later, open **Black Box → Recorder settings** and press **RECORD** if recording is off.
2. Review what the recorder keeps. Starting it creates a **full-access Repeater API token**. If prompted, choose how much of the existing packet log to import.
3. Press **RECORD** in the dialog to confirm. Check **Recorder settings** for recording and disk use. Pressing **RECORD** while recording stops it and revokes the token. Saved history stays on the repeater.

### Did moving the antenna help?

At the time of the move, open **Black Box → Event log**, choose **Note**, describe the change and press **Save**. Open the note and choose **Test → More nodes → Start**.

Select **7 days** to compare the average daily number of distinct nodes heard in the weeks before and after the move. Allow a week for the second period to fill. The count uses complete days, so it’s unavailable in the one-day view. It includes relayed adverts. To check direct reception, open **Statistics → Link Health**.

Use **Black Box → Find a node** to search by name, key or path hash. **Event log → Incidents** shows packet details saved around events such as a restart or a noise spike.

<details>
<summary><strong>What does the recorder keep? Who can read it?</strong></summary>

The recorder stores traffic and sensor summaries, a directory of nodes heard, notes and compact path history. Path records include ordered hops, time, radio, signal and copies. The recorder keeps up to 14 days of paths within a 16 MiB compressed storage limit. This limit applies only to paths. Incidents keep packet metadata. Wire Inspector still needs the original frame from the repeater’s packet log.

Guest access is off by default. Anyone with a guest link can read shared history, including notes. The guest service uses plain HTTP. Keep it on a trusted network and use a VPN or an HTTPS proxy for remote access. Do not forward the guest port.

Under **Recorder settings → Guests**, choose **On**, confirm the port, then select **Add**. Name the guest, press **Create** and copy their read-only link. It’s shown only once. **OFF** pauses sharing and **ON** resumes it with the same links. **Remove** revokes one guest’s link.

If **SHARING BLOCKED** asks you to check the guest list, **OFF → Clear** removes every link. Create new links for trusted guests after turning sharing back on. If it says **CHECKING STORAGE**, sharing stays blocked until Black Box can verify access. [Before installing an older version, confirm sharing is off](INSTALL.md#before-downgrading).

</details>

## Map and link history

Open **Map & contacts** to search the directory or select a node on the map. **Paths** shows connections inferred from packet history. **Communities** groups repeaters that often appear on consecutive hops. Select a group to explore its members.

Two copies show that the packet arrived twice. A link between relays needs a recorded path with those relays next to each other. If a short hop identifier matches several repeaters, Communities excludes that path.

- **Look further back.** Open **Map details** (layers icon) → **Layers → Deep analysis → Start analysis**. This can use up to 14 days of Black Box paths. It raises shorter time ranges to **14d** across the console. Loading packet history can take a while.
- **Review direct neighbours.** In **Statistics → Link Health**, drag through **Observation history** to see when neighbours appeared or went quiet. Link Health shows **1 hour to 7 days**. **Active within** sets how recently a neighbour must have been heard to count as active.
- **Preview a route.** On larger screens, select a forwarding node and look for **Path Trace** in its details. When a route is available, the preview shows the planned hops and transmission count. No probe is sent.

**Map privacy.** By default, your browser asks CARTO for maps and may fetch terrain tiles from Amazon S3. These requests reveal your IP address and the area in view. Turn off **Settings → This browser → Appearance → External map data** in each browser to keep exploring nodes and paths without those requests. The embedded Companion has its own map settings.

## Companion

**Chat → Companion** opens the separate **waev:companion** plugin on the same repeater. With waev:outpost **1.0.0 or later** and a Companion build that supports shared sign-in, your current session opens Chat. Signing out of either app inside waev:outpost ends that shared session. Companion **1.0.13443 and earlier** asks you to sign in separately.

1. Check the [Companion prerequisites](https://github.com/Treehouse-00/waev-companion/blob/main/INSTALL.md#prerequisites). In **Chat → Companion**, choose **Install & open** or **Enable & open** and confirm. If the repeater already has a compatible, running plugin, Chat opens it directly.
2. On first use, review the setup information and choose a radio. Check the name before sending, especially if another app uses that radio. A direct message opened from a contact keeps its destination through setup.
3. To switch radios, open **Settings → Connection** inside Companion. **Settings → Radio & hardware → Companion devices** in waev:outpost also links to the plugin’s controls. Selecting a device in the built-in settings alone leaves Companion’s radio unchanged.

**Following a channel mentioned in chat.** In a Companion build with channel links, tap a name like `#hardware` to open a channel you already have. For a new one, choose **Add** to save it to the selected radio and open it. **Cancel** leaves the radio unchanged. Anyone who knows the hashtag can join that channel.

**Moving from built-in chat?** Copy unsent text before switching. Channel region overrides stay in this browser. In **Chat → Companion**, the repeater administrator can use **Review saved items** when available to look up a saved region. Set the region in Companion and check the destination before sending. The sidebar keeps the most recent unread count from Companion when you leave Chat. Reopen Chat to refresh it.

**Using built-in chat.** Built-in chat can receive messages and keep drafts. Use waev:companion to send. Connecting the built-in client requires [secure frame sign-in](https://github.com/openhop-dev/openhop_repeater/pull/663) (`openhop.auth`). Stock openHop Repeater **1.1.5** lacks it. The embedded waev:companion plugin uses its own connection. On compatible repeaters with the plugin missing or disabled, choose **Open built-in chat** below the setup screen. Add a companion in **Chat → Manage** if needed.

**Other tools that need secure frame sign-in.** The built-in **Connect** controls in **Settings → Radio & hardware → Companion devices** and **Settings → Mesh → Regions → Companion scopes** also require `openhop.auth` on `/ws/companion_frame`. HTTPS alone cannot add it. The links to waev:companion, the repeater’s own region settings, **Room Server** and **Manage** work independently.

If a compatible repeater still won’t connect through a reverse proxy, forward WebSocket upgrades for `/ws/companion_frame` and preserve `Sec-WebSocket-Protocol` in both directions. Keep tokens out of URLs. Retry with **Reconnect** in built-in chat or **Connect** in Settings.

### Sharing radio airtime

**Region discovery uses radio airtime.** In **Settings → Mesh → Regions → Discovery**, choose a direct repeater or a group of up to eight under **Repeaters to query**, then press **Scan**. waev:outpost asks one at a time. **Stop** prevents the next query. openHop may retry a submitted query even after you press **Stop** or select **No TX**.

Scans require **Forward** or **Monitor** mode and the running waev:outpost plugin. Black Box recording can stay off. **Refresh** checks for late replies. **Review & add** opens the region editor so you can check the name and forwarding policy before saving.

- **Chat** through the embedded **waev:companion** plugin. It has its own connection and send limits. Check the radio and channel before pasting a draft.
- **Review** packet history, routes, received messages and saved region reports in Outpost. In **Regions**, filter saved reports by repeater even when no direct neighbours are in range. **Refresh** reads stored results without sending a query.
- **Use native openHop** for manual adverts, pings, neighbour discovery, publishing and local Room Server posts where supported. If Outpost is your default, [switch to Default Frontend](INSTALL.md#recovery) and keep Outpost bookmarked at `/plugins/waev.outpost/`.

This change leaves repeater settings available. Forwarding, scheduled adverts and other host jobs still follow the repeater’s configuration. Close older tabs after saving drafts. Older versions can still submit sends.

### Connecting to Companion

- **HTTP on a trusted network.** Your browser must reach the Companion bridge, normally on TCP **8792**. With Docker, check the host address and port mapping. Avoid exposing the bridge to the internet. Companion through **1.0.13443** requires this setup.
- **HTTPS.** Use a Companion build that supports a secure WebSocket bridge. Have the console’s reverse proxy forward `/plugins/waev.companion/bridge` (WebSocket) and `/plugins/waev.companion/bridge/healthz` (HTTP) to the engine. In the Repeater’s plugin settings for Companion, set `web.public_origin` to the console’s HTTPS origin and `web.trusted_proxies` to the addresses of your proxies. Restart the plugin and open the HTTPS address.

## Station tools

| Task | Where to go |
| --- | --- |
| Check the station’s fix and satellites reported by its GPS source | **System → GPS diagnostics** |
| Compare sensor readings | **System → Sensor readings** |
| Check host load and free disk space | **System → System resources** |
| Review database sizes and how far the records go back | **System → Database storage** |
| Investigate a fault or memory use | **System → System logs** or **System → Memory diagnostics** |
| Set frequency, power and bandwidth | **Settings → Radio & hardware → Tuning** |
| Adjust forwarding rules | **Settings → Mesh → Routing & policy** |
| Change the theme, phosphor colour or display brightness | **Settings → This browser → Appearance** |
| Review Model Context Protocol activity and create tokens as owner, with MCP enabled | **Settings → Services → MCP** on supported repeaters |

## Install and update

If you rely on chat, [verify your connection and save unsent text](INSTALL.md#check-chat-before-upgrading) before pressing **Update** or replacing a wheel.

Before upgrading, back up any Black Box history you want to keep. In **Black Box → Recorder settings**, find **Store**, press **Backup**, select the new backup and press **Download**. Keep the copy on the repeater too. **Restore** uses backups stored there. Repeater’s configuration backup excludes plugin data.

### Catalogue updates

- **From the built-in dashboard**, open **System → Plugins → Catalogue** and use **Refresh** inside that tab. Press **Update** on the waev:outpost card when offered. Wait for **Complete**, then check the version under **Installed**.
- **From waev:outpost**, open **Settings → Software update**. Under **waev:outpost plugin**, press **Check**, then **Review** when an update is available. **Update** starts installation immediately. The console reloads on success.

A [GitHub release](https://github.com/Treehouse-00/waev-outpost-plugin/releases) can appear before catalogue approval. The [openHop plugin guide](https://docs.openhop.dev/projects/openhop-repeater/plugins/) explains the manager’s controls and status messages.

### Install a plugin wheel

1. Download the `.whl` file under **Assets** on the [latest release](https://github.com/Treehouse-00/waev-outpost-plugin/releases/latest). Leave it intact.
2. If replacing an existing copy manually, [check chat](INSTALL.md#check-chat-before-upgrading), [switch back to the built-in dashboard](INSTALL.md#recovery) and disable waev:outpost under **System → Plugins → Installed**.
3. In the built-in dashboard, open **System → Plugins → Install wheel**, choose the file and press **Install**.
4. Under **Installed**, press **Enable** for waev:outpost, check for **RUNNING** and select **Open UI**. You can then [make it the default](INSTALL.md#make-waevoutpost-the-default-interface).

A fresh wheel install lacks catalogue metadata, so you may need to upload each update manually. See [wheel installation and updates](INSTALL.md#install-a-plugin-wheel).

### Migrate from the standalone install

**v0.9.394** was the final standalone release. Keep the old files as a fallback. In that version, open **Configuration → Access & Security → Web Frontend** and choose **Default Frontend**. Follow [Quick start](#quick-start) in the built-in interface, then [make the plugin your default](INSTALL.md#make-waevoutpost-the-default-interface). The **openHop Console** entry opens the old standalone copy.

Use the same protocol, host and port to retain browser preferences. The [migration guide](INSTALL.md#migrate-from-the-standalone-install) covers switching back and recovering access.

### Repeater compatibility

We tested waev:outpost 1.0.2 with stock **openHop Repeater 1.1.4 and 1.1.5** using simulated radios and a local plugin manager. Available controls depend on the capabilities your repeater and modem report.

**Stock 1.1.5 and earlier** lack [openHop #663](https://github.com/openhop-dev/openhop_repeater/pull/663). Packet monitors automatically use authenticated HTTP polling. During busy periods some arrivals can fall outside the live window between checks. The built-in chat client and direct Companion connections stay offline. [Embedded waev:companion](#companion) uses its own connection.

| Version | What it adds |
| --- | --- |
| openHop Repeater 1.1.5 | Radio preamble settings and installed release notes. If a TCP or KISS modem reports a different transmit power than configured, **Settings → Radio & hardware → Tuning** flags it for the default radio. |
| Modem firmware 1.5 or later | **System → Sensor readings** can group readings by radio on Repeater builds that supply the radio identity. |
| MeshCore 1.19 commands | Terminal help and autocomplete cover duty cycle, radio gain, advert location and read-only passwords. The repeater must support a command to run it. |

Upgrading from Repeater 1.1.4 to 1.1.5 changes how packet length is reported. waev:outpost understands both formats when estimating airtime for older and newer packets.

[Full compatibility notes](CHANGELOG.md#firmware-and-upstream-compatibility) · [Release history](CHANGELOG.md) · [Release feed](https://github.com/Treehouse-00/waev-outpost-plugin/releases.atom)

## Get help

- **No Plugins page or plugin manager unavailable?** Check the [native and container prerequisites](INSTALL.md#prerequisite).
- **Missing from the catalogue?** Check **Installed** first. The catalogue hides installed plugins with no available update.
- **The wrong interface opens?** Open `/plugins/waev.outpost/` on the same host. Under **System → Plugins → Installed**, select **Enable** if disabled. If the service shows **FAILED**, check the plugin’s **Logs**. If neither interface opens, follow [Recovery](INSTALL.md#recovery).
- **No live packets?** Check the radio, time range and filters. When `/api/stats` advertises `packet_ws_protocol: "openhop.auth"`, visible monitors can receive packets as they arrive. Forward WebSocket upgrades for `/ws/packets` and preserve `Sec-WebSocket-Protocol` in both directions. Older hosts and interrupted connections use authenticated HTTP about every three seconds. If the console stays offline, check Repeater’s logs and confirm your proxy forwards the `Authorization` header for `/api/stats` and `/api/recent_packets`.
- **No WIRE button?** Open the packet from **Packets → Packet history**. If a trace report opens, select **Inspect packet**. Choose an individual copy and open **HEX** on narrow screens. Black Box summaries alone can’t reconstruct a frame.

[Report an issue](https://github.com/Treehouse-00/waev-outpost-plugin/issues) with your waev:outpost and Repeater versions, browser, installation method and steps to reproduce. Redact credentials, guest links, precise locations and private packet contents before sharing screenshots or logs.

[Installation guide](INSTALL.md) · [Automation](INSTALL.md#automation) · [Uninstall](INSTALL.md#uninstall) · [MIT license](LICENSE)

## Credits

- [RightUp](https://github.com/rightup), creator of the original pyMC Repeater and Core projects
- [openHop Repeater](https://github.com/openhop-dev/openhop_repeater), the repeater daemon and the backend waev:outpost plugs into
- [openHop Core](https://github.com/openhop-dev/openhop_core), the MeshCore protocol library
- [MeshCore](https://meshcore.io/), the MeshCore project and community
- [d40cht/meshcore-connectivity-analysis](https://github.com/d40cht/meshcore-connectivity-analysis), the Viterbi HMM approach to path disambiguation
- [meshcore-bot](https://github.com/agessaman/meshcore-bot), recency scoring and dual-hop anchor disambiguation
