<h1 align="center">waev:outpost</h1>

<p align="center">A live MeshCore console for openHop&nbsp;Repeater.</p>

<p align="center"><a href="#quick-start"><strong>Install the plugin</strong></a> · <a href="https://github.com/Treehouse-00/waev-outpost-plugin/releases/latest">Latest release</a> · <a href="#get-help">Get help</a></p>

<p><a href="docs/images/traffic.jpg"><picture><source media="(max-width: 600px)" srcset="docs/images/traffic-mobile.jpg"><img src="docs/images/traffic.jpg" width="838" alt="Home · 24 hours of traffic by packet type, with group text in green and direct text in orange."></picture></a></p>

**Home → Traffic → Stack** shows 34.5k packets in 24 hours, including 14.7k group texts (green).

<details>
<summary><strong>Did airtime rise with traffic?</strong></summary>

Around noon, packet count and RX airtime rose together. Compare the top two traces in **Black Box → Radio**.

<p><a href="docs/images/radio.jpg"><picture><source media="(max-width: 600px)" srcset="docs/images/radio-mobile.jpg"><img src="docs/images/radio.jpg" width="838" alt="Black Box · Packet reception, receive airtime, noise, drops and CRC errors on the same 24-hour timeline."></picture></a></p>

</details>

<details>
<summary><strong>Did the noise floor rise?</strong></summary>

The noise floor held steady. In **Statistics → Traffic → Noise floor**, the five-minute median (white) stayed near −116.9 dBm.

<p><a href="docs/images/noise.jpg"><picture><source media="(max-width: 600px)" srcset="docs/images/noise-mobile.jpg"><img src="docs/images/noise.jpg" width="838" alt="Noise floor · Distribution of readings over 24 hours. The median is −116.9 dBm and the 95th percentile is −116.1 dBm."></picture></a></p>

</details>

<details>
<summary><strong>How many neighbours went quiet?</strong></summary>

Seven of 48 direct neighbours were quiet for 15 minutes. In **Statistics → Link Health**, switch **Active within** to **1h** to see who was active earlier.

<p><a href="docs/images/links.jpg"><picture><source media="(max-width: 600px)" srcset="docs/images/links-mobile.jpg"><img src="docs/images/links.jpg" width="838" alt="Link Health · 48 links on a logarithmic distance scale with the repeater at the centre."></picture></a></p>

</details>

<details>
<summary><strong>Which communities shared traffic?</strong></summary>

In **Map & contacts → Communities → Supernodes**, the smallest group (15 nodes) links to the largest (148). Thicker lines mean more traffic.

<p><a href="docs/images/communities.jpg"><img src="docs/images/communities.jpg" width="838" alt="Map · Seven communities with 148, 135, 122, 114, 110, 24 and 15 nodes, joined by bridges of different widths."></a></p>

</details>

<details>
<summary><strong>Which path was strongest?</strong></summary>

In **Wire → Simple**, expand **2 paths**. Hill delivered Moss’s reply 440 ms before Pier, with a 1 dB stronger signal.

<p><a href="docs/images/simple-wire.jpg"><picture><source media="(max-width: 600px)" srcset="docs/images/simple-wire-mobile.jpg"><img src="docs/images/simple-wire.jpg" width="838" alt="Simple Wire shows a fictional radio check between Moss and Pip on #local. Moss’s reply arrived via Hill at −110 dBm and via Pier at −111 dBm."></picture></a></p>

</details>

*Screenshots use anonymized repeater data. The conversation in Simple Wire is fictional.*

## Quick start

1. Sign in to openHop Repeater as an administrator.
2. In **System → Plugins → Catalogue**, install **waev:outpost**.
3. Under **Installed**, select the external-link icon (**Open UI**) or visit `/plugins/waev.outpost/` on your repeater.

[Install guide](INSTALL.md) · [Set as default](INSTALL.md#make-waevoutpost-the-default-interface) · [Map privacy](INSTALL.md#choose-whether-maps-use-external-data)

## Which relays carried traffic to my station?

Open [**Statistics → Route history**](https://github.com/Treehouse-00/waev-outpost-plugin/wiki/Route-history). Choose a time range in the header and press **Play**.

- **Atlas** maps observed routes. With **Exposure** on, brighter links appeared in more intervals. Select **Final hops only** for the links into your station.
- **Paths** shows the last two hops. Use **+** to see up to five. Choose **Trace** to follow a branch upstream and **Inspect** to check the packets.
- **Continuity → Grid** shows when each final relay appeared. Switch to **Polar** to compare bearings with local noise and estimated RX airtime.

Only the final hop has a signal reading at your station. Open **Methods** to see which packet groups qualified and why others were excluded.

## Black Box

To keep recording when the browser closes, select **Black Box → Recorder settings → RECORD** and confirm. This creates a **full-access Repeater API token**. Stopping revokes the token and keeps your history.

Recording enables [read-only packet header checks](INSTALL.md#check-route-history-access) for Route history by default. Choose **Service → Journal → Revoke** in Recorder settings to turn them off and keep recording.

Guest sharing is off by default. Anyone with a guest link can read shared history and notes over plain HTTP. Keep the port private. Use a VPN or HTTPS proxy for remote access.

## Install and update

[Back up Black Box](INSTALL.md#back-up-and-update) before updating. Repeater backups exclude plugin data. If you use Chat, [save drafts and check Companion first](INSTALL.md#check-chat-before-upgrading).

- **Catalogue updates** appear in **Settings → Software update** after approval.
- Use [Install wheel](INSTALL.md#install-a-plugin-wheel) for manual installs. Without catalogue metadata, updates may require another upload.
- [Migrate from the standalone install](INSTALL.md#migrate-from-the-standalone-install) · In v0.9.394, select **Default Frontend** before installing the plugin.

## Repeater compatibility

We tested stock openHop Repeater **1.1.4 and 1.1.5** with simulated radios. Both lack [secure WebSocket sign-in](https://github.com/openhop-dev/openhop_repeater/pull/663). Live monitors poll over HTTP and can miss packets during bursts. Built-in chat and direct Companion connections stay offline.

### Connecting to Companion

**Chat → Companion** opens [waev:companion](https://github.com/Treehouse-00/waev-companion), which connects independently. Use **1.0.13635 or later** to send messages.

- **HTTP** · Keep the bridge on a trusted network. The browser needs access to its port (default TCP 8792).
- **HTTPS** · Under `/plugins/waev.companion/`, proxy `bridge` (WebSocket) and `bridge/healthz` (HTTP) to the engine. Set `web.public_origin` and `web.trusted_proxies` in Companion, then restart the plugin.

### Sharing radio airtime

**Region discovery uses airtime.** Even after **Stop** or **No TX**, openHop may retry a query already sent. Use [native openHop](INSTALL.md#recovery) for manual adverts and pings.

## Get help

[Prerequisites](INSTALL.md#prerequisite) · [Recovery](INSTALL.md#recovery) · [Compatibility](CHANGELOG.md#firmware-and-upstream-compatibility)

[Report an issue](https://github.com/Treehouse-00/waev-outpost-plugin/issues) with your waev:outpost and Repeater versions and steps to reproduce. Redact credentials, guest links, locations and private messages.

## Credits

[RightUp](https://github.com/rightup) · [openHop Repeater](https://github.com/openhop-dev/openhop_repeater) · [openHop Core](https://github.com/openhop-dev/openhop_core) · [MeshCore](https://meshcore.io/)

Path analysis draws on [d40cht’s connectivity analysis](https://github.com/d40cht/meshcore-connectivity-analysis) and [meshcore-bot](https://github.com/agessaman/meshcore-bot).

[MIT license](LICENSE)
