# Changelog

All notable changes to waev:outpost (the `pymc_console` repository) are documented in this file.

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html) with rapid patch releases.

---

## [1.0.4]

### Statistics → Route history

- Choose a time range in the header and press **Play** to replay traffic heard by your station.
- **Atlas** starts near the station. Use **Fit network** for all located relays or **Final hops only** for links into your station.
- **Paths** shows the last two hops. Use **+** and **−** to show up to five when available. Choose **Trace** to follow a branch upstream, then **Inspect** to check individual receptions.
- **Exposure** accumulates traffic during replay in Atlas and Paths. It’s on by default. Wider lines carry more traffic. Brighter lines appeared in more intervals. The last frame shows the whole range.
- **Continuity → Grid** shows when each final relay appeared. **Polar** plots final relay bearings alongside local noise, signal-to-noise ratio and estimated RX airtime in five-minute intervals.
- Signal readings describe reception at your station. A relay tag can suggest a match but cannot prove identity. Open **Methods** to see which groups qualified and why others were excluded.

### Black Box

- Black Box can now recover missing packet headers for Route history by checking the repeater’s local packet database. These read-only checks are on by default, even if you started recording before this update. Only the owner receives the results.
- To stop checks and keep recording, choose **Black Box → Recorder settings → Service → Journal → Revoke**.

### Plugin sign-in

- In **Settings → Services → Plugins**, choose **Open → Sign in once** to visit a trusted plugin without saving your login across tabs. **End session** closes the visit. [Check browser and plugin requirements](https://github.com/Treehouse-00/waev-outpost-plugin/blob/main/INSTALL.md#open-a-plugin-that-asks-for-the-openhop-login).

## [1.0.3]

### Find a tool

- Search for `Simple Wire`, `Built-in chat` or `V2` to open **Wire inspector**, **Companion chat** or **Packet history**. To show only V2 packets, choose **Filter → V2** after opening the page.
- Paste a Settings path such as `Settings → Radio & hardware → Sensors → Poll interval` to jump to a field. You can also type `>` between steps.
- Use `Link Quality` for **Map & contacts** and `Link history` for **Link Health**. `Guest API` now opens **Guest access**. [Browse more search terms](https://github.com/Treehouse-00/waev-outpost-plugin/wiki/Feature-reference#find-a-tool).
- If you enter the exact name of a tool your station lacks, **Find a tool** shows **No matching tools**. Pressing **Enter** no longer opens a different page.

### Menus and dialogs

- Workspace menus stay anchored to the button that opened them. On phones, **More** keeps your place when you rotate the screen and keeps the close button in reach when the keyboard opens.
- **Display optics** and connection details open immediately from the keyboard. **Escape** dismisses them even while they’re opening.

### Stock openHop Repeater 1.1.5

- Live packets still update by polling. Built-in chat cannot receive live messages without [authenticated WebSocket support](https://github.com/openhop-dev/openhop_repeater/pull/663). Use **Chat → Companion** for messaging.

## [1.0.2]

### Running on stock openHop Repeater

- **Stock 1.1.5 works without [openHop #663](https://github.com/openhop-dev/openhop_repeater/pull/663).** The missing WebSocket sign-in affects live packet delivery and built-in Companion connections. Other features, such as MCP, depend separately on which APIs your repeater provides.
- **Packets** update over authenticated HTTP about every 3 seconds while you watch. During a burst, some packets can fall outside the live window between checks. A compatible repeater that advertises `openhop.auth` enables streaming automatically. If the stream drops, polling resumes.
- **Built-in chat cannot receive live messages on stock 1.1.5.** Saved messages and drafts can still appear. **Connect** in **Settings → Radio & hardware → Companion devices** and **Settings → Mesh → Regions → Companion scopes** also requires secure frame sign-in. The repeater’s own region settings remain available.
- **Use Chat → Companion for messaging.** The embedded waev:companion plugin has its own connection. If you rely on the built-in connection, wait for a repeater with `openhop.auth` on `/ws/companion_frame` before upgrading. HTTPS alone cannot add that support. Even on a compatible host, built-in chat is receive-only.

### Before upgrading from 1.0.0

- **Copy unsent drafts before reloading.** If you send messages, update [waev:companion to 1.0.13635](https://github.com/Treehouse-00/waev-companion/releases/tag/v1.0.13635) or later first. Version 1.0.13634 can show a connected radio and still block sends. Check the radio, channel and region in Companion before sending. Built-in region overrides stay in your browser.
- **Path Trace** previews routes only. Keep a separate tool for active traces. Use native openHop for manual adverts, pings, neighbour discovery, publishing and local Room Server posts where supported.
- **Black Box → Guests** keeps links when you turn sharing off. If the list conflicts, **OFF → Clear** removes all links. [Confirm sharing is off before downgrading](https://github.com/Treehouse-00/waev-outpost-plugin/blob/main/INSTALL.md#before-downgrading).

### In this update

- **Home** puts Stack, Airtime and Heat on the same Traffic display. Airtime shows RX and TX in five-minute intervals. Open Packet counts to check the selected range and export a CSV.
- **Packet history** keeps active filters visible when the controls fold away. V2 counts now include receptions whose version is only in the raw header. **Wire Inspector** lets you compare first and strongest receptions.
- **Statistics** adds noise floor Distribution, Baseline and Compare for up to four radios. **System → Sensor readings** shows 24 hours of trends when Black Box history is available.
- **Settings** groups related controls on a single page. **Software update** lists waev:outpost alongside the repeater. The sidebar shows connection health and five-minute activity for up to four radios. Charts and workspaces remember more of your display choices.
- **Settings → Mesh → Regions → Discovery** can query up to eight selected direct repeaters, one at a time. **Scan** uses radio airtime and needs Forward or Monitor mode with the plugin running. **Refresh** only reads saved reports. **Stop** prevents the next query. The repeater can still retry a submitted query after **Stop** or **No TX**.

## [1.0.1]

### Before you update

- Copy unsent chat text before reloading. If you send messages, update waev:companion to **1.0.13635 or later** first. Companion 1.0.13634 can receive messages but block sends even when the radio shows connected. Built-in chat is receive-only. Built-in chat, the direct connection in Companion Devices and Companion scopes in Regions require a newer repeater with secure frame sign-in.
- **Path Trace** now previews routes only. Check for a separate tool before updating if you run active traces. For adverts, pings, discovery, publishing and local Room Server posts, use native openHop where supported. The repeater can retry a queued transmission even after **No TX** takes effect.
- **Black Box → Guests** preserves links across **OFF** and **ON**. If the guest list conflicts, **OFF → Clear** removes all links. Storage errors block sharing until verification succeeds. [Confirm sharing is off before downgrading](https://github.com/Treehouse-00/waev-outpost-plugin/blob/main/INSTALL.md#before-downgrading).

### Easier to get around

- The browser's **Back** closes what is open first: packet details, map details, a conversation or the phone menu.
- Browser tabs carry the page's name. An unknown address says that the page does not exist.
- A packet search survives a reload. New packets no longer move the rows that you are reading or take the keyboard away.
- **Find a node** on the map also lists nodes without a position. A link to a node opens its details, and a filter that hides nodes says so on the map.
- In **Terminal**, **Stop** ends a running command, and the last output is there when you come back.
- **Plugins** keeps showing an install after you leave the page, and gives the reason when it fails.
- A tab that is older than the installed console offers to reload. The first load is faster over a slow link.
- On a phone, the radio display and the time ruler fold into one strip, so more of the page is on the first screen. Tap it to open them. On **Packets**, **Filter** also opens the search and the time slider.
- On a phone, map details open in the lower part of the map, and the node you chose stays visible above them.
- Printed labels are easier to read in both themes, and red error lines in the light theme.
- **Room Server**, **Manage** and the error page look like the rest of the console. **Policy Engine** is now headed **Routing & Policy**, as in the menu.
- **Observer** and **Data Sources** say why a key is unavailable.
- **Regions Management** lets you filter saved reports even when no direct neighbours are in range. Administrators can review this browser’s saved channel region overrides under **CHAT → Companion → Review saved items** when available.
- The browser tab shows how many messages are unread. Room posts count from every page, and stay unread until you open the room.
- A repeater update is announced on the repeater's version line.

### Safer changes to your radio and repeater

- **NO TX**, **MON** and turning **LIMIT** off now ask first. **FLOOD** and **DIRECT** explain where to send adverts. A LIMIT change survives a repeater restart.
- In **Terminal**, `password help` shows usage. It used to set your password to "help".
- **Backup and restore** names the rooms and Companions that an import would remove, and the sections that the repeater did not restore. It warns you when an import would leave you unable to sign in.
- **CAD Calibration** recommends and saves the repeater's own choice. **Radio Hardware** always shows the serial port that it will save.
- **Policy** offers packet types and routes by name. It points out a condition that never matches, or that matches every packet.
- On repeaters that support it, **Routing & Policy → Preview** tests one draft rule against stored packets without saving it. You can inspect matches and see how much of the selected history was checked.
- The correct password signs you in even when the repeater's clock is behind.
- **Policy** and **Sensors** read the repeater again before saving. If another device changed the settings, you choose what to keep. Policy rules can be moved, and the page says that the first matching rule decides.
- A saved change that needs a restart stays marked until the repeater has restarted, also after you leave the page or reload.
- **Storage** shows what each purge erases and what the repeater refused. It waits up to 10 minutes for a purge or Vacuum, and says when the result is unknown.
- **Setup** has no preselected board or region, shows the power that the board will use, and lets you check the password.
- **Sign Out** with unsaved changes keeps you signed in when you choose to stay.
- Removing a contact on the map deletes it from the repeater, or says why it could not. Removing a room's client asks first.
- On a touch screen, a tap at the end of a channel row opens the chat. Removing a channel asks first and says what is lost.
- Stopping the **Black Box** recorder, turning guest sharing off and `http stop` ask first.
- The **Password** page can set and remove the guest password.
- **Advert Rate** says when the repeater does not use the saved traffic limits, and shows the ones it uses. **Auto** suggests limits around your mesh's average.
- The radio forms warn that a change of frequency, bandwidth or spreading factor can leave other nodes out of reach.
- Deleting a region says what happens to the regions inside it.

### Messages stay where they belong

- A delivered direct message appears once after a reload.
- A channel's messages, unread count and draft follow the channel, not its slot. A new channel starts empty.
- Room drafts show the remaining byte count. Changing one room setting leaves the others alone.
- Auto-route starts at your repeater, and suggests a direct route only to a node it still hears directly.
- Unread counts and drafts saved in this version survive a reload. Copy older unsent text before upgrading.
- Rooms go by the name you gave them, and **Room Info** copies the public key. A refused change shows the repeater's reason.
- Renaming a broker keeps its password. **Data Sources** says why a source does not connect, and has a **Stop** key.
- **CHAT** offers to create your first companion. A failed import of contacts says so.
- **Path Trace** ignores handhelds that share an address with a relay, and names the nodes when a route is not certain. The preview does not send a probe.

### Readings you can trust

- Packets received while the repeater was unreachable, or while the tab was hidden, now load by themselves. When only part of a range loads, the page says so and offers **Retry**.
- Trace Report and the trace map put each signal reading on the link that it measured.
- A page that fails to load shows the error, not zero packets or no rooms.
- **Logs** keep following the repeater after it restarts.
- Packets, Home and the map no longer pick one node when several share an address. They show how many match.
- Packets from another station say who heard or sent them, and no longer count as your repeater's own neighbors.
- Data rates and Black Box rates cover the recorded time only, not the whole range. **Delay Doctor** counts only real duplicates.
- Home and Black Box charts can be read by touch. Home's can also be read from the keyboard.
- **Black Box** says when the recorder has stopped, instead of showing its last readings as current.
- A notice appears when the clocks of the repeater and this device differ by two minutes or more.
- **Dropped** means the same on Home, Packets, the chart and the sidebar: packets that were not forwarded, without duplicates, received traces and CRC errors. CRC errors have their own count. **DROP** since start on Home, and Dropped in the Terminal, are the repeater's own count and can include duplicates.
- Counts say which period or nodes they cover. The connection details say when the last packet was received.
- **Black Box** counts and ranks nodes at 12 hours and 90 days too, names the clock its times use, and prints **LATEST** beside a figure that is the newest reading.
- **Links** has a radio picker on a repeater with several radios.
- If the repeater refuses a mode change, the console shows the reason.

### Chat on your repeater

- **Companion Devices** and **Regions** open the corresponding settings in waev:companion. Check the active radio in **Connection** before making changes. You can review drafts and channel regions from built-in chat without moving them automatically.
- In **Chat → Review saved items**, choose the companion you used for built-in chat. Copy a draft and open the original conversation when a direct key or a known public channel matches. Check the active radio before pasting. Nothing sends automatically.
- In **Companion Devices → Key from backup**, administrators can check a local Full Backup against the selected identity. The key stays hidden until revealed and clears after a minute or when the window loses focus.
- In **Companion Devices → Local channels**, copy public channel names saved in this browser. With a compatible waev:companion build, paste up to 40 at once in **Channel settings → Import public channels** and review them before adding them to the radio.
- Open **CHAT → Companion** to install or enable the separate waev:companion plugin. Review the proposed change, then choose the radio you want to use. If you started from a contact, setup takes you back to that conversation. The sidebar keeps the last unread count when you leave Chat.
- With a compatible Companion build, Chat uses your existing sign-in. You can follow a channel name like `#hardware` in a message. If the channel is new, Companion asks before adding it to your radio. On HTTPS, configure the Companion bridge on the same origin as your console.
- In built-in chat, choose **Review** to see unsaved discoveries. Opening the page no longer writes those contacts to your radio. The radio's own automatic contact settings still apply.
- Built-in chat and tools that connect directly to a Companion frame require a repeater with first-message authentication (`openhop.auth`). Those connections stay closed on older hosts. The embedded plugin connects separately.

### More room for packets

- In **PKTS → History**, choose **Expand** beside Pause to fill the window. **Compact** fits more rows on screen. **Restore** or **Esc** returns to your previous layout with your search and filters intact.
- Open **STATS → Statistics → Packet Analyzer → Bars** to see received traffic at full size. Switch between packet counts and airtime to compare busy periods.

### Settings search

- Paste a search term and press **↓** then **Enter** to open the first match. The keyboard now follows the new results even when you press the keys in quick succession.

### Sign-in on this browser

- In **CFG → Access & services → Security**, choose automatic sign-out after 15 minutes, one hour or eight hours of inactivity. The default is off. With a compatible waev:companion build, using the embedded messenger counts as activity. Incoming messages and packet updates never reset the timer.
- **Stay signed in on this browser** is available, for up to 90 days, at sign-in and in Security. Use it only on a browser you trust. The repeater can end the session earlier, including when the browser has been closed too long to renew it. The inactivity limit still applies.
- With **Stay signed in on this browser**, opening the console renews the session. Without it, a sign-in covers one browser tab, and the page says so.
- When a session ends with unsaved changes on **Configuration**, **Contact Storage**, **Sensors**, **Policy**, **Radio Hardware** or **Observer**, the sign-in page says that they were not saved.

### Companion and node appearance

- With a compatible waev:companion build, waev:outpost follows the station’s node icon finish. Each app keeps its own light or dark setting. Contacts with the same initials may have different colors or shapes as the contact list changes.

## [1.0.0] - 2026-12-16

### A new layout for waev:outpost

- We’ve redesigned nearly every screen in waev:outpost. The dashboard, Statistics and Packet History now share a radio display and time dial. Choose a time range once and it stays selected as you move from an overview of traffic to an individual packet.

### Enable Black Box for faster charts

- **We recommend turning on Black Box**, especially on busy repeaters. It saves traffic summaries on your repeater even when the console is closed. Once those summaries cover the selected period, **HOME** can draw charts for up to 90 days without downloading every packet. **MESH** can also use up to 14 days of recorded paths for Deep Analysis.
- Open **STATS → Black Box**. If you’re already recording, you’re all set. Otherwise, press **RECORD** to review what the recorder stores and the access it needs. On first setup, choose how much available history to import, then press **RECORD** again to confirm.

### Use waev:companion inside waev:outpost

- **CHAT → Companion** now opens waev:companion directly in the console. This requires the **separate waev:companion plugin** on the same repeater. From that screen, select **Install waev:companion** or, if it’s installed but disabled, **Enable waev:companion**.
- Shared sign-in needs waev:outpost 1.0.0 or later and is planned for the first waev:companion release after 1.0.13443. Earlier builds use a separate sign-in. When you share a session, signing out of either app inside waev:outpost signs you out of both. To continue using the repeater’s chat without the plugin, select **Open built-in chat**.

### From the dashboard to Wire Inspector

- On **HOME**, tap the number wheels beside the time scale and choose **1h**. Find a busy stretch on the **Packets received** chart and note the time.
- Open **STATS → Statistics**. In Packet Analyzer, select **TOTAL** and **STRIP**. Each row shows one packet type. Tap a spot on a row to see the time and packet count.
- To compare packet counts with time on air, press **DIS** for distribution, then switch between **TOTAL** and **AIRTIME**. On smaller screens, STRIP and DIS are the first and last keys in the **View** group.
- In **PKTS → History**, open a packet from that time. If your station heard several copies, choose one. On a phone, open **HEX** first. When raw bytes are available, press **WIRE** beside Copy. Wire Inspector keeps that copy and its timestamp and signal readings in view even if you change the time range.

### Where to find familiar tools

- The tools from **RF Health** now live in two places. For live reception, tap the third button on the radio display. If you have multiple radios, select one. **HOLD** pauses the display while the radio keeps listening. For noise history, open **STATS → Statistics** and press **NOISE** below Packet Analyzer.
- The map and node directory now share **MESH**. Tap a node once to open its details. You’ll find the satellite globe under **System → GPS**.

### Why you may see fewer links on the map

- Hearing the same packet through two repeaters doesn’t establish a direct link between them. We keep both copies, but the map draws that link only when a recorded path shows the repeaters as consecutive hops. This can also change hub and loop counts.
- We’ve retired Signal Lab and Wardrive Replay. You can still trace individual message paths.

### Firmware and upstream compatibility

- This update leaves your repeater software and radio firmware in place. **openHop Repeater 1.1.4** remains supported.
- On **openHop Repeater 1.1.5** and later, you can edit radio preamble length and read the installed version’s release notes under **Software Update**. The console understands both packet length formats, so airtime calculations count the header and path only once, even when your history spans an upgrade.
- For stations with **modem firmware 1.5** or later, **System → Sensors** groups readings by radio when the repeater supplies them. You can also see when the default radio’s reported transmit power differs from its configured value. **Radio Hardware** warns you before saving changes that could clear a modem token.
- Terminal help and autocomplete now cover **MeshCore 1.19** commands for duty cycle, radio gain, advert location and read-only passwords. The console also follows **openHop Core** and MeshCore firmware rules when checking region names and generating keys for public regions.
- On supported **openHop Repeater development builds**, Client Access shows read-only password status and shared logins. Room owners can choose whether adverts include saved coordinates, a GPS fix or no location.
- If your repeater supports the **Model Context Protocol (MCP)**, you can manage agent tokens and review activity as the owner under **Configuration → Access & services → MCP**.

## [0.9.424] - 2026-12-06
### Fixed
- **Keys stay still on iPhone.** In Safari on an iPhone, the keys on a plugin card moved about a pixel up and down while the page stood still. The blinking cursor in the card's status window caused it. The cursor blinks the same way, and the keys no longer move.
- **Blinking pilot lights.** The small light on a key that blinks while an advert is sending or a trace is listening moved the keys around it in the same way. It now blinks without moving anything and looks the same.

## [0.9.423] - 2026-12-02
### Added
- **Communities on the map, drawn three ways.** The Communities key now draws groups of repeaters that relay for each other far more than for anyone else, in one of three views. Bundle is the default.
  - **Bundle.** Every link, with parallel links merged into bundles so the flows between communities stand out. One fader sets how tightly links bundle and another how many of the busiest links are drawn, from 5% to all.
  - **Skeleton.** The strongest tree inside each community, plus the main bridge between each pair of communities. A fader sets how many links a pair needs before it gets a bridge.
  - **Super.** One bubble per community, sized by its members and numbered, joined by bridges that are thicker the more traffic crosses them. A fader sets how visible the members behind the bubbles are.
- **Hover and select.** A node, a link, a bridge or a bubble reads out beside the pointer. A node shows its links, how often it was seen and the share of its traffic that leaves its community; a link shows how often it was seen and its share of each end's traffic. Selecting one dims every other community and opens the shelf with that community's readings (how closed it is, the links inside and out, its radius), a ledger of its nodes with the busiest first and hub and gateway tags, and its bridges to the others. A ledger row flies the map to that node.
- **A panel for the view.** Below the screen: how many communities and how distinct they are (Q), the nodes and links in the graph, how many links the current view draws, and the share of packets with a path that were clean enough to use.
- **A Help key beside Communities.** It opens a short explanation of what communities are, how they are found and how to read the map.

### Changed
- **Communities replace the shaded regions.** The coloured areas and their four faders are gone. While Communities is on it replaces the node markers and the topology, neighbor and link-quality lines, and your own repeater stays. Leaving it brings back the map exactly as you had set it. Pressing Topology, Links or Link Quality while it is on leaves it first, and changes nothing else.
- **Communities come from links Outpost can name for certain.** A hop in a packet's path is used only when it matches exactly one repeater heard advertising. A path with a one-byte hop, a hop that fits two repeaters or more, or a hop that matches none is set aside whole, and what remains is grouped with Louvain, a standard clustering method. On a repeater with 14 days of history this took the repeaters in the graph from 50 to about 800, and the groups follow regions: 74% of links stay inside a community, where the method the shaded regions used kept 24% on the same graph.
- **DIRECT and HUB pressed alone show that group.** DIRECT by itself draws only the lines that touch your repeater, turns LINKS on and brings your direct neighbours into view. HUB by itself now selects the hubs themselves, the ones its readout counts, and no longer every node linked to a hub; it draws the lines among them and brings them into view. The Direct and Hub chips on a node's card do the same. The view moves only on a press: a selection restored from your last visit leaves the camera where it was, and ALL still restores every class.
- **The Communities key says why it is dark.** When a window has too few clean links to tell groups apart, the key stays on the plate, greyed, and its tooltip gives how many of the packets with a path were clean.

### Under the hood
- The topology worker builds the community graph from the packets it already has, in about half a second for 480,000 packets. The observer is left out of the graph, since every path ends at it. A link's weight is its count on a log scale, and a path whose `original_path` is still a JSON string is read as one.
- The views are drawn from plain geometry: bundling is Holten's hierarchical edge bundling with the communities as the hierarchy, the skeleton is a maximum spanning tree per community, and Super is the quotient graph. Each takes under 10 ms on 9,000 links.
- Removed `lib/louvain.ts`, which put this graph in one community and reported a modularity that did not match its own partition, and `lib/kde-contour.ts`, which only the shaded regions used. `d3-contour` is no longer imported.
- The topology anomaly detector reads these communities, and matches the previous partition to the current one before it reports a node as moved, so two communities swapping rank are not reported as every member moving.

## [0.9.422] - 2026-11-26
### Added
- **BME680 sensor.** A BME680 now gets the room card on the Sensors page: temperature, humidity and pressure, with gas resistance in kΩ as a fourth figure. The gas figure is absent while the sensor's gas measurement is switched off. The sensor type itself comes from the repeater, in builds of its dev branch from 2026-11-26 on.
- **The bus note on every I2C form.** The note that a Raspberry Pi's GPIO header is bus 1 now appears on every I2C sensor's form, the BME680's included.

### Changed
- **Calibration error help.** The help shown when a sensor's calibration reads as zero no longer names the BME280, so it reads correctly on a BME680 too.

### Fixed
- **A database purge the repeater cannot read.** A repeater built from the dev branch during part of 2026-11-26 answers every purge with a Python error and deletes nothing. System → Storage now says in plain words that this build cannot purge tables, that Compact still works, and that updating the repeater fixes it.

## [0.9.421] - 2026-11-26
### Added
- **Sensor errors explained.** When a sensor reading fails, the Sensors page now says what the error means and what to check, under the repeater's own message. This covers every error the repeater's sensor plug-ins report: the I2C sensors (BME280, ENS210, SHTC3, INA219, LAFVIN UPS 3S, Waveshare UPS HAT D and E), the modem, Victron VE.Direct and host health. Where a setting is the fix, the card names it and links to Configuration → Sensors.
- **A sensor that reads "not available".** The repeater tests an I2C sensor once, when it starts, and a sensor it could not reach reads "not available" from then on. The card now says so, lists what to check, and gives the command that prints the cause from the repeater's log.
- **Sensors that are not loaded.** The Sensors page counts configured sensors that have no card. A sensor has no card when it is switched off, or when the repeater skipped it at start.

### Fixed
- **A new I2C sensor starts on bus 1.** The add-sensor form offered I2C bus 0, and a Raspberry Pi's GPIO header is bus 1, so a sensor added with the form's defaults never answered. If you added one and it reads "not available", set I2C Bus Number to 1 under Configuration → Sensors, save, and restart the repeater.
- **An emptied I2C bus number.** The form said an emptied I2C Bus Number would use 0. The repeater uses 1, and the form now says so.
- **No empty card under an error.** A failed reading no longer prints "This sensor reported no battery or power readings" beneath its error.

## [0.9.420] - 2026-11-25
### About the Black Box
- **What it is.** The Black Box is the recorder inside waev:outpost. It is a small program that runs beside your repeater and keeps a history of what the radio heard and sent, how the mesh around it looked, and how the board was doing.
- **Why it exists.** A repeater shows the present and a short packet log. The Black Box lets you look back: when the noise floor rose, when a neighbour went quiet, whether a change you made helped.
- **How it works.** It reads the repeater's packet log every five minutes and its sensors every minute, through the repeater's own API, and counts what it finds into a file on the repeater. It does not transmit, and it does not change a radio or repeater setting. Turn it on with RECORD under Statistics, Black Box.

### Added
- **Report.** The Black Box's first page. It lists what is over a threshold now with the figures behind it, which checks are normal and which are not yet evaluated, what changed in the last 24 hours, and three forecasts: airtime, battery and disk space. A check whose threshold has not been tested on real history reports as INFO.
- **Log.** A timeline of setting changes, restarts, version changes, gaps in recording and your own notes. NOTE adds a note. PIN bookmarks a day so it reopens at 5-minute detail. TEST compares the day and the week before a change with the day and the week after. INCIDENTS stores the packet rows around a fault: a noise rise, a burst of CRC errors, junk paths or a restart.
- **Find.** Look up any node by part of its name, the start of its key or a path hash, and see when it was first and last heard, how often, and which repeaters share its hash.
- **Mesh links.** The LINKS key on the Mesh view shows which neighbours you hear floods from, each neighbour's signal over time, and which repeaters forwarded what you forwarded. A link is marked CONFIRMED when a flood came back with your path intact, and LIKELY when other repeaters share your one-byte hash.
- **Compare keys on every chart.** NORM draws the baseline, the typical value for that hour of the week. LAST draws the period before. GRID shows a chart as a week of hourly cells.
- **Store tools on the Status view.** VERIFY recounts the last full hour from the repeater's packet log and reports any mismatch. BACKUP writes a full copy on the repeater (three at most) and DOWNLOAD saves it to your device. RESTORE replaces the store with a backup, and first makes a safety copy of the current store when that store can be read. ERASE asks twice.
- **Guests: read-only sharing.** Turn sharing ON under Status and ADD a guest to create a link. Anyone with the link can read the Report, Log, Radio, Mesh, Sensor and Find pages in a browser, your notes included, and cannot change anything. A link is shown once, REMOVE ends one guest's link, and up to 16 guests can have one. Sharing uses its own port (8010 unless you change it with PORT) and plain HTTP, so keep it on your own network. For a guest elsewhere, REMOTE sets it up behind a VPN or an HTTPS proxy you run.
- **Guest data for scripts and assistants.** A guest link's key also reads JSON. Start at `/v1/hello` on the sharing port, which lists five reads: the latest readings, the list of series, one series over a span, open findings and nodes by name. The same five are Model Context Protocol tools at `/mcp`.

### Changed
- **History is no longer deleted by age or size.** Every 5-minute row, node and incident stays. Recording pauses when less than 256 MB of disk is free and resumes when space returns.
- **Any day opens at 5-minute detail.** Older days are compressed without loss on the repeater and cached by your browser after the first visit.
- **Six keys in two banks.** REPORT, LOG and STATUS above RADIO, MESH and SENSOR.
- **Companions are listed like any other node,** in Find, in the node lists and in a backup.
- **Recording waits for a trusted clock.** On a board that starts before it has the time, recording pauses until a time server sets the clock or you press USE CLOCK, so no hour is filed under the wrong date.
- **The store moves to a new file.** History recorded by 0.9.419 is carried over on first start with every count the same. The old file is removed 8 days after recording resumes.
- **Plainer words throughout the Black Box.** It uses the terms other software uses (IMPORT, VERIFY, BACKUP, DOWNLOAD, RESTORE, DELETE, sharing ON or OFF, baseline, threshold, forecast) in about a third fewer words. A key that cannot be pressed says Unavailable and why, and a key that is waiting on a request says it is waiting.
- **On a phone, the page scrolls and runs under the browser's bars.** Below desktop width the page itself now scrolls in every part of the console except the Companion chat. iOS Safari draws the page, the side menu and the dimming behind a prompt under its status bar and toolbar, where it used to show black bands, and it lifts a focused field above the keyboard.
- **On a phone, pressing a key no longer moves the page.** Changing view in the Black Box, switching a tab on a screen, paging a list or opening a record keeps the key you pressed where it was. This applies to the guest page too.
- **On a phone, a page's tab bank sits directly under its name,** above any command keys, so it is in the same place on every page of a workspace.

### Fixed
- **A time window stepped back from now** is captioned by its length (24 HOURS, with its dates). It read LAST 24 HOURS wherever it ended.
- **A packet whose copies arrive on either side of a 5-minute boundary** is counted once.
- **VERIFY rows in the Log** say whether the hour matched. Every row read as a mismatch.
- **Statements about what the Black Box does** were checked against its code and corrected where they differed. Junk paths are evaluated after one day of recording. Only the noise and CRC watches wait twelve hours. The REC lamp goes dark while a full disk pauses recording. A note or pin whose request got no response says CHANGE NOT CONFIRMED.
- **On a phone,** a key acts on the first tap, a key under an open hint can be pressed, no field zooms the page when it takes focus, and every prompt keeps its keys in reach on a short screen.
- **For a guest,** the first-visit hint no longer covers CONTINUE, and a link pasted into a tab that is already on the page signs in without a reload.

### Under the hood
- The console sends requests to the Black Box through a mailbox in the plugin's settings and reads its document when one is published. The document carries the recent edge (2 days by 5 minutes, 14 days by the hour). Older days are fetched as blocks.
- Sharing is a listener inside the recorder process, built on the Python standard library. It holds hashes of the guest keys, the page's files and the document, and it does not hold the repeater's token. It accepts 16 connections at most, a request must arrive within 10 seconds and 16 KB, and ten refusals in a minute lock an address out for a minute.
- The guest page is the console's Black Box pages built a second time for the sharing port. The wheel grows from 12.8 MB to about 14.6 MB.
- The MCP endpoint speaks protocol revisions 2026-07-28, 2025-11-25 and 2025-06-18. It keeps no session and opens no event stream.
- Tested with 799 recorder tests and 3,812 console tests, in Chromium, Firefox and WebKit on a bench, in iOS Safari 27 on a simulator, and as the running service on one Raspberry Pi 5 repeater, including a guest reading it over a VPN. Not tried: Android, a multi-radio repeater, and Caddy or nginx as the proxy. The mesh checks' thresholds are not yet tuned and report as INFO.

## [0.9.419] - 2026-11-21
### Added
- **Black Box: a Mesh view.** What the packets your repeater hears say about the mesh around it, from the packet log it already keeps. Nothing new is asked of the radio.
  - **On the wire.** How many packets use two and three byte path hashes, and how many are routed direct and not flooded. Each opens into its counts.
  - **Paths.** How many hops a flood had made when you first heard it, and at least how many repeaters carried what you heard.
  - **Relays.** The path hashes your packets came through, busiest first, with the repeater each one names. A hash that fits two repeaters or more says so ("Shared by 2+") and names neither. Your own repeater's hash, heard back in floods it sent on, is listed as This repeater.
  - **Nodes.** Who advertises, how often, and how far off. A node heard more than 24 times a day is marked LOUD.
  - **Prefixes.** How the repeaters around you share the 256 one-byte hashes, how many two and three byte hashes are shared, and how often a hop of each width names exactly one repeater: what a wider path hash buys on your mesh.
- **A repeater that was already recording catches up by itself.** The hours the Black Box has counted are read once more for the mesh, a day of the packet log every five minutes, back to where your history begins. The screen says how far it has got. Until the last 35 days are in, the NAMED figure waits: with less of the mesh read, fewer hashes are known to be shared and it would read high.

### Changed
- **The Black Box head is rebuilt.** STATUS is a blue key of its own beside the figures, with the REC and TRIM lamps. The view keys are RADIO, MESH and SENSOR (Hardware is now Sensor). On every screen width the head is one arrangement made for that width, and no key or figure moves when a count grows or you change view.
- **The Status view fits its plate at every width.** Between a phone and a small laptop its RECORD switch and lamps no longer sit over the STATUS key, and its three screens stack before their lines are cut short.
- **The Black Box's history takes less than half the room.** Who was heard each day is now kept as one entry per node for sixty days at a time, not one per node per day, and the file is packed once a week. Measured on a repeater with 91 days of history: 8.3 MB became 3.5 MB, with every count the same. Over a year on a large mesh that is projected at about 10 MB where it would have been about 27, so the 32 MB limit, and the loss of hourly detail that comes with reaching it, stays a long way off. An existing store is converted by itself, in under a second, the first time the new version starts.

### Fixed
- **Black Box on a phone.** The figures in the head could fall out of place and crush the key banks into a narrow column, depending on which part of the app had loaded first.
- **Airtime the repeater reports as an impossible number** is left out and no longer stops that window from being recorded.
- **The backfill line on the Radio view** no longer prints a stray mark between its two phrases.

### Under the hood
- The relay and node lists are kept by the hour for a day and by the day for a year. A day keeps every entry for 35 days and its 64 busiest after that.
- Who a path hash names is worked out from the repeaters heard advertising in the last 35 days and from the wider hashes seen in paths, so a one-byte hash is not called one repeater's when the paths show others under it. A hash counts once it has been in five packets, and a packet heard from several neighbours is one packet.
- On the quarter and year ranges the NAMED and RELAYS figures are left blank, and the relay list gives no "of N": every hash is kept for 35 days and each older day's 64 busiest after that, which ranks the busiest truthfully and cannot count them all.
- Not in this version: who sends channel messages (the name is inside the encrypted text), regions, and distances.
- Tested on one single-radio repeater on a large mesh, and in Chromium. Multi-radio repeaters, Safari and Firefox have not been tried.

## [0.9.418] - 2026-11-20
### Added
- **Black Box: long-term history, kept on the repeater.** A new tab, Statistics → Black Box, shows what your radio and hardware have been doing over a day, a week, a month, a quarter or a year. A small recorder that ships inside waev:outpost and runs on the repeater keeps the history, so it is there whichever browser you open and does not depend on the repeater's own log, which most repeaters keep for 31 days.
- **Radio view.** Packets received, dropped and transmitted, each opening into its payload types or drop reasons; RX airtime; the noise floor with its low-to-high band; CRC errors; how many different nodes were heard (zero hop, repeaters, companions, room servers); and messages on the channels this console has decoded. Hover any row to read a moment out of it; press a row's chart to open it tall with its scale.
- **Hardware view.** Every sensor the repeater reports, and the host itself: CPU, memory, disk, network, uptime and temperatures. Readings are printed for what they are (bytes as GB, network counters as a rate, uptime in hours or days), readings of one kind share a row that opens into its parts, and the numbers exactly as the repeater reported them are in each figure's tooltip.
- **RECORD.** Nothing is recorded until you press RECORD on the Status view. That creates one API token and gives it to the recorder, which uses it only on the repeater itself; turning RECORD off revokes it. The history already kept stays.
- **Backfill.** A first setup can read in the packet history your repeater already holds: 7, 14 or 31 days, or all of it. The newest day comes first, so the Day view fills in about 20 minutes; older days follow in the background, a day of the log every five minutes, and the Status view says how far it has got and about how long is left. The BACKFILL key asks for more later, and says first how long it will take and what it costs on your repeater. Sensors have no history to read in: theirs starts when you press RECORD.
- **Long ranges on the Dashboard and Statistics come from the Black Box.** Seven days and longer on the Dashboard's packet charts, and the Statistics noise floor from seven days, are drawn from the Black Box when it recorded the whole range: at once, without downloading the packets, and whole where the repeater's own samples stopped at about a week. The chart says when it is drawn this way.

### Changed
- **Old releases of waev:outpost are removed when a new one starts.** The repeater keeps a folder for every version of a plugin it has installed; after a few dozen updates that was most of a gigabyte. The recorder removes the older ones at start, whether or not RECORD is on.

### Fixed
- **Dashboard mini-widget sparklines stay inside their card** on a phone, and a widget with no data shows its dashed line again instead of nothing.

### Under the hood
- The plugin wheel now carries a host process (Python standard library only) beside the application. It needs a repeater with the plugin manager; where there is none the Status view says so and nothing else changes.
- What it keeps: 8 days in 5-minute steps, 100 days by the hour and every day for good, in up to 32 MB of the repeater's disk.
- What it costs, measured on a Raspberry Pi 5: nothing while RECORD is off (12 MB of memory); about 0.4% of one core and 30 to 35 MB while recording.
- The recorder's token is sent only on the repeater itself, and only to a port where the repeater has answered.
- Tested on one single-radio repeater. Multi-radio and monitor-mode repeaters have not been tried.

## [0.9.417] - 2026-11-13
### Added
- **Packet History follows the repeater.** A packet the repeater receives now shows at the top of the Packets page as it arrives, with the same row flash as the Dashboard, and the oldest rolls off the bottom of the range. Before, the list stood still until the page was reloaded.
- **A Pause key for Packet History.** One key beside Hide Dupes holds the list where it is, for reading on a busy mesh. It turns amber and reads Resume while the list is held, and Resume brings the list up to the present at once. Nothing is missed while paused: the counts elsewhere keep moving.

## [0.9.416] - 2026-11-07
### Fixed
- **A repeater without the message history setting is recognised as such.** The repeater answers a setting it does not know with success false, not an HTTP error, so on a repeater from before the setting the Message history switch never read Needs a newer repeater, and waev:outpost tried to turn the history on again every time it connected. The refusal is now read as the repeater sends it, the switch says so and is disabled, and nothing is written again. Any other failure to save the setting is reported as a failure, never shown as saved, and a repeater whose storage is briefly unavailable no longer reads as history off.

## [0.9.415] - 2026-11-07
### Added
- **The repeater's message history reaches the companion chat.** A companion on openHop Repeater's development branch (November 2026) can keep its messages for 31 days, direct messages included, and waev:outpost now reads them into the same conversations the live link feeds: a message a phone received first, or sent, shows here too. Companion Configuration gains a Message history switch for the attached companion with its state beside it: On, Off, Starts after restart, Stops after restart, or Needs a newer repeater. A change takes effect when the repeater restarts, and a Restart repeater key offers that on the spot. waev:outpost turns the setting on for a companion that has never had it set; a companion set off stays off. The first read of a companion imports as already-read history, so the backfill raises no unread counts; messages other apps sent never count as unread. Command traffic and data packets are never shown as chat.

## [0.9.414] - 2026-11-06
### Changed
- **The sidebar's noise floor screen keeps room around the floor and shows where it dwells.** A floor that swings no longer fills the screen to both edges or runs under the sample count: the picture spans the floor's spread with room above and below, and the count sits clear of it. Each dot glows by how many readings landed on it, so a week of readings shows its core, its daily swing and its strays instead of one solid block. A quiet floor looks much as before, a little lower and thinner, and transmissions still mark the top edge, faintly.

### Fixed
- **The network interface keys on System → Resources read as the names are written,** eth0 and wlan0 rather than ETHO and WLANO: in the keys' capitals a zero and an O looked the same.

## [0.9.413] - 2026-11-06
### Added
- **See what the repeater sends each MQTT broker.** The Observer page counts the message bytes and messages the repeater has handed each broker since its service started, with each broker's share and the totals on top. It needs openHop Repeater's development branch from November 2026; on an older repeater the counters stay unlit.
- **Usage on System → Resources.** A Usage module shows what the repeater recorded over the last hour, 6 hours, day, 2 days or week: one network interface's upload, download and total, starting on the default route and keeping your choice, and every MQTT client's message bytes and messages, ranked, Glass telemetry among them. The repeater keeps this record minute by minute for eight days, across restarts. The module says when a window is only partly recorded or recording has stopped, and stays hidden on a repeater that doesn't keep the record.

### Changed
- **The Observer page is the MQTT uplink, drawn as hardware.** The station card in the first slot carries the IATA code, owner and contact, the status and neighbours-table clocks, and the table's last result. Each broker is a card beside it with its link state, packet and neighbours lamps, counters and settings. RUN shows what the repeater runs; PROG edits the cards where they stand, and WRITE saves them and asks to restart the publisher. Publishing runs on its own, so the old Publish button is now a small NOW key that runs a neighbours-table cycle ahead of its clock.
- **The networks you report to sit on a row of keys,** Waev first in blue. A key's lamp is lit while one of your uplinks reports to that network. In RUN the row holds only those; in PROG it holds every network the repeater has a preset for, and a press adds one.
- **Leaving PROG with changes not written asks first.** RUN, or a link to another page, opens a prompt that lists the changes, with Keep editing, Discard and Write; closing the tab warns too. WRITE stays dark until there is something to write.
- **PER DAY is what the repeater recorded over the last 24 hours** on a repeater that keeps that record, so the restart after a WRITE no longer blanks it for a day. Elsewhere it is still the session's average.
- **Byte figures are in decimal units,** 1 KB to 1000 bytes, as the repeater documents them.
- **A key that switches something off lights red,** like the mute keys; keys that switch something on still light amber. Empty places in a bank of keys are filled with blank keys.

### Under the hood
- Four advisories in development dependencies are cleared (happy-dom, zod and minimatch); the plugin ships none of them.

## [0.9.412] - 2026-11-05
### Changed
- **The companion screens read like a chat.** Each run of messages from one sender starts with a small tile of their initials or emoji in their colour; the messages that follow sit under it without repeating the name, and show their time when you hover them. Your own messages sit at the right in a shaded block, with their delivery marks after the time.
- **Messages are easier to read.** The text is a size larger, in GC Basic Inktrap Mono's Regular weight instead of its thinner Light. Times, previews, dates and marks share one dimmer shade that stays readable on every screen colour, in place of several fainter ones.
- **Replies and mentions read as such.** A reply shows the line it quotes as one dimmed line above the answer, instead of the raw `@[name]` and `>` text. A mention shows as an underlined @name; a mention of you is lit, and its message is marked in the margin.
- **Opening a conversation marks what is new.** A NEW line sits above the first message someone else sent since you last opened it in this browser.
- **The message field shows who you are sending as,** with your node's name on a tile. The field is taller, the byte count appears inside it once you start typing, and its text is large enough that a phone no longer zooms in when you tap it.
- **The channel and contact lists line up.** Names and previews share one edge, with a channel's # hung to the left of it. Previews show a mention as @name and leave out quoted lines, and a channel's radio settings print as plain figures.
- **Flood is a grey key now, and Direct is blue,** the colour of the map's PATH key. The companion selector seats two names a row, and ADD finishes the last row or takes one of its own.

### Fixed
- **The command buttons on a companion's detail page can be read when you hover them,** and they print in the screen's own ink.
- **Initials leave out punctuation,** so a name like T.M.MW shows TM.

## [0.9.411] - 2026-11-05
### Added
- **Add a contact by its public key, before you have heard it.** The companion's Contacts column has an Add key. Paste a 64-character hex key or a MeshCore contact share link (`meshcore://contact/add`), which fills in the name and type, and the contact is stored on the device straight away. Your own key and a contact already on the device are refused; a contact only seeded from the repeater can be added. The contact's next advert replaces the name you gave it, and a companion can read your messages only once it has your contact too.
- **Grant a node access by its public key from Sessions.** GRANT, beside REFRESH, puts a key on the repeater's or a room server's access list as read-only, read-write or admin. A node on the list logs in with a blank password and gets that role, so a co-operator can get in without the admin password. A key already on the list changes role. The dialog says what a full list gives up to make room, and that a room server keeps only admins across a restart. GRANT needs openHop Repeater's development branch from October 2026; on an older repeater it is disabled and says why.

### Fixed
- **Messages to contacts seeded from the repeater now flood until a route comes back.** These contacts were stored with a direct route, so a message to any node out of direct range never got past your own radio.

## [0.9.410] - 2026-11-02
### Added
- **Path Trace: send a trace to a node and see the route it takes, out and back.** On the map, select a repeater, room server or sensor and press PATH, near the right end of the key bank. The trace takes the direct link when the node is heard directly, otherwise the way its latest advert came in, and the map draws that route dashed. While the trace listens, PATH's lens blinks and its display shows how many transmissions the trace costs. Once it is heard back the lens stays lit, each leg takes the colour of its weaker direction, and both directions' readings sit on the line. The detail panel gives the route, a countdown and every link out and back; after a silence it shows what the repeater overheard of its own trace and offers a trace to the furthest stop reached.
- **The terminal can send a trace too.** `trace <name>` traces to a neighbor and back, and `trace <hop> > <hop>` goes out through the hops you name and back the same way. `trace help` lists the rest, including `--loop`, `--width` and `--wait`.
- **One trace on the air at a time, and never a resend.** A trace holds the repeater for its whole wait, so only one runs at once, across every tab you have open. If a trace's answer is lost it is not sent again on its own, because it may already have gone out.
- **Path Trace needs a repeater that offers it.** openHop Repeater has it on its development branch since 29 October 2026; release 1.1.4 and older do not. Without it the map shows no PATH key, and the terminal says Path Trace isn't on this repeater yet. Phone-sized windows show no PATH key for now; the terminal's `trace` works on any screen.

### Changed
- **Every node on the map is the same size at every zoom.** Nodes are one blue with their class shown by shape, and your repeater is the white house. Where ordinary nodes pile up, a count stands in for them and zooms in when you press it; direct neighbours, hubs and the selected node never fold into a count. Names print on the map by priority, with the key prefix from zoom 12, and place names give way to them. A node fades as its last packet nears the edge of the time window, and an estimated position is dashed, with its uncertainty.
- **Lines to direct neighbours show how well each one is heard,** by colour, weight and dash. Every signal reading on the map (lines, link pairs, the line reading and the trace badge) now follows one rule, the margin over the spreading factor's floor, in place of fixed dB cuts that disagreed. A line's reading sits beside the line in words, both ways, then SNR and RSSI, says who relays for whom, and opens on a tap as well as a hover.
- **Live draws only hops that were heard,** including the hop into your repeater, never the part of a route still ahead. A path prefix that more than one repeater could own is drawn as a grey dashed guess.
- **Range rings circle your repeater.** The position readout gives the pointer's distance and bearing from it, and HOME returns to it with every drawn node in view.
- **The map says what it shows.** The status line and the ALL display count the nodes drawn, the status line says what is left out, a blank map says why, the key lists exactly the marks on screen, and screen readers hear a summary. The detail panel takes keyboard focus, contact rows answer the keyboard, and the map keeps the selected node in sight beside the panel.
- **The keys around the map rearrange to fit the window.** The key bank takes one row when everything fits it and two when not, with no key left alone on a row; on a phone six keys share the row under the map. Keys that carried a symbol now carry a word: LINKS, HOME, 3D, DAY and GLARE. Each key colour has one meaning: red returns to the whole map (ALL, HOME), blue transmits (PATH), amber changes the screen itself (the screen key, GLARE).
- **The map's key keeps to two rows,** breaking between whole groups so no entry sits alone on a line. On a phone the key and the map credit fold away.
- **The light basemap has inks of its own,** so the lines, scale bar, credit and trace badge are readable on it.
- **The page header's type counts add up to its total.** The "With GPS location" count, which overlapped them, is gone.
- **The nameplate lamp for Live Trace reads LIVE instead of TRACE,** so it no longer shares a word with Path Trace.

### Fixed
- **The map no longer hides nodes whose key starts with the same byte as your repeater's.** Only your repeater's own contact entry is hidden, matched by its full key.
- **Nodes six or more hops away have their own place in the hop spectrum,** and a node never seen in a path no longer counts as one hop.
- **A contact's packets per hour are worked out over the history actually loaded,** at most seven days.
- **After a finished trace, selecting another node shows that node;** a trace still listening keeps the panel.
- **The region request is offered only to direct neighbours,** the only nodes that can answer it.
- **Link scores credit the right hop of each path, on one scale,** and Live no longer credits nodes that share your repeater's first byte to your repeater.
- **A hidden node no longer catches clicks,** focus no longer stays behind when the detail panel closes, and selecting the same contact twice opens it again.
- **The detail panel no longer shows "6-Hop" or "Pkt 0" for your own repeater, or zeros for values it does not know.**
- **Quiet room servers and mobile nodes keep their shape** instead of turning into grey squares.
- **Link Quality detail opens on a phone,** and the Link Quality panel no longer calls other nodes "You".
- **No lines are drawn to nodes the class keys hide,** turning lines off and on no longer leaves topology lines behind, and stronger lines draw over weaker ones.
- **A basemap that fails to load now says so,** the hillshade sits under place names, and the map no longer saves its position on every frame of a pan.
- **Wardrive hexes and the contact list grade SNR by the map's rule** instead of cuts of their own.
- **A node's icon could be swapped for a basemap placeholder,** and neighbour lines never drew when their data arrived before the map.

### Under the hood
- **Node marks are computed instead of read back from a canvas,** which browsers that resist fingerprinting fill with noise.
- The map, the terminal and the companion's contact trace share one set of route rules: trace widths, the way home, hop limits and how long to listen.

## [0.9.409] - 2026-10-23
### Fixed
- **Older group messages on the Packets page now show who sent them and what they said.** Messages that reached the repeater before you opened the page showed as "Unknown source" and "Group text message" until you opened each one. The console now reads every group message in the history it has loaded. Messages on a channel this console has no key for still show as "Unknown source", as before.
- **Chat Activity on the Dashboard includes those older messages too,** not only the ones that arrived while the page was open.
- **Copies of the same message are grouped more accurately when Hide Dupes is on.** Copies that reached the repeater by different routes are now matched by their content. Before, older copies were matched only by their size and the minute they arrived, which could merge two different messages.

## [0.9.407] - 2026-10-21
### Changed
- **The noise floor chart on the Statistics page is now the RF Noise Monitor.** It shows the latest and typical noise level, the range, and a trend line, and says which radio the readings came from and how old the newest one is.
- **Chart settings are a set of dials.** Turning a dial updates the chart immediately. A Reset key returns every setting to its default.
- **The smoothed trend line and receive errors are now on by default.** Settings you changed yourself are kept.

### Fixed
- **Receive errors are counted correctly.** Newer repeaters report errors in groups, and each group was counted as one error.
- **The monitor marks history it does not have.** When the repeater sends only part of the history, the missing period is labelled "Not loaded" and counts from it read "at least".

## [0.9.406] - 2026-10-18
### Fixed
- **A Turbo download that runs into trouble now finishes the normal way instead of failing.** If any part of a Turbo download fails, the rest of the range loads over the standard single connection and the charts still fill in. Before, the whole history load stopped with "Packet history load failed".
- **"Packet history load failed" now says what actually went wrong.** If the browser could not read a response, for example because it ran out of memory, the message says so and the console tries that page again, as it does for a dropped connection. If the repeater sent back something that is not packet data, the message names what arrived. Before, every one of these read "Invalid bulk packet JSON response".
- **One unreadable value no longer fails a whole range of history.** If the repeater writes a measurement it cannot express as a number (Python's NaN or Infinity), that value is left empty and the rest of the page loads.

## [0.9.405] - 2026-10-18
### Added
- **Packet history is kept in your browser, so coming back is nearly instant.** The last seven days you have loaded stay on this device, and the next visit asks the repeater only for what arrived since. On a Raspberry Pi 5, 24 hours that took about 4 seconds to download now appear in 0.2 seconds, and 7 days in about a second. Before using the stored copy, the console checks with the repeater that its newest packet is still there; if the repeater's database was purged, or this is a different repeater, the copy is dropped and history downloads fresh. Purging packets from Database Management also drops it.
- **Turbo download.** A lightning-bolt key beside the time range selector downloads history over two connections at once, without compression. It asks before it engages, and one press turns it off. On a local network with a Raspberry Pi 5, 14 days of history took 14 seconds instead of 32. It is slower over weak Wi-Fi or from outside your network, because each page is about ten times larger. The second connection waits whenever the repeater is more than 90% busy.
- **Charts fill in while history loads.** Statistics and the Dashboard's Packets Received chart draw history page by page as it arrives, newest first, instead of waiting for the whole range. The part still on its way is hatched, with a lit edge where the loaded history begins.

### Changed
- **History downloads about twice as fast on first load.** The console asks the repeater for 5,000 packets at a time instead of 1,000, with no pause between requests: 24 hours now takes about 4 seconds instead of 7.6 on a Raspberry Pi 5.

## [0.9.404] - 2026-10-16
### Fixed
- **Radio Hardware names the board you picked, even when another board is wired the same way.** MeshAdv and PiMesh-1W v1 use identical pins and settings, so the page could only list both, and showed a MeshAdv as "PiMesh-1W (V1) / M…". Picking a board preset now records your choice with the radio's settings, and the page shows that board for as long as the radio stays wired that way. A radio saved before this release has no choice recorded and still lists both until you pick its preset again and save.

### Under the hood
- The tools used to test the sensor pages (a stand-in repeater, a reproduction of the I2C address problem, and the mutation checks) are kept with the project instead of in a temporary folder.

## [0.9.403] - 2026-10-16
### Added
- **Restart the repeater from the sidebar.** A square red key beside Sign Out opens the restart prompt, which asks first ("Restart the repeater?") and checks the saved configuration before anything stops. Cancel leaves the repeater running.

### Fixed
- **Choosing a board preset on Radio Hardware now sets up the whole board, not just its pins.** Presets also set whether the radio's crystal oscillator (TCXO) and RF switch are driven by the radio chip, and whether the board is a Waveshare HAT. Only the pins were applied before, so switching a Waveshare Pi to MeshAdv saved MeshAdv's pins with the Waveshare's settings and no TCXO, which can leave the radio unable to hear or transmit, and the page then showed the board as Waveshare. If you picked a preset on a recent version, pick it again and save.
- **On a repeater with more than one radio, saving radio hardware no longer clears the radio's oscillator and RF-switch settings.** Any hardware save, even a single pin change, used to drop them.
- **The board shown for a radio is now the right one.** Some boards share the same pins (Waveshare, MeshAdv and PiMesh-1W v1); the page now tells them apart by their settings too, and names both when two are wired identically.
- **The sender's avatar in the dashboard's chat preview is no longer cut off** at its top and bottom edges.

## [0.9.402] - 2026-10-15
### Added
- **Manage the repeater's sensors from Configuration → Sensors.** Add a sensor from the types the repeater supports, change its settings, switch it on or off, rename or remove it, and set how often sensors are read. The form checks every value before it saves, keeps a stored password unless you change it, reads the configuration back to confirm the repeater kept it, and then offers to restart the repeater, which reads its sensors at start. Repeaters from late September 2026 offer this; an older one says it has no sensor manager.
- **I2C addresses are written like 0x76 and saved as numbers.** Most of the repeater's sensor types cannot read an address saved as text, which is how the repeater's own settings page saves it, and such a sensor is left out when the repeater starts. An address must start with 0x, since a bare 76 could mean two different addresses.
- **Sensor readings get cards of their own on System → Sensors.** Room sensors (BME280, SHTC3, ENS210) show temperature, humidity and pressure in your units. Battery and power boards (INA219, Waveshare UPS HAT D and E, LAFVIN 3S) show the charge, voltage, current, power, whether the pack is charging, a low-cell warning, the time to empty or full and each cell's voltage. The openHop modem's values are grouped into measurements, diagnostics, configuration and status, each in its own unit and with the reason a value is missing. Every card keeps the full list of values the sensor reported.

### Fixed
- **A host-health sensor that cannot collect now shows an error and the reason,** instead of OK with every value as n/a.
- **On a Raspberry Pi the host-health card shows the CPU temperature in its headline,** instead of n/a with the reading only in the full list.

### Under the hood
- The sensor pages are tested against the repeater's own sensor plug-ins running over simulated hardware.

## [0.9.401] - 2026-10-12
### Fixed
- **The live connection no longer retries without end when the repeater refuses it.** Without a valid sign-in, for example after a session expired or a token was revoked, the repeater refused the live packet connection and the console tried again, over and over, never getting through. It now waits until you are signed in, stops after a refusal, and connects again as soon as you sign in or your session is refreshed.

## [0.9.400] - 2026-10-07
### Added
- **A warning across the top of every page when the radio is not working.** When a USB or TCP modem is disconnected, or the radio failed to start, the repeater keeps serving this page and looked healthy while nothing went out on the air. A red strip now says which modem is down and what to check, and clears on its own when it reconnects. Repeaters from October 2026 report this.
- **Modem units can be set up from the console.** The setup form now asks for a USB modem's serial port (with the ports the repeater found) or a TCP modem's host, port and token. It sent none of these before, so a modem unit was set up with no port or host. A repeater that has never been set up now sends the sign-in page to setup, and after saving, setup waits for the repeater to restart and then takes you to sign in. On a repeater that is already set up, the page offers sign-in instead of the form.
- **Setup asks you to confirm the starting TX power,** and says when the chosen preset's region uses wider route hashes, which you then set under Configuration → Operating Mode.

### Fixed
- **Sessions counts who is logged in, not every stored ACL entry.** Repeaters from October 2026 keep ACL entries across restarts, so the "Authenticated" count included grants that had never logged in. It is now "Logged In"; a stored entry shows its advertised name and "Stored · never logged in", and each identity shows its ACL entries against its limit.
- **Removing a client removes it from one ACL only.** Sessions now names the identity, since a hash can match more than one, and the dialog says the entry and its saved permissions go. Removing a client from a room no longer takes the key out of every ACL on the repeater, and a removal the repeater refuses puts the client back in the list.
- **An empty guest password no longer looks locked.** On repeaters from October 2026 it lets anyone log in to the repeater as a guest with a blank password; Sessions now says so.
- **The noise floor no longer mixes two radios.** On a repeater with two radios, the sidebar, Statistics and the map's link budget treated both radios' samples as one series. They now use the default radio's.
- **Radio Hardware shows the pins a radio inherits.** On a multi-radio repeater, a radio whose entry sets only some pins showed the console's defaults for the rest; it now shows the values the repeater actually uses.
- **A KISS modem with no baud rate set shows and saves 115200,** the repeater's own default, instead of 9600.
- **A restart the repeater cannot confirm is waited out, not reported as failed,** and the page no longer reloads while the old service is still shutting down. The terminal's `restart` waits the same way, and its `acl` command tells logged-in clients from ACL entries.

### Under the hood
- A test now fails whenever the openHop Repeater publishes an API path the console neither uses nor explains, so new upstream features show up the day they land. Radio types, hardware defaults and relative times each have one shared implementation.

## [0.9.399] - 2026-10-07
### Added
- **One restart prompt, with a configuration check first.** When you save something the repeater only reads when it starts, a prompt asks whether to restart now. VALIDATE & RESTART has the repeater check its saved configuration first, and it will not restart if that check finds errors: it lists them so the repeater is never taken down with a configuration it cannot start with. Warnings are listed too and need a second press. Then it restarts the service, shows each step with a clock, and reloads the page once the repeater answers again. LATER keeps the change saved for another time. The Radio Hardware, Radio Fabric, Configuration, Observer, CAD Calibration and Backup restore pages all use it; each used to restart in its own way, and none of them checked the configuration or reloaded on its own.

### Fixed
- **A radio save says whether the radio is using the change.** The message used to read "Settings applied and configuration verified", but the check behind "verified" only re-read the saved file and could not see the radio. It now reads "Applied live · saved to disk." or "Saved to disk · restart the repeater to apply." with the reason.
- **Some radio changes now ask for the restart they need.** In three cases the repeater reports a change as applied while the radio keeps its old setting until the service restarts: any frequency, bandwidth, spreading factor, coding rate or TX power change on a USB modem, a TX power change on an SX1262 or CH341 radio, and any change to a radio that is not the default one on a repeater with several. The console now asks for the restart in those cases instead of reporting the change as live.
- **The terminal's `restart` names a permission refusal.** When the repeater's web user is not allowed to restart the service, the command now says so and points at the polkit rule, instead of printing a generic error.

### Under the hood
- The Configuration page's Repeater and Radio modules lost per-field save handlers that could never run, including an unreachable second TX power check.

## [0.9.398] - 2026-10-05
### Fixed
- **Companion channels no longer fill up with `[data 0x…]` rows.** Apps share a channel with people by sending data packets that are not chat, and the Messages screen showed each one as an unread message from "unknown", which on a busy public channel buried the real conversation. These packets are now hidden by default: they leave no row and add nothing to the unread count.
- **Packet detail reads a data packet properly.** The decrypted bytes of a data packet start with the app's identifier and a length, and the dialog showed the whole run as one blob. It now shows the application's name when it is registered (MeshCore Open, Ripple, MCO Advanced, StreamSensor, or Development for the 0xFF00 range) and just the app's own bytes.

### Added
- **A "Show channel data" switch in the companion's Config dialog.** Turn it on to see data packets in channel conversations as `[data <app>] <bytes>` rows, with the application's name when it is registered. The choice is kept per browser.

### Under the hood
- The Packet detail dialog's decryption state is now derived instead of being reset inside effects, and a control-character filter no longer uses a regular expression, which clears six lint errors that were already there.

## [0.9.397] - 2026-10-03
### Fixed
- **A Waev or LetsMesh broker no longer publishes under a leftover custom topic.** The Observer page sent the custom base topic for every broker, although the field only shows for the Custom MQTT format. A value typed there before switching the format replaced the whole topic the broker expects, and the broker refused everything the repeater sent. The topic now goes out only for a Custom MQTT broker.
- **Typing a broker's host no longer sets its JWT audience to the first letter.** The audience followed the host one keystroke at a time and stopped at the first character, so a broker added by hand presented `m` as its audience. Leave the audience blank and the host is used.
- **The Observer page cannot save before its settings have loaded.** Edit Settings opened on an empty form while the repeater's answer was still on its way, and Save then wrote that empty form, dropping every broker. The key now waits for the settings.
- **Saved Observer settings stay on screen.** After a save the page showed the values from before it until the next refresh, and a second Edit and Save sent those old values back. The page re-reads the settings as part of saving.
- **A blank IATA code is refused.** The repeater publishes under a topic that begins with the code, and a broker drops a blank one without a word.
- **Packets heard from an openHop repeater over MQTT keep their real time.** The browser-side MQTT subscriber could not read the repeater's timestamps and stamped every packet with the moment it reached the browser.
- **A broker added to the repeater's configuration as a preset shows on the Observer page.** An entry such as `preset: waev`, the form the repeater's own example file recommends, appeared as a blank broker, and Save refused it as incomplete. The page now lists it as a preset you can keep or remove, and saves it back as it is, so the repeater keeps using the preset's current addresses.
- **A password your browser fills in no longer counts as an unsaved change on the Configuration page.** Browsers put the saved sign-in password into the Password section's Current Password box on their own. The page then asked "Leave unsaved changes?" whenever you moved to another page, and it also held back the default-interface switch and the other sections' apply buttons. Only a new password you type, or its confirmation, counts as a draft now.

### Security
- **Source passwords are no longer saved in the browser.** The MQTT Subscription and External Database sources wrote their passwords to the browser's storage in plain text, where any script on the page could read them, including another plugin's page when the console runs as a plugin. A password now lasts until the page is closed or reloaded, so enter it again after a reload; one an earlier version saved is erased the next time the console opens.

### Under the hood
- Two test files that failed about one run in four now wait for the key calculation they depend on, so the full test run no longer fails at random.

## [0.9.396] - 2026-09-27
### Added
- **Radio Fabric controls in Configuration.** Choose the default radio and select Default, Sticky, or Bridge routing. Repeat on ingress and transmission of locally originated packets on both radios appear when the repeater reports support; both require exactly two radios, and ingress repeat also requires Bridge routing.
- **Raw repeater commands from the terminal.** Use `cli <command>` to send a command and read the repeater's own reply, including commands that otherwise have a dedicated console display. Command lookup, help, and autocomplete include the repeater command families, with unavailable Linux commands and conditional region support identified.
- **Per-radio airtime in Statistics.** Choose Airtime → Trend to view the repeater's estimated receive and transmit airtime for all radios or one radio. The report counts separate physical transmissions when a relay leaves through both radios, and identifies missing attribution or incomplete radio profiles.

### Changed
- **Configuration is easier to navigate on a phone.** Search, section actions, the selected device and radio, and the last synchronization time share a compact header. All nine configuration destinations remain available, with a section index, readable labels, wrapping summaries, larger controls, and visible keyboard focus.
- **Review a module's changes before applying them.** Editors show original values and the number of unsaved changes, with explicit Apply and Discard actions. Inline validation identifies the field that needs attention, while standalone settings retain their individual save controls.
- **Radio Fabric shows the route being programmed.** Its instrument readout brings the default radio, routing mode, ingress repeat, and originated-packet behavior together, with distinct draft, saving, error, and restart states. Saving and restarting remain separate actions; the title, search badge, and status also fit narrow screens.
- **Changing the default web interface requires an explicit Apply.** Selecting an interface stages the choice; **Set as default interface** applies and verifies it. The current page stays open, unavailable choices cannot be applied, and failed selections remain available to retry.
- **Disruptive configuration changes explain their consequences.** Disabling forwarding, airtime enforcement, advert protection, or flood-loop detection, allowing other browser origins, and increasing transmit power require confirmation. Pending edits and requests prevent conflicting actions.
- **Update status says what is actually known.** The update panel distinguishes unchecked, stale, failed, and current results and shows when the last check ran. Stable and Development remain available, with other branches under the advanced controls.

### Fixed
- **Drafts survive status refreshes, collapsing a card, and changing or clearing a search.** Clicking outside a modified stealth location also keeps its draft; leaving the page warns about unsaved edits, and pending writes must finish before navigation or restart. A failed save keeps the entered values available to correct or retry.
- **Search opens the setting it finds.** Results name matching sections and reveal matching fields, including advanced advert controls. Clearing a search restores disclosure state while keeping active drafts visible, including cards that started collapsed on a phone; keyboard activation of card actions works correctly.
- **Settings stay attached to the device and radio being edited.** Apply checks the captured target and current configuration before writing and verifies the result afterward. A changed device, missing radio, changed topology, or conflicting setting keeps the draft open instead of applying it to a different target.
- **Save feedback distinguishes configuration, disk storage, and live behavior.** A matching configured value no longer turns an explicit rejection or failed disk write into success. Restart requirements and unconfirmed outcomes remain visible, failed writes can be retried even when values already match, and standalone fields retain the returned receipt after their editor closes.
- **Numeric edits no longer conflict solely because of formatting.** Equivalent values such as `434.0` and `434.000` compare as the same number. Empty, non-finite, out-of-range, and invalid-step values are rejected before saving; supported fractional advert settings retain their precision.
- **Radio Hardware preserves the rest of the radio stack.** Hardware changes use a fresh configuration while retaining other radios and existing backend details. An untouched hidden modem token stays unchanged, clearing it is explicit, and an empty optional enable-pin list no longer becomes GPIO 0.
- **Protection controls retain actionable failures.** Advert presets, flood-loop modes, and Auto-Configure verify the requested configuration and keep errors or restart notices visible. Analysis and Apply remain tied to the same device, and failed operations can be retried without dismissing their results.
- **Configuration switches cannot start overlapping requests.** Failed or uncertain forwarding, duty-cycle, and browser-origin changes remain visible until resolved. Updating the airtime limit preserves the current enforcement setting, and older wrapped numeric values are read correctly.
- **Token management separates unsupported features from connection failures.** Failed token loading offers a retry instead of an empty list, repeated create or revoke actions are blocked while a request is pending, and failed clipboard copying leaves the new token available for manual copying.
- **Password changes cannot remain pending indefinitely.** The request has a deadline covering both the response and its body. An incorrect current password preserves the session and entered fields, while a timeout explains that the outcome may need checking.
- **Software update controls recover after temporary status failures.** A failed initial request no longer permanently hides the panel, later checks can recover it, and late responses cannot revive an abandoned request. The existing installation flow and channel choices remain available.
- **Configuration imports report failed disk writes.** Backup restore recognizes both supported receipt shapes and reports when configuration was accepted in memory but could not be stored, including restart information.
- **Terminal settings use the repeater's actual command handling.** `get/set af` controls airtime factor independently of transmit delay. Advanced acknowledgement, interference-threshold, and automatic-gain-control settings use the repeater command endpoint; an error inside a successful HTTP response is treated as failure, and `clock` reads repeater time rather than browser time.
- **Terminal radio setters keep their multi-radio behavior.** `set tx`, `set freq`, `set bw`, `set sf`, and `set cr` retain the radio configuration endpoint, which resolves the Fabric default radio on current upstream Development; older backends may update only shared defaults. Raw `cli set ...` and the full `set radio ...` command retain the repeater's shared-default behavior, which explicit per-radio settings can override.
- **Terminal command routing preserves local tools.** `clear stats` reaches the repeater instead of clearing the screen, while `clear` and packet capture keep their existing behavior; ordinary `advert` commands still wait for send confirmation or failure. Password-changing commands are excluded from command recall history, unsupported commands such as `setperm` are labelled honestly, and `cli advert` shows the raw repeater reply.
- **Airtime charts include silent periods.** Quiet buckets contribute zero airtime to the line and its average, and a partial selection does not inflate a full server bucket's utilization. Invalid multi-radio reports are rejected, and a failed refresh labels the last available report instead of presenting it as current.
- **Live airtime remains readable as packets arrive.** Moving live windows no longer start a request and clear the report for every incoming packet. Explicit historical selections keep their exact bounds, while device or radio-profile changes invalidate old results.

### Compatibility and distribution
- **New releases use the waev:outpost plugin channel.** In the built-in Repeater Frontend, open **System → Plugins → Catalogue**, find **waev:outpost**, and press **Install**. Catalogue installation enables it automatically; open the plugin once **UI READY** is shown. The standalone `pymc_console-dist` distribution is retired at `v0.9.394`, with its existing downloads retained and plugin migration instructions left for current users.
- **Choose the default interface on its configuration page.** In the built-in Repeater Frontend, use **System → Configuration → Access → Web Options → Web Frontend**. In waev:outpost, use **Configuration → Web Frontend**, then **Set as default interface**. Selecting the plugin changes the web interface without replacing repeater configuration, radio settings, or credentials.
- **Catalogue and wheel installs have different update paths.** Approved catalogue releases can be installed through the repeater's plugin update controls or waev:outpost's update notice. A manually uploaded wheel may lack catalogue update tracking; upload a newer wheel again, or install through the catalogue. A published wheel may appear before catalogue approval reaches the plugin list.
- **Fabric controls follow the connected repeater's capabilities.** Older multi-radio repeaters keep the routing controls they support without receiving newer fan-out fields. Fabric configuration requires a repeater restart before the running radio stack adopts it; the console does not restart or reload automatically.
- **Terminal support comes from the connected repeater.** Shared commands require its authenticated command endpoint; exposing a command in help does not implement it on Linux. Existing structured setters retain transmit-delay factors 0–5, nonnegative receive-delay values, local advert intervals 0 or 1–10080 minutes, and flood advert intervals 0 or 3–168 hours, with their backend validation and restart feedback. Raw `cli set ...` uses the repeater command grammar and can have narrower ranges.
- **Airtime is an estimate, not a physical utilization measurement.** Multi-radio Trend requires an attributed report and uses current radio profiles; the combined sum can exceed 100%. Device or node filters cannot be applied to that report, and other packet-type airtime views remain estimates from loaded packets. Older single-radio endpoints receive the configured profile; an absent endpoint uses an explicitly labelled loaded-packet fallback. Multi-radio stacks never silently fall back to a single-radio total.
- **Under the hood.** Shared editor state, save receipts, numeric readers, update status, and hardware payload construction have been consolidated and covered by regression tests. Development builds also include a synthetic two-radio Fabric and airtime preview; preview saves remain local and never configure or restart a repeater.

## [0.9.395] - 2026-09-18
### Fixed
- **Saving a stealth location works again.** Pressing the save tick on the Stealth Location panel discarded what you typed, and both coordinate fields went back to reading "Not set". The panel treated its own save key as a press outside itself and abandoned the edit before the key could act, so there was no way to store a stealth location at all. Your coordinates are saved and switched on as soon as you press it.
- **Selecting text in a coordinate field no longer cancels the edit.** Dragging across a field and releasing outside it used to throw the entry away.

### Added
- **Enter saves, Escape cancels.** Both coordinate fields now respond to the keyboard, so you never depend on hitting the right key with a pointer.

## [0.9.394] - 2026-09-17
### Added
- **Set a companion's Path Hash Size from the console.** Each companion the repeater hosts stamps its outgoing paths with 1-, 2- or 3-byte route hashes, and until now only a phone app could change that. Open the companion's Edit dialog (the pencil in Messages → CONFIG) or the new Configuration → Companion Devices page and press the width you want. Leaving 1-byte asks you to confirm first, because older repeaters cannot forward wider hashes; a line under the keys shows the command being sent and the companion accepting it, and the next message you send prints the new width on its row.
- **Companion Devices page.** A home in the Configuration workspace for the settings that live on each companion itself, shown as an instrument in the same style as Regions Management. Pick a companion, connect, and set.

### Changed
- **The repeater's own Path Hash Size field now says whose radio it is.** It sets the repeater's width only; each companion has its own, and the two never affect each other. Dropdown settings across Configuration can now carry a help note and an info tooltip.

### Fixed
- **Moving between Messages, Regions Management and Companion Devices no longer drops the companion link.** The link was torn down and reopened on every move, and the repeater briefly reported the console's own previous session as "another client". The link now stays up across all companion pages.
- **Manual paths at 2- and 3-byte widths.** The contact path editor accepted only 1-byte hops and could mis-encode a path on a companion set to a wider hash. Each hop can now be 2, 4 or 6 hex characters, all the same width, and the path is sent at the width you typed.
- **Bot path and test reports on wider hashes.** HOWL bot replies with 2- or 3-byte route hashes were read as the wrong hops; they now parse whole.

## [0.9.393] - 2026-09-14
### Fixed
- refine regions hardware and screen hierarchy

## [0.9.392] - 2026-09-14
### Added
- **Regions have their own management page.** Review nearby repeaters' saved region reports, add regions, and manage repeater forwarding rules and companion scope settings from one place. Discovery requires an explicit repeater selection before Scan is enabled; querying all nearby repeaters is an opt-in choice with an airtime warning.

### Changed
- **Region controls fit the available panel width.** Saved-report counts share one row, default-scope actions sit beside their selector when space allows, and companion scope summaries sit side by side on wider panels. The discovery instrument uses a compact hardware face and ribbon connection to the settings below.
- **Companion selectors preserve device names.** Names keep their original case and characters rather than being shortened into uppercase hardware labels.
- **Message region labels distinguish intent from delivery.** Labels describe the requested region or locally known settings, without claiming that radio coverage or the packet's actual scope was verified.

### Fixed
- **Failed browser-storage resets remain visible.** If saved channel-region settings cannot be cleared, the console reports the failure instead of pretending the reset succeeded.

---

## [0.9.391] - 2026-09-14
### Added
- **Per-channel region overrides work now.** Sending one message to a named region, without changing the region your node is otherwise on, needed matching support in openHop Core. That has shipped, so a repeater running the current Core can do it and the console will use it. The console checks each connection and says so plainly when a repeater is too old, rather than sending the message somewhere you did not name.
- **A message sent to a region says so plainly.** A message you sent under a per-channel region override now carries a filled tag naming that region, the same solid lit cell the unread counts use, instead of a line of dim text beside the delivery marks. It went somewhere other than your node's usual region, and that is the one thing about it worth not missing.

### Fixed
- **The message counter knows a region override costs room.** A message sent to a named region carries that region's key, which leaves seven fewer bytes for your text than an ordinary channel message. If your node's name was four characters or shorter, the composer would let you write past what such a message can carry and the send would then fail. The counter now stops the draft at the real wall.
- **A channel region keeps the capitals you typed.** Typing `#USA` as a per-channel region used to save and send it as `#usa`. Those are two different regions on the mesh, and they reach different people, so the console was quietly moving your messages somewhere you had not asked for. Regions now keep their case exactly as entered, and `#USA` and `#usa` can both sit in your saved list as the separate regions they are. Regions you saved before this are unchanged, in the lowercase form the list has been showing you; add the capitalised name as a new entry if that is the one you meant. A region name is still letters, digits and hyphens only, and a lookalike letter from another alphabet is still refused.

### Changed
- **A region now travels as its key rather than its name.** The agreed format for this changed while the feature was being built on both sides, and the message now carries the region's key. That is what makes the capitals above matter. The console asks each repeater which version of the format it speaks and refuses to send an override to one that answers anything else, so a mismatch leaves the feature unavailable rather than delivering to the wrong region.

---

## [0.9.390] - 2026-09-11
### Added
- **Messages on a phone: one list at a time.** The roster page used to stand channels and contacts side by side, each half a screen wide, which left neither wide enough to read a name. Now they stack: channels open to the full height and contacts folds to a single row under them that names it, shows how many of its conversations have something unread, and opens with a tap; opening contacts folds channels to its own row at the top the same way. Channels is open every time you arrive. The swap moves like a machine: the two screens trade heights in one short travel of eight detents that come closer as it ends, so the door slides with a mechanism's cadence and stops dead, and with your system set to reduce motion it cuts straight to the new state. On a desktop the three columns and the contacts fold to its icon column are unchanged.
- **Unread counts you can see.** In the Messages rosters the unread count is a lit cell now, the number in the panel's black on the display's own colour, at the right of the name, and a channel or contact with anything unread prints its name in the heavier weight. It was a faint grey chip that read as furniture. The count is part of the row itself, so tapping it opens the conversation rather than the remove key that used to share its spot, and every row reserves one piece at the end of its name line for it, flush with the head's keys, holding the count and, on a touch screen, the chevron under it, so the counts line up on one edge and nothing runs under them (the remove and options keys no longer take a track of their own; on a pointer screen they appear over that piece under the hand): a long channel name is cut with an ellipsis instead of spilling over, the preview line under the name runs the row's full width, and the Public channel's radio settings (frequency, spreading factor, bandwidth) move to a line of their own under the name, so Public runs three lines where the others run two. That line always stays one line: as the roster narrows the three chips take a smaller cut, and narrower still only the frequency prints. On a touch screen every roster row also ends in a small chevron, the way a phone's settings list says a row opens something, and a row with something unread draws its chevron heavier and brighter to say the same thing as its count: tap here.

### Changed
- **The companion keys carry the radio's full name.** The keys that pick which companion radio the console is holding were one narrow cap each and cut a name to a letter or three; they are three units wide now, about eighteen letters, and the row of them breaks onto a second row instead of running off the plate when there are more than two. On a phone the keys shrink a little together so the row still fits.
- **The bank's tallies stand as the screens do.** Channels before contacts, matching the channels screen at the left and the contacts screen at the right below them.
- **A shorter bank on a phone.** The monitor drops its three lamps there and prints two lines, the packet type and its channel on the first and the message under them, and shares the last row with the RF bar, monitor at the left and bar at the right, so the bank stays three rows tall with the wider keys.

---

## [0.9.389] - 2026-09-07
### Added
- **The console can hand the repeater's front door to the plugin.** Configuration → Web Frontend now lists every interface the repeater can serve at its root: the repeater's own, the hand-installed copy under /opt, and the waev:outpost plugin, each with its version. Pick one and the repeater switches at once, no restart. On a repeater that cannot list them yet, the two older choices remain.
- **One question after installing the plugin.** When the waev:outpost plugin finishes installing from the Plugins page, a small plate asks whether to make it your default experience. Yes makes the repeater serve it at the root and takes you there; No leaves things as they are. The choice stays under Configuration → Web Frontend.
### Changed
- **The hand-installed copy is marked as retiring.** Its row in Web Frontend carries an amber DEPRECATED tag and says plainly that the files under /opt and the pymc_console-dist repository will stop receiving releases, and that the plugin is the way forward.
- **The README leads with the plugin.** Install from the repeater's Plugins page in three presses, and let it update itself; the hand install is documented as the fallback.

## [0.9.388] - 2026-09-07
### Fixed
- **The console notices its own update.** The repeater's plugin manager keeps a ten-minute copy of the catalogue, and the console's timed checks were reading that copy, so a new release only showed after pressing refresh on the Plugins page. Every check now asks for a fresh catalogue, so the yellow pill and What's new light up on their own within a few seconds of the console settling and every half hour after.
- **The page reloads when the install finishes.** The console used to wait for its own request to answer before reloading, and on a real repeater that answer could arrive late or not at all. It now reloads the moment the repeater's progress stream reports the install complete, whatever the request is doing.

## [0.9.387] - 2026-09-07
### Added
- **A CHECK key in What's new.** When no newer console is known, the reader shows a small plate with a lamp, a readout saying what the last check found (NOT CHECKED, CHECKING, UP TO DATE, CHECK FAILED, or NO CATALOGUE on a repeater that cannot be asked), the running version, and one CHECK key that asks right away.
### Changed
- **Link health opens in a few seconds instead of fifteen.** The desk fetches its link histories four at a time rather than one after another with a pause between each. A week of 117 links that took about 15 seconds now lands in under 3.
- **The week view asks the repeater to summarise.** From a day up, the desk asks for ten-minute summaries of each link; a repeater that does not yet offer them (openHop Repeater before the summaries land) answers as before and the desk carries on with rows.
- **The update check runs once the console has settled.** Instead of a fixed minute after start, the first check runs a few seconds after the first stats are in and no history is loading, with the minute kept only as a ceiling.
### Fixed
- **Packet decoders on history work again without a repeater change.** Advert senders, names and locations, channel text, and control packets are now read from the payload the repeater already sends with every packet list, so the decoders fill in for history even though the repeater stopped sending whole frames in April. The console also no longer asks the repeater for frames it does not have, which removes one failed request per session.

## [0.9.386] - 2026-09-07
### Added
- **Every console learns about its own update.** The plugin build is recognised by how it was built, so a repeater that serves it as its main page at the root now checks the plugin catalogue and installs from What's new like any other plugin install. The standalone install, put in place with manage.sh, now reads the console's public release feed from your browser once a minute after start and every half hour; when a newer release is out, the version pill turns yellow and What's new names the release with a NOTES key and says that manage.sh upgrade on the repeater is the way to get it. A browser without internet sees nothing.
### Changed
- **The plugin card's keys are in two gangs.** What moves a plugin forward, install, update, open, restart, stands at the left; disable or enable and remove share one well at the right under MANAGE. The update key is blue with a download glyph that breathes in the cap's own light until it is pressed, and the console's own card no longer offers Open, since that page is the one you are reading. Wells are exactly as wide as their keys.
- **A blinking keycap legend breathes** over a slow 2.8-second cycle instead of flashing every half second.

## [0.9.385] - 2026-09-07
### Changed
- **The screens ship in phosphor green.** The display ink's default moves from the warm near-white to a green at hue 141, half saturation, brightness 94. If you never touched the three colour knobs on the Messages page, your screens follow the new default; if you only dimmed them, the dimming is kept and the ink changes; if you turned the hue or saturation by even one step, nothing changes for you. The reset key returns to the green.
- **A newer console is announced in yellow.** The version pill in the header turns the indicator yellow with a pulsing lamp when a newer waev:outpost is in the repeater's catalogue. Green read as a go; a pending update is a warning.
### Fixed
- **The console's own update check waits a minute after startup** and is skipped while the tab is hidden, so on a repeater without internet the thirty-second catalogue timeout never sits inside the first burst of requests that loads a page.

## [0.9.384] - 2026-09-06
### Changed
- **The update module is a proper instrument.** The notice in What's new is now a fastened plate: a lit band with a NEW lamp, an annunciator that reads UPDATE READY, INSTALLING, RELOADING, FAILED or STILL WORKING, and a version window; a screen that names the release in the reading face; and two keys in one well, NOTES to open the release and UPDATE to install it. While it installs, the screen lists the three steps with a clock beside the one in progress, and when the repeater streams its installer's output (a change proposed to openHop Repeater, pull request 445) the last five lines print under the steps as they arrive.
- **A slow install is no longer called a failure.** The console now waits as long as the repeater does for an install, fifteen minutes rather than three. If it still runs out of patience the module says STILL WORKING with an amber lamp and offers to reload the page, and if the repeater's stream is open and reports the install finished, the page reloads on its own.
### Fixed
- **Bold lead-ins and code in the release notes render as such**, and pip's indentation is kept in the installer's lines.

## [0.9.383] - 2026-09-06
### Added
- **The console tells you when a newer console is ready, and installs it.** Running as the openHop plugin, the console checks the repeater's plugin catalogue for a newer waev:outpost at start and every half hour. When one is there, the version pill in the header turns green with a pulsing lamp, and What's new opens on an update module: the release and the version change on a lit band, an explanation on the screen, and two keys, NOTES to open the release and UPDATE to install it on the repeater and reload this page into the new version. While it installs, the screen lists the three steps with a clock beside the one in progress; a failure shows the repeater's own words and the key reads RETRY. The console installed from an archive is not a plugin, so it keeps its usual path and shows none of this.
### Fixed
- **Release notes print their bold lead-ins as bold.** What's new used to show the asterisks around them.

## [0.9.382] - 2026-09-06
### Fixed
- **The packet detail's byte breakdown is back.** Newer repeater builds no longer include a packet's raw bytes in the packet lists, so a packet that arrived while the console was on another page opened to an empty left column. The console now fetches the bytes for any packet it opens without them, once per packet, and says so plainly if the repeater no longer has them either.
- **Packet history keeps its decoders.** The console asks the repeater's packet lists to include each packet's raw bytes, which restores sender resolution for adverts, trace signal paths and channel decryption on history loaded after a page reload. A repeater without that option answers once and is not asked again, so older builds lose nothing. This pairs with a change proposed to openHop Repeater (pull request 444); until it is installed the console behaves as before.

## [0.9.381] - 2026-09-05
### Added
- **A plugin browser and installer.** Configuration has a Plugins tab. It shows the openHop plugin catalogue and whatever is installed on the repeater as one rack of modules, each in the console's instrument grammar: a fastened plate carrying a screen with the plugin's picture and its category burned into the corner, a display printing its name, id and description, three pilot lamps (power, service, page) with a state annunciator and a version window, and the actions its state allows as keycaps under a printed bracket. The console you are reading marks its own module with a red tape. Install or update from the catalogue, enable or disable, restart a stopped service, open an application plugin's own page, or remove one after a confirm. A key in the header installs a wheel file from your computer. A filter narrows the roll, and a tally counts plugins, installs and updates.
- **Pictures that fit whatever a plugin brings.** Every card has one 16:9 frame. A share card fills it; a square icon stands centred on a field made of its own colours; a plugin with no picture prints its initials. The frame decides from the picture's own proportions when it loads, so a new plugin looks right without anyone declaring how.
- **Says what the repeater can do.** On a repeater from before the plugin manager the tab says so. On a repeater whose plugin manager service is not running it says that instead, with what to do about it.

- **The sidebar's controls as hardware.** The block at the foot of the sidebar is one fastened plate. Its top row is the front of a drawer: an illuminated pushbutton switch in the style of a tape transport's, CONTROLS printed on its lens. Pressing the switch lights it and slides a tray up from behind the plate carrying the advert keys (FLOOD and DIRECT, their pilot lenses blinking while an advert is on the air), the repeater mode as three latching keys (FWD, MON, NO TX) instead of a key that cycles, and the airtime limit as a key beside its percentage, all on one three-column grid. Pushing the front lowers the tray back in. Sessions and the noise floor read on seven-segment dies, the noise floor's samples draw as a scatter of readings on an LED screen the way the statistics page draws them, and the repeater's version prints in a pixel window that copies on a press or, when an update is ready, opens the updater. The noise floor now reads on every page rather than only the dashboard, map and statistics.

### Compatibility
- Needs an openHop Repeater from September 2026 or newer for the plugin manager; older repeaters get the notice above and nothing else changes. No repeater database change and no schema migration.

## [0.9.380] - 2026-09-05
### Added
- **The link scope shows one link at a time when you ask.** Choose a link and the scope draws that link alone, its ray and its peer, with everything else hidden. Press the same marker again, press empty glass, press anywhere on the plate that is not a control, or press the CLEAR key that appears at the right end of the scope's head band, and every link comes back.
- **Keys press down.** Every key in the console, keycaps, toggle keys and the round push buttons, drops one pixel in its frame as its face darkens under the finger and comes back up on release.

### Changed
- **The scope is centred on its glass.** Its head band no longer takes a row of the screen, so the drawing sits at the glass's middle instead of hanging low.
- **The glass falls off on every edge.** The tube's darkening at the left and right edges of reflective screens is half again as strong, and the top and bottom now fall off the same way, so the map, the terminal, the scope and the history strip read as a tube turning away on all four sides.

### Fixed
- **A hard line inside every screen edge is gone.** The room reflection every screen carries had a transparent margin and then an abrupt step a few pixels in from each edge, which stretched onto the glass as a visible line. The reflection now stretches from inside that border, so it meets the edge smoothly and keeps its soft dark rim.

### Under the hood
- Catalogue proposals for the openHop plugin catalogue are published through a scoped, short-lived GitHub App token instead of a personal token, attributed to the publishing bot, and opened ready for the catalogue's own certification to decide merging (contributed by yellowcooln).

### Compatibility
- No repeater database change and no schema migration.

## [0.9.379] - 2026-09-05
### Added
- **CAD Calibration has a front door.** It is a tab in the Configuration workspace, a key beside the LoRa parameters on the Radio Hardware page, and it carries a RADIO key back. It was reachable only by typing its address.
- **From a node to its link.** A node heard first-hand shows a Link history link in its map popup that opens Link Health on that node's link.
- **Statistics opens where you left it.** The sidebar's Statistics entry opens the statistics screen you last had open, and Link Health the first time; the workspace's tabs now read Link Health, Statistics, RF Health.
- **Neighbour Links is an instrument now: the Link Desk.** One plate built like the Messages companion's. Across the top, the tallies and the two controls that govern everything, the time window and what counts as active, as readouts and keys seated in the plate. Below them three columns: a roster that turns pages beside a bridge of LED meters, one meter lit to each listed link's RX score, with a draggable seam beside it; a framed module with its own screws that stacks whose link it is above a square scope on the map's reflective glass, which draws every link as a ray to its peer's bearing and distance, bright by its RX score; and a column of seven-segment readouts with a three-row screen of the links the scope cannot place under it, paging with its own keys, the plate's model print, a fine wireframe globe reading LINKMATE 2700, and the replay transport at the foot, clock, scrub fader, then the keys. Across the whole width under the three columns runs the RX history as a strip chart. Every screen's own controls (the roster's order and pages, the scope's range rings, ghosts and glare, the strip's metric) are a gang of keys in a well beside that screen, the gangs at the columns' feet all on one line, and nothing on the desk truncates its label. With no link selected the module's top line gives the neighbourhood's reach, its nearest and farthest placed peers, and the readouts read the totals. The roster's hover and open-row states are the Messages screen's, shared by every list printed on a screen. Nothing you came for is below the fold.
- **The desk replays the day.** Play, scrub or step through the window at ×10, ×60 or ×300, or press and drag on the history chart itself, on touch as well, and watch the links come and go: a ray fades with the silence since a peer was last heard, goes hollow and dashed when the peer is overdue against its own rhythm, and becomes a dim ghost past the active window. The history strip carries a playhead and dims what has not happened yet.
- **Shared hashes and unplaced peers are shown, not guessed.** A one-byte hash several neighbours share is drawn as an arc across their bearings with a count. The selected link's screen says so in plain words, lists the repeaters that share it with their distance and direction, and lets you pin the link to one of them. Links with no positioned neighbour are listed on the same screen as the shared hashes, under the readouts, still selectable. A repeater without a position gets the links spaced on a ring instead.
- **Every breakpoint has its own layout.** Three columns over the history strip on a wide screen, the roster beside the scope with the strip and the readouts below on a laptop, one column on a tablet and a phone, where choosing a link brings the scope into view.
- **Repeaters only.** A link is placed on the scope only against neighbours the repeater knows to be repeaters; a hash carried by companions alone is left out and counted, so the desk shows the repeater's links to other repeaters.
- **Point at anything on the scope.** A range-finder's brackets frame the marker under the pointer and a readout stands beside it: the peer, its range and bearing, its RX score, RSSI and SNR at the moment shown, when it was last heard and how many samples the repeater holds. Point at a ray and it lights up with a line explaining what it encodes, its length the range, its brightness the RX score dimmed by the silence since the peer was heard, dashed when overdue. Point at an arc and it explains the shared hash, names the repeaters it spans and their bearings, and says how to pin one. Point at the history strip and a cursor line follows the pointer while a readout in the strip's top-right corner gives the nearest observation's time and values; at rest the same corner carries the legend, so the strip has no head line and its picture takes the whole screen. The console's loading line runs along the desk's top edge while link histories are still arriving.

### Changed
- **Coloured keys print in white.** Every red, blue and amber key in the console (the map's view keys, the Messages companion's bank, the confirm dialogs, the Link Desk's Play key and its 7D and 1H presets) carries white lettering instead of black. The faces are dark enough that black read at two or three to one; white reads at six to nine.

### Fixed
- **Seven-segment readouts keep their width.** In a narrow rack a readout's digits were squeezed and clipped; the window now stays as wide as its digits need and the label beside it wraps instead.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.378] - 2026-09-05
### Added
- **Neighbour Links page.** Under Statistics: every peer the repeater hears directly, with how many packets it heard and how many were repeats, when it was last heard, and its smoothed RSSI, SNR and RX score. Pick a link for its history over the last hour to seven days on three LED screens, each packet a point where it was heard, with the repeater's own smoothing drawn through. Needs a repeater from August 2026; older ones show a note.
- **Direct adverts.** A Direct key beside Send Advert reaches only the neighbours that hear this repeater first-hand; the terminal takes `advert direct`. The Configuration page gains a Direct Advert Interval field and room servers gain both interval fields, shown only when the repeater supports them.
- **TX power checklist.** Raising TX power pauses on a short checklist (antenna, regional limit, duty cycle, supply, neighbours) before it applies. Lowering it applies at once.
- **Discovered regions and a node's scopes.** The Regions module lists the regions neighbours say they serve, with a count and a plus to add one. A node's map popup shows the regions it reports and an ask-now key.
- **MQTT neighbours table.** The MQTT page shows the publication's phase, next run, interval and last publish, with a Publish now key and a per-broker Publish neighbours table switch.
- **Manual CAD check.** The CAD Calibration page runs eight live detections at the current thresholds, or at a sweep's best, and prints the rate.
- **Terminal search.** A search key on the terminal: type to find in the output, Enter for the next match, Shift+Enter for the previous, Escape to close.
- **Multi-radio selector.** On a repeater with several radios, a Radio selector on the Configuration page's Radio module and the Radio Hardware page picks which one is edited; the others are left as they are.
- **Reduce-glare key.** In the map's View gang: every screen in the console drops to the matte level the chat screens use, in one half-second fade, and the choice is remembered. If your system reduces transparency, the glass comes off entirely.
- **A face on the map's screen.** A faint graph-paper grid fixed to the glass with a gentle barrel bow, shown on its own while the map loads or when no contact has a position.
- **Modes band as a corner sheet.** Deep Analysis and Live Trace sit in a small ringed sheet at the top-left of the screen; the position readout rises level with it.
- **Keys spring back.** Mode keys (3D terrain, light basemap, reduce glare, the class selectors, the companion's round keys) depress only under your finger; the lamp says the mode is on.
- **Edge shading on the map.** A soft second shading from the left and right edges, deepest at the corners, that fades with the rest under reduce-glare.
- **Cleaner, sharper glass.** The reflection is dithered against banding, the room behind it is stored losslessly, and it is drawn at up to 3× device pixels, all paid once when the glass is baked.
- **The companion's screens on the same glass.** Their faint room reflection is baked with the edge lamps, so the panels read as smooth black glass instead of blotches.
- **One glass for every screen.** The map's picture screen is the reflective kind; the chat panels, the I/O charts, the terminal, the logs and every other flat screen are the matte kind. Each housing mounts its own glass, so no screen draws its own lamps or sheen.
- **The terminal on a tube.** Its screen takes the reflective glass; the command line and foot sit on the plate under the bezel, outside the glass; the header bank is the compact height.
- **A terminal greeting.** WELCOME / EXPLORER in a block-and-shadow face, drawn in letter by letter with a scanline and a sheen, then held in the shell's green. Printed straight away with reduced motion on.
- **The openhop egg.** Type `openhop` (or `bunny`) at the prompt: the screen shimmers away pixel by pixel, a dithered rabbit hops across the bare glass, and the screen comes back exactly as it was. Ctrl+C ends it early.
- **A larger map key.** The legend along the bottom edge prints at the pixel face's own 16px; its group titles step down so the entries carry the line.

### Changed
- **Live log stream.** The Logs page listens to the repeater's log stream, so a line appears the moment it is written instead of on the next two-second poll. A repeater without the stream is polled as before.

### Fixed
- **The map is quiet when idle.** A layer-ordering step after every style change repainted the map at the display's full frame rate with nobody touching it; it now moves only layers that are out of place, and an idle map shows zero frames.
- **Terrain sampling stays out of the way.** The one-time elevation sampling after the map loads runs in the browser's idle time, stops if the map closes, and switches terrain back off when done instead of leaving it rendering.
- **Firefox veil.** With fingerprinting resistance on, the map was covered by a grey veil because the glass was read back from an image; it is drawn in place now and looks the same either way.
- **Safari reflection.** The reflection was a quarter dimmer and uneven on Safari; it now matches Chrome and Firefox.

### Compatibility
- No repeater database change and no schema migration. Every addition hides itself on a repeater that does not have the feature; nothing here changes what an older repeater is asked.
- Under the hood: the glass is baked with plain canvas drawing on every browser, each bake recorded as a `tui-glass-bake` performance measure, once at mount and once after a resize settles.

## [0.9.377] - 2026-09-04
### Fixed
- When the repeater is set to use the waev:outpost plugin as its main web interface, the page came up blank at the root address; only the longer `/plugins/waev.outpost/` address worked. The console now works at both, and deep links such as `/system/logs` work at both too. Nothing about the plugin package's layout or the repeater's settings changed.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.376] - 2026-09-04
### Changed
- The LUM knob on the companion plate reaches further. Up to 90 it does what it always did: it dims every screen together, from a floor you can still read up to full brightness. From 90 to 100 the screens stay where they are and only the text brightens, from the warm near-white the console ships with all the way to pure white at the top, for anyone who needs the most contrast the display has. The console ships at 90, which looks exactly as it did before, and a saved knob setting is carried over so nothing changes until you turn it.

### Compatibility
- No repeater database change and no schema migration.
- Under the hood: the check that ran after each plugin release was asking for a value that does not exist and failed every time even though the release had been published; it is fixed. A release now proposes itself to the plugin catalogue as long as its package was published, even if a check after that fails.

## [0.9.375] - 2026-09-04
### Added
- A rabbit drifts across the top-right corner of the login page's star field: in from above, a slow arc down and to the right, out through the right edge, rolling gently as it goes. It is in view for exactly the eight seconds of its clip, which starts on its first frame the instant the rabbit's first pixel appears and ends on its last frame as the last pixel leaves; then a long quiet before it comes by again. Safari gets its own copy of the clip, because it cannot play the transparent format the other browsers use. With reduced motion turned on there is no rabbit.
- Each release now proposes itself to the openHop plugin catalogue. After the plugin package is published, a workflow downloads it again, verifies it, and opens a draft pull request in the catalogue for a person to approve; nothing is approved automatically. Published plugin versions are kept rather than replaced, so a version the catalogue points at stays installable.
- A release can be sent to one public repository only, with `./release.sh "…" --targets=plugin` or `--targets=console`. The next plain release publishes to both again.

### Changed
- The product is written `waev:outpost` everywhere you read it: the browser tab, the terminal, the installer's messages, the Configuration page's frontend card, and the documentation. The install paths, archive names, and stored settings keep their old names so existing installs keep working.
- On a desktop screen the top of the sidebar is laid on a grid: the version chip and the small keys in one row, the waev wordmark under them standing on the same baseline as the page title, the Outpost paint hung under the wordmark across the column, and the first navigation entry level with the first row of the page.
- The README opens with the waev:outpost card.

### Compatibility
- No repeater database change and no schema migration.
- The release archives and the plugin package are about six megabytes larger than before: the two copies of the rabbit's clip.

## [0.9.374] - 2026-09-04
### Added
- The console can now be installed as a plugin of the openHop Repeater, alongside the repeater's own dashboard instead of replacing it. Each release now publishes a plugin package (a Python wheel) to a second repository, [waev-outpost-plugin](https://github.com/Treehouse-00/waev-outpost-plugin). Upload it on the repeater's System → Plugins page, enable it, and the console opens at `/plugins/waev.outpost/`. The repeater's plugin update check reads that repository, so later versions can be approved from the same page. The existing install through `manage.sh` is unchanged.

### Changed
- The login page shows the waev:outpost mark over a field of stars, with the username and password floating in front of it and an ENGAGE plate in place of the Continue button; the plate blinks while a login is ready to send and presses when you send it. The page follows the mouse, or the phone's tilt, with a slow drift. The header carries the Waev logo and the Outpost paint, and on a phone the Waev logo moves into the menu shelf. The loading indicator is a thin lit line along the bottom edge of the header, and the same line reports the packet history load in the sidebar; the ring around the packets chart is gone.

### Compatibility
- No repeater database change and no schema migration.
- This version was published only to the plugin repository, to prove the new lane. The `manage.sh` install path still serves 0.9.373 and picks up the next release.

## [0.9.373] - 2026-09-03
### Changed
- The channels, chat and contacts screens have their glass back. It was dropped with the pixel voice in 0.9.370 and never returned: a matte pane over each screen with a faint reflection of the room and the small lamps along the edge that show the panel is on. The reflection is a little stronger than before (a tenth of the room rather than a twentieth), and every LED screen in the console shares it.
- In the contacts list, a long name pushed the row's three-dot options key out of the row, so only contacts with short names could be right-clicked or opened for options. Long names now shorten with an ellipsis and the key stays at the right edge on every row.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.372] - 2026-09-03
### Changed
- A channel message now tells you whether the mesh has carried it. Once your radio has sent it but no repeater has repeated it yet, the row shows a single yellow check; hovering it reads "sent, not yet heard by any repeater". The first time a repeater repeats it, the mark turns into the green double check and the repeat count appears. Before this, a sent message with no repeats looked the same as one that had been carried, which read as a failed send. Direct messages are unchanged: their double check still means the other side acknowledged.
- In light mode, the labels on the path map (the node prefixes over the map, and the counter in the corner) were dark text on dark glass. They now sit on light glass with dark text; your own node's cell and the map pin stay dark with white text.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.371] - 2026-09-03
### Changed
- The advert keys are named on their caps, FLOOD and DIRECT in the keycap face, in place of the two glyphs. Each cap carries a pilot lens in its corner that blinks while the advert is on the air and holds lit once it is sent, beside the illuminated legend.
- The plate answers an advert in sequence once the radio has taken it: the top segment of the queue bar blinks once for the response itself, the TX lamp strikes as the radio keys, and the bar bursts the way a bar array answers a carrier, a short eased attack, a flickering decay, and for a flood the echoes of the repeaters on its tail, each a smaller burst; a direct advert is one short local burst. The bar snaps while the burst runs and settles back to the queue.
- The queue and status pockets are one packet monitor. The lamps stack at the left, LINK over RX over TX with small legends, and where LINKED idled the plate prints a brief of the last message heard: GRP_TXT or PRV_TXT, the channel if the console holds its key, and a preview of the text if it decrypted, else ENCRYPTED or UNKNOWN CHANNEL with the hash. The channel row's radio settings are three chips, the frequency in megahertz with its decimal in place, the spreading factor, the bandwidth, a decimal point printing tight so a figure reads as one number. The brief sits in a rigid grid: the type and the channel left-justified in their own columns, then the sender and text in a screen of their own that stands two seconds before it runs. On the handheld plate the second row reads contacts, then the bar, then channels, with the monitor on a row of its own under it so the grid keeps its columns and the lamps their legends; a short bar keeps only the end figures of its rule; on the narrowest phones the monitor's text drops to a row under the type and the channel. The roster heads fit a phone's die: the momentary keys drop their lamps, the keys and the inset come in, and the title stays whole. The contacts die starts folded to its icon column on a phone, and the fold is remembered either way once touched. The phone's foot is one row: the reset button beside the LUM knob on the knobs' own axis, the serial down on the screws' row, the tape hung just under the legends. The plate gives the monitor the larger share of a one-row bank and breaks to two rows under eleven and a half hundred pixels of plate, so the monitor's grid and the bar's run both keep their room at every width. The bar is legended RF, the pocket MONITOR; the bar itself is a quarter its old height, in the standard optics with no lit bloom, and holds its highest segment for a second after the level falls, so a busy air reads as a level rather than a light show.
- The queue bar is also an RF meter. Every message the radio hears, a channel post or a private text on any channel, strikes the bar to the level it was heard at, judged against the companion's own air settings: the SNR margin over what its spreading factor needs to demodulate and the RSSI margin over the receiver's sensitivity at its bandwidth. A strong post fills the bar; a marginal one barely lights it; overlapping receptions take the loudest. History does not strike it.
- A silkscreen rule above the RF bar, cut to the radio: the SNR a reception was heard at, in decibels, from the floor the companion's spreading factor can demodulate up through the twenty decibels of margin that fill the bar, a minor tick each decibel and a figure each five, the spreading factor at the left; every major tick lands on the segment its level lights.
- The keycaps' grain is a quarter the tile it was and a quarter dimmer, so it reads as a fine matte rather than a texture; the key wells are a pixel tighter again at the edges, between caps, and above and below them. The neutral caps take the light plate's greys and print in dark ink there, CONFIG and EXPAND included; a coloured cap is the same moulded plastic on either plate and keeps its face.
- The instrument no longer re-renders on every packet: the stats, flood-echo and topology subscriptions moved from the page model into the contacts column, the timeline and the route panel that use them; the contacts fold has one owner; the timeline rebuilds its rows once a day rather than once a minute. A colour knob previews its change at one paint per frame while it turns and commits to the store on release; the pixel displays share one resize observer and measure only a line that might run long.
- The channels tally prints four ghosted digits like the contacts tally, and both tally windows fill their pockets to the right edge, the figures at the right of the glass, so a die and its pocket read as one part.
- The plate's breaks are the plate's: the bank's handheld keys, the foot's phone layout and the sheet's handheld rows all key on the chassis's own width, measured once, instead of three different viewport widths; the bank folds away behind an open conversation by the page's own mark alone. The knob size and the gang gap are tokens on the foot. A dead phone rule for the roster title, a duplicated lamp gap and a duplicated touch floor are gone.
- Under the hood: an advert's answer keeps its identity between ticks so a tick that changes nothing renders nothing; the dB rule is memoised; the reception meter no longer scans the packet list twice; a reception with only an SNR or only an RSSI still scores; the companion's channels are registered with the decoder by name, once; the monitor's grid carries a group name; the layout's live share ref is synced after render; the composer resets its mention cursor where the query opens. A held marquee now runs on its own after its hold rather than only under the hand.
- The contacts key wears the plus key's silver instead of blue; the icon stays.
- The parts kit's keycap learns a word legend and a pilot lens; its LED meter learns a snapping attack for a bar that follows a signal and a top-segment cue for a bar that answers an event.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.370] - 2026-09-03
### Changed
- The reading print is the companion screens' only voice. It shipped a release ago as a parallel mode behind an ABC key; the key is gone, the pixel voice with it, and every screen prints in GC Basic Inktrap Mono, light for copy and medium for names, with no grain or lamps behind the text. The old toggle's saved setting is cleared on start.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.369] - 2026-09-03
### Changed
- The companion screen is three dies. Channels, the conversation and contacts each sit in their own LED window set into the plate, with plate between them, in that order left to right; on a phone the channels and contacts windows share the roster page side by side and the conversation window is the page when a conversation is open. The plate between the conversation and each roster window is a grip: drag it to resize that window, arrow keys move it from the keyboard, a double click returns it, and the widths persist. The old divider inside the shared card is gone. Nothing in the model moved: the housing is a seam the skin fills, and a layout without a skin draws its own cards.
- On the light plate, an LED array at rest sits behind the same grey LCD glass as every other screen, its zone band showing as faint etches, instead of a black slot; a lit lens on that glass prints as a saturated face with a lighter core and a clean edge rather than the dark-glass lens, whose dense rim and scatter read as a dark falloff on grey. The QUEUE bar was the first to show both. The round reset button beside the colour knobs takes the light plate's own recess for its collar.
- The conversation reads in two lanes with one cluster. A peer's row starts at the left edge and its text runs to a fixed measure; your own row ends at the right edge and runs the same measure leftward, so the eye learns two edges instead of hunting for one. The name, the time and the delivery marks sit together at the lane's edge on one 14px stamp line, with the row's keys just inside them, so nothing spans the width and nothing is read across it. Runs stack: within one sender's run the rows abut, and a new sender is set off by one full text line above, the same line a day break takes with the date in it. The stamp line is 14px, the text 16px on 21px, and there is no third size in the timeline.
- The message is the largest print on the companion screen. Text prints at the pixel face's native 16px on a 21px line, up from 12px, where it had been smaller than the names above it; the stamps, times and marks keep their label sizes, so a message reads first and its furniture second. The rosters step up one notch for legibility and stay under it: names at 14px, the last line under them at 12px, the pane titles and group labels at 12px; the heads' keys rest dim until the hand reaches them. Each avatar is a square of its identity's colour laid on the glass at a fifth, no outline, the glyph in ink on top: a tint the eye passes over on its way to the conversation where a hard line was an edge to stop at; it comes up stronger on the hovered and the open row, and room servers and repeaters take the same square in ink.
- Folding the contacts window collapses it to a single column of avatars, and the fold is one clean tween of the window alone: it used to drag the channels list along with it, from the days they shared a card, and could snap on the way back.
- The board ships in a warm near-white. The display ink every readout shares defaults to the colour the knobs read as hue 78, saturation 2, brightness 100, and the reset returns there; the amber the kit was tuned at is one turn of the HUE and SAT knobs away. A colour saved by an earlier release comes back as the new default.
- The companion's three windows are matte and in the light. Each carries the same glass the map and the I/O scope wear, with the glare turned off: the photographed room lies on the panel at a twentieth so the plastic has a grain, and the LED edge lamps burn along both sides so the panel says it is on. The kit's LED stock carries this for every screen of its kind.
- The keycaps are remade. Every key on every plate, the momentary keys and the latching class keys, the compact dies and the full-height ones, is now cut from one moulded cap: a face in the finish's own tint (silver, surface, red, blue, amber, each with its light-plate shade), a grain pressed into it, a light falling down it, and a lit top edge over a dark bottom edge, standing in a hole cut into the plate with the same grain in its floor, a hard shadow under its rim and a hairline of light on its lip. Under each cap lies its cast shadow on its own layer, soft and set a little down and right, falling on the hole and out over the plate wherever the cap stands near the rim, and gone when the cap seats. Hover lifts the light; a press darkens the face, deepens the edges into a cut and drops the shadow, with no travel, as the design has it, and a latched class key sits the same way at its detent. Red and amber are the design's own reference faces on the dark plate; on the light plate every face is lifted by exactly what the silver lifts, so the two plates never share a colour. The readout pockets keep the plate's own recess: the hole is the keys' housing alone. Rounding is a system of three steps now, 4, 8 and 16: a die-cut and anything set into one is 4 (wells, pockets, windows, meters, inputs, on-screen keys), a part is 8 (bezels, seven-segment panels, module frames, dropdowns, controls), and a panel is 16 (cards, modals); the in-between sizes are gone across the app, and a moulded keycap keeps the design's own corner as the one exception. In a gang the two end caps bend a little toward the die-cut's corners, twice the cap's own radius, while the corners between keys keep the cap's, and each cap carries the hole's dark rim so the floor between keys reads as a cut rather than a lit band; a seated cap keeps half its shadow so the gap beside it never lights up. A key bank is machined a pixel closer than the plate's other wells, at its edges and between caps, and its keys stand two pixels taller for it; the hole's lower lip is the plate's own hairline, not a bright rim. The legends' print, fonts and inks are unchanged. The four keycap drawings the kit used to stretch are retired; the caps are the stylesheet's now, drawn from the community skeuomorphic-button design.
- Reading mode. An ABC key before the colour knobs latches a parallel print of the companion screens for readers who find the pixel voice hard, dyslexic readers among them: the screens print in GC Basic Inktrap Mono in two weights, in mixed case everywhere the screen printed capitals: medium names things (a sender, a title, the selected row) and light carries the body of every message, the times and previews, and the unselected list rows; set as cut, no tracking, in a measure of about sixty-six characters; sender names small and dim, a caption under the text, never boxed; a tagged name in the text prints blue on both screens, pixel voice and reading alike, and the marks borrow the indicator lamps: sent and delivered checks and repeat counts in the green, an unconfirmed delivery in the yellow, a failed send in the red, the marks beside a time that sits flush at the far edge on every row, a local row reading time then marks from the left with its name at the right; a full line between senders and only a breath within a run, the time at the far edge of the stamp line where the keys take its place on hover, each message's text on a hinted full-width shell of the display ink, ruled along its top with the date divider's line so the stamp above reads underlined, the text indented behind a right-angled chevron the way a terminal marks a line, a hash channel's hash slanted, the open row on the same hinted shell, the unread count a square chip on a hinted fill with a dull number, the radio settings as highlighted text at the right of the name line, all of it recoloured by the knobs; every hover on the screen snaps, no fade and no delay; the rosters on taller rows; and a calm panel with no grain or lamps behind the text. Silk and seven-seg keep their own faces. Peers still print from the left and you from the right. The setting persists. A press returns the pixel voice.
- The send key on the screen is a momentary action: no pilot lamp, seated close to the count, and a brighter fill under the hand that snaps. `OsdButton` learns `lamp={false}` for keys with no state to show.
- The message field knows the radio's wall. MeshCore carries 160 bytes of text, counted in UTF-8 bytes rather than characters, and a channel message spends your name and a colon of it before you type; the composer stops the draft there on every route in, typed, pasted, a reply or a mention, cutting on a whole character so a flag or a family never breaks, and shows the bytes left beside the field, in the warning lamp within twenty and the fault lamp at the wall.
- A repeater's signal bars in the contacts list stand on the open screen in their signal colours, no box behind them, with an unlit bar ghosted in the ink.
- The blue keycap takes the system blue's hue, sunk to the depth of the red and amber faces, in both modes.
- The parts kit's push button comes round, or square and latching for a mode: the ABC key is the first square one.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.368] - 2026-09-03
### Changed
- The hue fader is three knobs. HUE, SAT and LUM sit as one gang on the companion plate's foot, each a knurled cap on a spindle sweeping between two end dots; the cap turns under a light that stays in the room, and a push button at the foot's right returns the board to amber. HUE and SAT set the display ink every readout on the board shares, in OKLCH at the amber's own lightness: hue once around the wheel, saturation from grey to the most colour the display can show there, measured against the widest colour Display P3 carries so every setting reaches the screen as written, wide-gamut where the display allows and never mapped toward grey. LUM is the screens' brightness: the white, the coloured outlines, the emoji and the ink dim together as one lit surface, down to a dim screen you can still read and never to black. The three settings persist across sessions and follow you to every page; at the amber they ship at, the board's own amber stands.
- The companion screen's glass tint is a quarter dimmer.
- The parts kit gains the knob and the push button, and loses the fader.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.367] - 2026-09-03
### Added
- A hue fader on the companion plate. The display ink every readout on the board shares, the amber of the seven-segment counters, the LED screens, the pixel text and the terminal cards, is now a setting: a fader in the plate's foot sweeps it from a violet at the edge of ultraviolet to a red at the edge of infrared, with the shipped amber at rest. The sweep is written in OKLCH at the amber's own lightness and chroma, so every stop is the same phosphor at another wavelength and a wide-gamut display renders the colours sRGB cannot. The rail fills in the ink it is about to set. The setting persists across sessions and follows you to every page; a key beside the fader returns the board to amber. On a phone the fader keeps its place in the foot.
- The parts kit gains the fader: a keycap knob on a tick rail, the travel behind it filled in the display ink. The specimen route shows it.

### Fixed
- The README said a companion radio is attached. A companion is created on the repeater and speaks to the mesh from it, and the text now says so.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.366] - 2026-09-02
### Added
- The messages page is now an instrument. The companion sits on a plate in the map's family: a companion selector with an add key, a red flood-advert key and an amber zero-hop key, seven-segment channel and contact counters, an outbound queue meter, and a status pocket with LINK, RX and TX lamps and a linked/unlinked annunciator. The plate is fastened; the screen inside it is an amber LED window.
- The conversation prints on that screen in the display voice. Each message is a log line: the sender as a boxed label strip in the new caption face, the time at the far anchor, the body in the pixel face, and the delete and reply keys on the stamp line. Your own messages print from the right under the companion's own name. A run from one sender collapses to continuation rows; a new sender opens a full line; a new day rules the screen. Mentions print off-white, emoji print in their own face untinted.
- The roster is printed on the same screen. Contacts and channels are columns with on-screen header keys (Find and Fold, Import and Add) that fold to icons as the column narrows. Identities are square boxes lined in the identity's colour with the glyph in amber; room servers and repeaters are ink boxes; unread tallies print bracketed in the caption face; signal bars are amber at the column's edge, with the unlit bars ghosted.
- The screen has its own scrollbars, its own pixel loader that blinks a program while it works, square insets with one shared 14px grid, and glass over the timeline for the head and the composer. Bot cards, the detail page, the context maps and their overlays are all re-printed for the panel: no gradients, no rounding, amber labels.
- The outbound queue is metered. Messages pending or retrying on the companion light the QUEUE bar, and the TX lamp holds while anything is in flight; RX strikes on every message that arrives; LINK goes green on a good link.
- The plate fits a phone. Below the deck width the gangs share rows; on a handheld the bank wraps into three rows with the queue as a standard bar, and every key stays in its well.
- The parts kit gains an LED screen stock, a jumbo meter die that fills a well in both axes, a pixel loader, a folding legend for on-screen keys, and the caption face (Home Video, CC0). The specimen route shows each.
- The README shows the console: a features table, a product tour with current screenshots for the map plate, packet throughput and filters, the Wire Inspector, the noise floor and its anomaly tuning, detected public channels, the companion instrument, host telemetry and local network I/O, and a longer troubleshooting section.

### Fixed
- The shell chrome above and below every route is halved, giving the instruments the height back.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.365] - 2026-09-02
### Added
- Reply to a message from the companion chat. Right-click a message, or hold it on a touch screen, and a menu offers Reply; hovering a message shows a round reply key beside its bubble, in the bubble's own surface ghosted. Either addresses the composer to the sender with the mention syntax the channel already understands, `@[Name] `, and puts the cursor at the end so typing continues the reply. Replying to the same sender twice does not stack; replying to someone else re-addresses the draft and keeps its body.

### Fixed
- The messages page fits any viewport and the composer never leaves the screen. It used to size itself with viewport arithmetic and a 400px floor, so on a phone the composer sat under the browser's bars, and on any short window the page had to be scrolled to type. The page now fills the space under the header and only the timeline scrolls, at every size from a landscape phone to a large display. On a phone, while a conversation is open, the header's control rows step aside so the timeline has the room; the back arrow brings them back with the list.
- At the wider breakpoints the chat card ended one gap short of the right gridline that the header and the counters sit on, because the closed detail panel still cost the row its gap. It ends on the line now, open or closed.
- A message's time no longer stacks its meridiem on a second line under the avatar. It is smaller and tighter, and always one line.
- The channel count in the companion header follows every add and delete. It read a count the backend had reported when the companion list was last fetched, so it stood still until the next background poll while the contacts count beside it moved at once. It now reads the live channel list, which both transports keep current; a test pins that on each.
- A trace's "good" tier and the aurora widget's quiet-to-moderate band drew in a colour that was never defined, so they rendered colourless. The palette gains lime, the step between green and amber, in both sRGB and Display P3.
- The packet analyzer's node filter now treats an unconfident source resolution as the best guess it is. It matched the guessed node exactly, which silently dropped every packet whose guess landed on the wrong twin among nodes sharing a prefix; an unconfident resolution now matches on the packet's source prefix, as the pipeline rules always said.
- If the browser's saved region settings cannot be read, channel sends are blocked to protect an override, and there was no way out short of clearing site storage by hand. The Regions dialog now offers a reset that discards the saved regions on that browser and lifts the block, and says what it discards first.
- Display P3 colours apply again. The wide-gamut palette was declared before the sRGB palette in the cascade at the same specificity, so the sRGB values won on every display and the P3 layer had never taken effect. The override now outranks the declaration, and every token derived from the palette follows it.

### Compatibility
- No repeater database change and no schema migration.

## [0.9.364] - 2026-09-02
### Fixed
- A hashtag channel joined from the console is now the same channel everyone else has. The protocol derives a `#channel` key as the first 16 bytes of SHA-256 over the name as written; the console used to lowercase it and then silently strip every character outside letters, digits and hyphens, collapse hyphen runs and trim them, so any name carrying an underscore, a dot or a doubled hyphen was hashed as a different name. The device accepted that key, every send on the channel reported success, and nobody else could read it. The name is now hashed as typed, trimmed and lowercased, which is what the protocol document and every open MeshCore client agree on; `#test` derives to the documented `9cd8fcf2…`. The decryption worker shares the same rule instead of carrying its own copy.
- Setting a transport-key region from the Transport Key tab failed on every attempt since July, logged only as a console warning. The region helper returned the full 32-byte digest while the frame writer required the firmware's 16-byte key. The helper now returns the 16-byte key, as `TransportKeyStore::getAutoKeyFor` stores it and as openHop derives it.

### Changed
- The Transport Key tab no longer reports "Global (no filter)" for a state it cannot know. The device does not report a transient override, so until one is set or cleared on this connection the tab says so. It now also reads and shows the device's persisted default scope, which applies to every channel send when no override is set and can be set by any client on the Frame link.

### Compatibility
- A hashtag channel added from an earlier console under a name that the old rule altered keeps the old key on the device. Remove it and join it again to take the protocol key. Names made only of lowercase letters, digits and single hyphens were never affected.

## [0.9.363] - 2026-09-02
### Fixed
- A PATH payload is an encrypted envelope, not a hop list. The console read its first byte as a path length and the bytes after it as a route, which is the packet header's layout rather than the payload's; the repeater's own handler decrypts the remainder with a per-client shared secret before any hop list exists. The console holds no such secret, so it now reports what it can genuinely read — the destination and source hashes, the cipher MAC, and the size of the encrypted remainder — and says the route is encrypted. The packet detail, the byte breakdown, the diagnostic export and both observatory views no longer show a fabricated route or announce "0 hops" for a route they cannot see. A payload too short to hold an envelope is marked malformed instead of shown as empty.
- A companion's paused and ever-connected flags were stored under its name, so when a name was rebound to a different identity the new one inherited them: a companion the operator had paused stayed paused for whoever held the name next. Both are now scoped by public key, as the transport preference already was. Evicting another client, the one destructive action on that page without a confirmation, now asks first and names the peer it would disconnect.
- Five Configuration dialogs each drew their own overlay. They are one dialog now, so Escape, focus trapping and a labelled heading behave the same in all five, each has the close control it lacked, and dismissing by backdrop click no longer leaves a token name, a created token or an editing region stale.
- The tooltip that follows the cursor over the mesh guard chart cost two renders per mouse move in every component listening to it. Moving it now costs none. The anchored tooltip gained the accessible description it never wired, and lost a scroll-offset adjustment that was wrong on a fixed-position element.
- Switching theme rewrote a display attribute with the value it already had, and every live chart redrew for it. It no longer does. The socket also sent its token twice, once in the connect query and once as a frame the repeater has never read; the frame is gone, the query stays, and that is what keeps the socket authorized.
- Status that was carried by colour or motion alone — two live-dot modes, a widget's status word, the observatory's computing lamps — now carries text, visible or read aloud, so it survives a screen reader and a monochrome display.
- The log facet bank scrolled sideways when the plate ran out of width. It breaks onto rows now, at the kit's pitch, and the log register's screen well has its seat back.
- The terminal's own help lists what `get` and `set` actually handle: `af` under Timing, `flood.advert.interval` under Repeater, `duty.max` and `repeat` as get-only, `prv.key` as set-only, and no `log` parameter that never existed. `get mode` and the in-app guide admit `no_tx`. The Configuration page stops printing a dashboard path that is only true of a source install.
- The terminal wordmark existed twice and one copy sat off its grid; there is one now. Compact node info no longer overflows its container.
- The distribution repository's Build Validation had failed on every run since 0.9.362, because two installer-test steps ran a script that repository does not carry. They are guarded now, and a gate keeps any step from running a private script unguarded.

### Changed
- The distribution repository carries only what serves its README. The sync copies the README's screenshots by allowlist and nothing else under `docs/`, checks its own tree immediately before pushing, and the release lane runs the same gates before anything is tagged. Planning records and wireframes that had been swept along are no longer published. The release archives were never affected; they have only ever carried the built dashboard.
- The map's overlay controls are the console's own OSD buttons, with a real pressed state, in place of tinted generic buttons.
- Five components that re-rendered on any store change now subscribe to the fields they read. Two places that classified nodes on their own now use the one classifier, which also recognises an alias they missed.
- The installer guide, the README and the release guide were corrected against the code and against upstream's current layout: openHop Repeater migrates the pyMC-era paths itself on install and upgrade, so no console change is needed for that.

### Compatibility
- No repeater database change and no schema migration. The companion flags carry over once from their name-keyed form on first read, so an upgrade does not silently unpause a companion; clearing a flag afterwards drops both.

## [0.9.362] - 2026-09-01
### Fixed
- The installer wires the dashboard in on a Repeater that still runs the pyMC-era layout. `manage.sh` detected `/opt/pymc_repeater` and the `pymc-repeater` service but patched, reported and hinted at `/etc/openhop_repeater/config.yaml` only, so on a system upstream had not migrated the dashboard was installed and never reached, and the manual fix it printed named a file the running service does not read. The config file is now resolved the way the service already was: the openHop path first, then `/etc/pymc_repeater/config.yaml`, and when neither exists the expected path follows whichever Repeater is installed.
- `manage.sh uninstall` clears `web.web_path` when it still points at the dashboard, so the Repeater falls back to its own UI instead of serving a directory that no longer exists. A value set by hand to something else is left alone and named. Without `yq`, the exact command is printed.
- The installer and the publishing workflow address the distribution repository by its current owner rather than through a redirect.

### Changed
- The installer is now under test: fifteen contract tests run it against a sandboxed filesystem in every Repeater layout, with the real `tar` and `yq`, on every push. Nothing in the dashboard itself changed in this release.

### Compatibility
- No repeater database change and no schema migration. Existing installs pick up the new installer on their next `manage.sh upgrade`, which refreshes the script before it does anything else.

## [0.9.361] - 2026-09-01
### Added
- The map is a finished instrument. The screen sits in a brushed faceplate fastened at its four corners with Torx screws, with vents, a legend under every key gang, a hop analyser standing beside the picture, an RX lamp that flashes on receive, and a serial line on the foot.
- The local repeater's name is on the chassis, on an embossed tape label stuck across the frame's bottom edge and bent over it, set in the Impact Label Reversed face (shipped with its licence). The label maker cannot press an emoji, so a name like "Baldwin ⚡️ Observer" embosses as BALDWIN OBSERVER.
- Stickers on the plate: a smiley, an alien, and a holographic MESHCORE die-cut, pinned beside the pilot lamps in the reference composition. Each plate width finds its own place for them — the grille under the analyser on a console, the free spans of the masters' row and the key row on a phone — and they step aside rather than cover a control.
- The screen's glass carries a photographed room reflection under the glare, at its own alpha, above the vignette and everything the screen draws.
- The readout bank's seven-segment tallies grow with the plate: three dies, chosen by the room the rail has, so a wider plate gets taller digits rather than more empty rail.

### Changed
- The glare on the screen steps back now that the room lies under it: the four light passes sit at 40% of their former amplitude and the edge lamps at 60%, so labels under the top of the glass read better.
- Light mode: the bank's wells are pockets cut into the plate, a shadowed grey rather than black, while every key keeps its black die-cut housing, one key wide or two or three. Compact silver keys take the same light finish as the full-size ones beside the screen. Dark mode is unchanged.
- The tape bends over the frame's edge on a shoulder rather than a fold, and its embossed letters are the face's own — no effects on top.
- Stickers carry only their own baked shadow; the foil die-cut throws a soft white halo where it overlaps the plate instead of a shadow.
- No tallies on the phone's class keys.

### Fixed
- Channels that share a hash byte are all kept. The discovery cache used to hold one channel per hash, so the newest discovery replaced the others and a channel could silently stop decrypting. Firmware keeps every channel under a hash and tries each; the console now does the same.
- Legacy Frame lists channels up to the same 40-slot guard the Companion API uses on companions that do not report their capacity. It stopped at 16, so slots 17 to 40 on an older device were never listed over Frame.
- An imported hashtag channel's label and key are derived from one source, so the name written to the device can no longer disagree with the key it was derived from.

### Compatibility
- No repeater database change and no schema migration. Legacy Frame and Companion API v1 behave as before apart from the corrections above.

## [0.9.360] - 2026-09-01
### Fixed
- Adding a companion works again. Opening companion configuration replaced the page with "Page failed to render", so the main way into the feature has been unusable since dual transports landed in 0.9.347.
- A single unreadable companion catalog reply no longer ends the session. One bad response read as "this companion was removed": the connection dropped, cached contacts and history were discarded, the saved selection was deleted, and getting back required picking the companion again by hand. A missing entry now has to be confirmed by a second reading, while a changed identity key still fails closed at once.
- Legacy Frame explains its failures instead of swallowing them. Eleven actions — status, telemetry, repeater login and logout, path reset, contact removal, channel changes, ping and others — said what went wrong on Companion API and failed in silence on Frame.
- "Set Path" in the contact menu opens the path editor. It used to select the contact and stop, leaving the one control named after the action as the only route that did not reach it. It now appears only on a connection that can set a path.
- The chat archive no longer claims a message was delivered when it never found out. A channel message interrupted by a reload came back wearing a delivery tick; a direct message came back spinning forever. Both now read as unconfirmed, which is what the record actually supports.
- "Connect anyway" takes the Frame listener only when Frame is the connection in use. Answering it from a Companion API session used to move you onto the listener you had chosen to leave free.
- A malformed reply from the repeater is reported as a mismatch rather than as "temporarily unreachable" and retried forever.

### Changed
- Repeat counts on Companion API come from the repeater's own tally and the message's exact packet hash. The console previously inferred them by matching a message to a capture on its text and a thirty-second window, and kept doing so even on a connection that could answer exactly.
- Both connections describe a failure in the same words and say which kind it is: refused, outcome unknown, connection dropped, or unsupported here. Anything whose outcome is unknown is never repeated on its own, and a read that times out reports a dropped connection rather than an uncertain result.
- The per-channel region check runs only while a channel conversation is open and asks a given connection once. It previously ran on every visit to the page and every reconnect, whether or not a channel was ever opened.

### Compatibility
- No repeater database change and no schema migration. Legacy Frame and Companion API v1 behave as before apart from the corrections above, and saved per-companion connection choices are unaffected.

## [0.9.359] - 2026-09-01
### Added
- The map is now a hardware instrument. The screen sits in a machined faceplate with a silkscreen identity and pilot lamps, a key cluster beside it, and a readout bank below, and each breakpoint gets its own plate rather than a reflowed copy of the desktop one.
- Selecting a node opens a shelf inside the screen instead of a panel floating over the map. It switches on in place like a tube rather than sliding in, and moving to another node rehydrates it instead of closing and reopening.
- Display modes and class filters are banded across the top edge of the screen in the display's own amber-on-glass voice. On a handheld the five class keys share a single row.
- The key is rooted to the bottom edge, collapses when you want the map back, and never runs past two rows. It lists only what the map can actually show — each class appears once there is one on screen.
- Zero-hop edges follow the class filter: with RPTR, COMP, ROOM or HUB selected, only that class's direct edges are drawn. ALL is unchanged.
- The screen wears real glass — four graduated light passes taken from the design file, edge backlight lamps shared with the I/O scope, and a CRT vignette. The whole reflection is baked to a single image, so it costs nothing while the map is panned.
- Basemap place names read in the display's own ink: keycap red on the dark map, Casio LCD grey on the light one.

### Changed
- Keys latch. The master key is a red cap, the view cluster is square, and toggles behave as push-push hardware instead of momentary buttons.
- Everything inside the screen speaks one pixel voice — hop, repeater, backbone and room chips included. Node markers are square dies, and the key reads as a readout rather than a caption.
- The node shelf and the edge-hover reading share one readout grid, so a link and a node are measured on the same rule.
- The screen's corner rounding matches the rail directly above it.

### Fixed
- Live Trace renders again.
- Every hub wears its ring, including hubs that have gone stale.
- The readout bank takes a real track in the instrument panel, the handheld plate holds together, and the deck plate's lower row no longer leaves a dead gap.
- The 3D key can be switched off again.
- Scalability benchmarks no longer flake under suite load.

### Removed
- The deprecated wardriving coverage overlay, along with the map controls that drove it.

## [0.9.358] - 2026-08-28
### Added
- Channel headers now have a Regions button for adding, editing, removing, and selecting an outgoing region override. A green outline and checkmark indicate an enabled, supported override.
- Scoped outgoing messages show their original `#region` before the repeat counter and a green bubble outline. Local annotations survive reloads in both Frame and Companion API modes.

### Fixed
- Removing the selected region can be saved to return to the companion default, and edit cancellation is clearly separate from canceling the whole dialog.
- Region sends preserve their original scope on safe retries and never silently fall back to an ordinary send. Uncertain Frame sends are not automatically retried.
- Outgoing Companion API channel messages retain text before a colon instead of treating it as a sender prefix.

### Compatibility
- Per-message regions require a backend that explicitly advertises support. Frame support is proposed in [openHop Repeater PR #417](https://github.com/openhop-dev/openhop_repeater/pull/417); the Companion API fork includes the corresponding scoped endpoint. Ordinary sends remain compatible with older backends.
- Region choices and annotations are local to this browser. History without original region metadata remains unmarked. No repeater database migration or shared radio-setting change is required.

## [0.9.357] - 2026-08-27
### Changed
- Startup now requests a real 12 hours of packet history instead of 24 hours. Saved shorter windows are preserved; longer windows remain available on demand.
- History loads use smaller, sequential pages, and packet caching and topology analysis do less repeated work on busy meshes.

### Added
- The Packets Received chart shows a shimmer while loading, with a compact "Slow? Load 3hrs only" shortcut in the chart and sidebar progress display.
- Switching to 3 hours, 1 hour, or 20 minutes cancels the larger browser request, reuses history already received, and requests only missing coverage.

### Fixed
- Cancelled or failed history loads and topology jobs no longer leave stale progress or overwrite newer selections. Deep Analysis also reports completion and errors consistently.
- Large topology histories no longer fail when processing extensive ghost-node observations.

### Compatibility
- Existing repeater versions remain supported. Stopping database work on the server requires the cancellation API proposed in [openHop Repeater PR #416](https://github.com/openhop-dev/openhop_repeater/pull/416); until that backend update is installed, cancellation stops the browser request but cannot guarantee that an active database query stops.
- This Console update does not change the repeater database or require a schema migration.

## [0.9.356] - 2026-08-25
### Added
- The TUI Kit is now the application-wide instrument system. Manufactured keycaps and toggle keys, precise wells and filler plates, status lamps, seven-segment readouts, pixel screens, annunciators, readout racks, illuminated bar meters, scope charts, faceplates, and nameplates share one portable component vocabulary across dark and light modes.
- `/tui-kit` is the living specimen and migration reference: it now includes the canonical component sheet, interaction lab, grammar atlas, and a source-linked coverage ledger for all 27 application routes.
- Displays behave like energized hardware. P3-tuned lamps and LED bars use restrained optical scatter, cascaded level changes, bright strike and release edges, while seven-segment dies retain ghost segments and fast per-segment decay. Reduced-motion users receive the same final state without decorative movement.

### Changed
- The complete System workspace now uses the TUI hardware grammar. Resources, Sensors, Logs, Storage, Recovery, Diagnostics, and Terminal share consistent screen typography, instrument headers, compact text keycaps, semantic readouts, and responsive control banks without removing their existing actions or data.
- System Resources is organized as a telemetry console: compact CPU and memory channel controls, independently switchable frozen readouts, an analogue I/O scope, illuminated envelope meters, and pixel-aligned process and platform screens replace generic dashboard furniture.
- System Logs keeps search, level and logger controls beside the stream they affect. Its compact summary, pass/mute channel registers, and log feed now use the same readable terminal hierarchy at desktop and mobile widths.
- Card headers and application controls use the restrained Oswald silkscreen voice; Unifont remains confined to digital screens and inputs, while molded identity typography is reserved for page-level character.
- Shared confirmation dialogs now use TUI screen, key-well, and keycap patterns, including caller-specific action legends rather than generic button copy.

### Fixed
- Storage vacuum now asks for confirmation before running, reports its work through an illuminated key state instead of a spinner, and preserves the table-management workflow in a compact mobile-safe console.
- Resource channel keys, process sort keys, page-header actions, and their seven-segment companions use correctly sized shared wells; disabled channels ghost and freeze their displays instead of continuing to show live values.
- LED and seven-segment edge effects are lightweight, interruptible, and reduced-motion safe, avoiding the performance regression caused by long per-segment fades.
- Confirmation actions such as Delete and Replace Key once again keep their specific visible labels, so destructive and credential workflows remain unambiguous.

## [0.9.355] - 2026-08-20
### Added
- The System page is rebuilt as bench hardware. A new instrument kit — seven-segment displays, annunciator lamp banks, LED bar meters, pixel marquees — replaces the generic cards: LOAD / STORAGE / HEAT / I/O lead the page as segmented readouts, CPU and memory draw on an amber dot-matrix telemetry face with channel-enable keys and an uptime counter, thermals and reserves read as ganged gauge modules with capacity towers, and the process table sits behind the same glass. Light mode renders the whole board as a vintage beige machine — warm molded plastic around screens that keep honest LCD physics (dark wells stay dark; graph faces trade amber phosphor for printed LCD ink).
- The I/O card is an analogue throughput scope: a split TX/RX face whose thin trace rolls continuously right-to-left like paper under a fixed pen, with edge-lit glass, each channel's peak engraved on the face, and a since-boot odometer. Drawn ink is locked — a range change scales new ink only, so the trace never re-flows behind you.
- Messages · Companion: delete a message from your local history. A trash key surfaces in the row's corner on hover — bottom-right for incoming messages, bottom-left for your own — behind a "Delete Message?" confirmation. Removal is local to this Console: mesh recipients keep their copies.
- Page titles wear a C64-style faceplate: a molded nameplate lozenge riding a band of machined grooves, set in a new display voice.

### Changed
- Every page header follows one fixed anatomy: identity on the left, global page controls (settings, expand, refresh) in the right corner, the workspace tab rail on its own row, and page-content controls on a context rail beneath it. Nothing trades places between pages or breakpoints; on phones the corner controls drop to a fixed second deck instead of wrapping.
- The workspace tab rail is a hardware key bank: rigid die-cut keys that fill the rail edge-to-edge and hold their size as you move between tabs — the chrome never shifts underfoot.
- Header furniture shares one molded finish: selectors, advert keys, refresh, and status chips are all pressed from the same lozenge-and-track die, built purely from the house surface tokens.
- Dialogs hold still. Every modal anchors by its header at a stable position and size — switching tabs or expanding sections inside a dialog no longer moves or resizes the frame. On phones, sheets bind to the visible viewport so the keyboard can't hide the actions, the body scrolls internally, and swipe-to-dismiss lives on the header.
- Companion configuration reads in half the words: the connection-mode chooser is now a single settings row that expands on demand — and opens itself when the connection needs attention.
- Configuration's find-a-setting search and Expand all / Collapse all share one rail beneath the tabs, with the bulk actions as proper control surfaces.

### Fixed
- The CPU/memory telemetry chart hydrates like a strip chart: from the very first sample, data prints at the right edge and grows leftward at a fixed pitch. It no longer stretches a young buffer across the whole face and re-compresses on every poll for the minutes the window takes to fill.
- Header buttons on Client Access, System Logs, and Messages · Manage no longer render as ghost outlines — a paint-order bug was drawing the title's grooves above them.
- Charts reliably follow their container when it shrinks instead of holding a stale wider width.

## [0.9.354] - 2026-08-18
### Fixed
- First taps land reliably on touch devices. Packet History rows in duplicate groups or carrying trace tags — and chart legend entries — previously swallowed the first tap on iPhone/iPad (Safari consumed it as hover intent), needing a second tap to act. Hover-driven highlighting is now mouse/trackpad only, so every tap counts.

## [0.9.353] - 2026-08-18
### Added
- Configuration at a glance: every module is a collapsible bar that summarizes its key values while closed, grouped under Device / Network / Access & Security / This Console headings, with Expand all / Collapse all and a desktop section rail that follows your scroll. On phones, modules start collapsed so the page opens as a table of contents.
- Find a setting: press `/` and type — matching rows light up while everything else dims (nothing hides), matching modules open themselves, and Esc clears. Related settings cross-link with a jump-and-flash locator.
- Tap the bunny in the mobile header. Go on, tap it.
### Changed
- Module editing commits from a bar at the module's bottom edge that stays on screen while you scroll a tall module — Save and Cancel never clip at any width.
- Node Info shows each identity as its own two-line row (name, then role and full-width ID) and scrolls internally past five rows, so large fleets never stretch the page.
- API access (CORS) moved out of App Settings into its own module under Access & Security.
- The header bunny faces right now.

## [0.9.352] - 2026-08-18
### Changed
- The time-range selector has one persistent home: the top-right corner of the page title, on every page and at every screen size (compact on phones). Dashboard, Statistics, Packet History, RF Health, and Map & Contacts each return a full row to content.
- Packet History's filters are now a collapsible bar on the Filters card itself — collapsed by default on phones with the Transport/V2 quick-toggles still usable, expanded by default on larger screens (and collapsible there for the first time). The floating filter button is gone.

## [0.9.351] - 2026-08-18
### Added
- Configuration modules now edit as one unit: an Edit action per card with a single Save/Cancel for every field. Read mode is a dense settings list, and editing swaps each value to an input in place — the layout never reshuffles between modes.
### Changed
- Mobile-first density pass across the app: display text, form controls, card padding, and board gaps all step down together on phones through one token system, so screens fit noticeably more without shrinking body text.
- Unit Display and the Configuration cards follow a single label-left / value-right row grammar; the Repeat and Duty Cycle switches share one row.
### Fixed
- Mobile overflow collisions: card-header chips no longer clip at card edges, badges never wrap mid-content, widget status chips wrap below their value, and the Link Quality radar's zoom controls moved to a full-width band below the chart on phones instead of overlapping it.

## [0.9.350] - 2026-08-18
### Added
- In-app release notes: tap the version badge in the sidebar or mobile header for "What's new" — the current release's notes plus full collapsible history, bundled with the build so it works offline. A small dot marks unread notes after an upgrade.
- GitHub releases now publish each version's changelog section as the release notes, and CHANGELOG.md ships with the distribution. Bots can follow `releases.atom`, the `releases/latest` API, or the raw changelog — see "Following releases" in the README.
### Changed
- The release pipeline guarantees a changelog entry for every release (auto-generated from the release note when none is hand-written) and verifies the published tree before every push.

## [0.9.349] - 2026-08-18
### Added
- Map & Contacts are now one page: the contacts table sits below the map, and clicking a located contact flies the map to that node and opens its details. Old `/contacts` links redirect.
- The node detail sheet on phones can be dismissed by dragging its handle down.
### Changed
- Page headers use a structured grid: title, actions, controls, tabs, and status hold the same position on every page per breakpoint, with a compact headline on phones.
- Map control surfaces (toolbar, zoom, legend, tooltips, detail panels, replay timeline) moved onto a structured overlay grid — surfaces no longer collide, and the legend starts collapsed on phones.
### Fixed
- The openHop bunny mark now shows in the mobile header at every phone width (Pro Max sizes previously fell on the text-wordmark side of a breakpoint).

## [0.9.348] - 2026-08-17
### Fixed
- The login page's electric-arc burst plays again: the animation asset had been flattened to a single blank frame during an optimization pass. Rebuilt as the full 36-frame sequence, preloaded so it never races the network, and replayed when the page is restored from the back/forward cache.

## [0.9.347] - 2026-08-17
### Added
- Dual Companion transports: the legacy Frame/WebSocket path and the new Companion API (REST + SSE) work side by side, with per-identity Auto / Companion API / Legacy Frame modes and capability-aware controls.
- Messages → Manage: one surface showing live status for companions and room servers with inline configuration, plus manageable instances on the Client Access page.
- Companion selector with an add pill, and Companion / Room Server / Manage workspace tabs.
### Changed
- Messages performance overhaul: the contact list and message timeline are virtualized, so large meshes (1,000+ contacts) scroll smoothly.
### Fixed
- Manage and Client Access no longer stall on loading shimmers; mobile header controls wrap into view instead of hiding in a horizontal scroller.
### Security
- The public distribution sync now scrubs the motion-plus token before anything is published and verifies the outgoing tree contains no secrets; build workflows read the rotated token secret.

## [0.9.333 – 0.9.346] - 2026-07-08 to 2026-08-08
### Added
- Redesigned sign-in experience with the openHop identity, responsive animation, and multi-browser password-manager support.
- HOWL bot response widgets with refined parsing, improved companion tools and packet controls, and a Ko-fi support link.
### Changed
- Navigation, Dashboard, and mobile UX refresh; clarified packet table hierarchy; refined System Resources design; dashboard history aligned with the companion protocol.
### Fixed
- Companion frame reconnection, ownership handoff, and stale-client handling hardened across several releases; Companion Protocol v13 compatibility and Repeater API reliability fixes; centralized unit display preferences; dashboard chart hover correlation; dev API target detection by local subnet.

## [0.9.332] - 2026-07-07
### Added
- GPS globe zoom control (button-only) and adaptive packet-prefix conflict detection.

### Changed
- Rebranded update-modal repeater label, aligned ASCII logo rows, and removed leftover parity routes/help text from in-app help and terminal help output.
- Polished packet-prefix and radar zoom UI; prefix conflict health now reflects actual detected conflicts.
- Dashboard chat activity preview now stays in sync with the chat modal.

### Fixed
- Companion inline maps no longer get stuck/frozen after load.
- Wardriving inline map bounds hardened against bad points, and anonymous wardrive coordinates are now skipped instead of skewing the map.
- CI build-validation workflow no longer fails on pull-request runs due to an invalid artifact name.

## [0.9.294] - 2026-06-30
### Added
- openHop default WebUI parity routes and screens: first-run setup shell, GPS diagnostics, RF Health, Sensor Readings, CAD calibration, Observer/MQTT broker management, Policy Engine, Database, Memory, Backup/Restore, Radio Hardware, Room Servers, Companions, and compatibility redirects for legacy/default route names.
- openHop branding pass across login, terminal boot art, terminal prompt/help, powered-by footer, sidebar/app copy, and deployed artifact metadata.
- Manual GitHub Actions UI artifact workflow for branch-built Console deployments, including `VERSION`, `BUILD_SHA`, and `BUILD_REF` files in downloaded artifacts.
- Radio Hardware backend switcher with active radio type selection, serial/USB/TCP fields, board preset quick-apply, modem host/IP display, SX1262/CH341 settings, LoRa parameter editing, and restart-required handling.
- Configuration password-change form using the Repeater auth endpoint with inline validation and normal form-error handling.
- Packet Observatory, Signal Lab, Sources/MQTT views, SPAMGUARD/flood-loop diagnostics, CRC overlays, packet-health scoring, and advanced packet filters for transport/version/node analysis.
- MeshGraph data-range picker and expanded topology/load controls for large datasets.
- Public-channel history export and expanded companion controls, including frame-server session awareness, pause/resume, browser-session lock copy, and mobile-friendly companion layout.
- Multi-byte MeshCore path-hash compatibility throughout packet parsing, topology, browser decryption, MQTT adapters, statistics, and diagnostic exports.
- GPS satellite diagnostics with receiver map, satellite globe, sky plot/table, live stream fallback, and invalid-coordinate hardening.
- RF Health mini-graphs and CAD calibration visual workflow with progress, best-threshold reporting, export, save, and restart prompt.

### Changed
- Repositioned Console as a static openHop Console overlay only: `manage.sh` no longer manages Repeater/Core lifecycle, installs, observability, or service operations beyond Console assets.
- Updated docs, README/help text, install/deploy wording, repo links, and runtime path references for current openHop Repeater naming while preserving compatibility identifiers such as `/opt/pymc_console/web/html`, `pymc_usb`, and `pymc_tcp` where the backend still expects them.
- Reworked Dashboard Chat Activity around decoded live messages, clearer decode status/progress, known-channel backfill, and bounded refresh-survival decoded-message cache.
- Simplified Chat Activity to avoid presenting raw encrypted GRP_TXT packet counts as decoded chat messages.
- Refined Policy Engine layout and copy, including rule/group preservation, action placement, beginner-friendly formatting, and object reference handling.
- Polished Radio Hardware parity by separating backend switching from LoRa parameters and keeping preset/summary views compact.
- Improved GPS layout, globe sizing, land rendering, and map/globe balance after parity testing.
- Tightened map, topology, and statistics UI around explicit empty states, invalid coordinates, prefix conflict width controls, and stable active-range counts.
- Improved update/version display, mobile companion layout, Safari/browser compatibility fallbacks, and high-throughput pipeline rendering behavior.
- Updated terminal and login ASCII artwork to use the same openHop wordmark without clipping.

### Fixed
- GRP_TXT packet rows and Dashboard Chat Activity now preserve decoded content across live packets, historical backfill, companion-message fallbacks, and channel discovery timing.
- Decryption pipeline no longer drops queued channel decrypts while busy and syncs inline-decrypted WebSocket packets into the chat feed.
- Contacts MapLibre ignores invalid latitude/longitude values instead of crashing or blanking the map.
- Map and topology statistics stabilize around invalid-coordinate filtering, active range calculations, and path-prefix width selection.
- Packet feed and pipeline reactivity bugs that caused freezes or stale arrays under high packet throughput.
- MeshGraph initialization and loader hangs.
- Terminal xterm initialization race caused by skeleton/ref timing.
- Safari compatibility issues around `requestIdleCallback`, `crypto.subtle`, `.at()`, and `AbortSignal.timeout`.
- Companion frame-server client sessions are no longer evicted while active, and auto-connect is gated when an external frame-server client is present.
- Sensor Readings render nested `hardware_stats`/`pymc_modem` payloads instead of showing raw JSON blobs or `n/a` for valid nested values.
- Memory diagnostics now match the default UI tracing workflow rather than acting like a one-shot snapshot.
- Login branding no longer clips the openHop ASCII wordmark and no longer uses stale pyMC footer/logo links.
- Radio Hardware switching preserves required SX1262 pin configuration after backend changes.
- Built production chunks avoid previous circular dependency, minifier, and cross-chunk React/reference failures observed in earlier builds.

## [0.9.293] - 2026-02-27
### Changed
- Move GRP_TXT decoded content pipeline to main thread for reliability

## [0.9.292] - 2026-02-27
### Fixed
- Channel name (`#channel`) missing from decryption worker output

## [0.9.291] - 2026-02-27
### Fixed
- GRP_TXT decoded content pipeline — sender names, channel badges, and decoded text now display correctly in packet list rows

## [0.9.290] - 2026-02-27
### Fixed
- MapLibre font 404 errors and API token endpoint routing errors

## [0.9.289] - 2026-02-27
### Fixed
- Remove `manualChunks` to eliminate circular chunk dependencies crashing production builds

## [0.9.288] - 2026-02-26
### Fixed
- Replace Terser with esbuild minification — Terser multi-pass was reusing variable names across libraries in the same chunk, overwriting React before the export statement

## [0.9.287] - 2026-02-26
### Fixed
- Merge `@tanstack/react-virtual` into vendor-core chunk — fixes `useLayoutEffect` undefined crash from broken cross-chunk React reference

## [0.9.286] - 2026-02-26
### Fixed
- Reset initialized flag on teardown so React StrictMode re-mount restores all polling (stats, packets, hardware)

## [0.9.285] - 2026-02-26
### Changed
- Production hardening — `fetchApi` timeout, interval leak fixes, bundle surgery, auth redirect, circular dependency fix, `useStore` decomposition, `PacketCache` tier consolidation, worker resilience, dead code removal, 160 tests

## [0.9.284] - 2026-02-26
### Fixed
- Link health popup dark mode color adjustment

## [0.9.283] - 2026-02-26
### Fixed
- Mobile sparkline loader update

## [0.9.282] - 2026-02-26
### Fixed
- Minor UI enhancements

## [0.9.281] - 2026-02-26
### Fixed
- Various UI refinements

## [0.9.280] - 2026-02-25
### Fixed
- Map controls finesse and minor UI fixes

## [0.9.279] - 2026-02-25
### Changed
- Noise floor chart trendline upgraded from median-SMA to LOESS algorithm
- Added trendline toggle to noise floor chart
- Minor UI refactoring and performance improvements

## [0.9.278] - 2026-02-24
### Added
- Link-quality visualization on Contacts map

## [0.9.277] - 2026-02-17
### Fixed
- Remove glow from pyMC ASCII logo on login page

## [0.9.276] - 2026-02-16
### Changed
- General improvements and refinements

## [0.9.275] - 2026-02-16
### Fixed
- Chart rendering fix

## [0.9.274] - 2026-02-16
### Changed
- UI polish, packet cache overhaul, sidebar refinements

## [0.9.273] - 2026-02-16
### Fixed
- Mobile breakpoint finessing

## [0.9.272] - 2026-02-16
### Changed
- Stability improvements

## [0.9.271] - 2026-02-16
### Added
- Interactive ASCII wave effect on login logo

## [0.9.269] – 0.9.270 - 2026-02-16
### Changed
- Link quality radar and sidebar refinement
- Stable build checkpoint

## [0.9.268] - 2026-02-15
### Added
- "All [X]" badge added to channel filter

## [0.9.267] - 2026-02-15
### Changed
- Nicer buttons for stats chart filters

## [0.9.266] - 2026-02-15
### Fixed
- Chart memory issues at 90-day / 350K+ packet depth

## [0.9.265] - 2026-02-15
### Fixed
- Miscellaneous fixes

## [0.9.264] - 2026-02-15
### Fixed
- Stack overflow fix for large datasets

## [0.9.261] – 0.9.263 - 2026-02-15
### Fixed
- Packet analyzer filter bug when in Total Scatterplot view
- Filtering glitch in analyzer

## [0.9.260] - 2026-02-15
### Fixed
- Time window selector above 14-day range

## [0.9.259] - 2026-02-15
### Changed
- Expanded time range options

## [0.9.258] - 2026-02-15
### Added
- Packet Analyzer filter panel
- TX delay overhaul
- Chart and polar UX refinements

## [0.9.257] - 2026-02-15
### Changed
- Adjusted global flood card UX

## [0.9.256] - 2026-02-15
### Fixed
- Transport Keys global flood policy now persists across navigation via localStorage fallback
- Toggle shows red indicator dot when deny is active

## [0.9.255] - 2026-02-15
### Fixed
- System stats page mobile breakpoint refinement

## [0.9.254] - 2026-02-15
### Changed
- Sign-in page animation polish

## [0.9.253] - 2026-02-15
### Changed
- Sign-in page color adjustments

## [0.9.252] - 2026-02-15
### Fixed
- Mobile breakpoint finesse

## [0.9.251] - 2026-02-15
### Changed
- Global horizontal padding adjustment for content area

## [0.9.250] - 2026-02-14
### Added
- Netherlands hash channel decoding (source: LetsMesh forum)

## [0.9.249] - 2026-02-14
### Changed
- CSS architecture improvements

## [0.9.248] - 2026-02-14
### Changed
- Packets and contacts list refinements

## [0.9.245] – 0.9.247 - 2026-02-13
### Changed
- UI cleanup pass — consolidating style classes, general cleanup
- UI improvements and refinements

## [0.9.244] - 2026-02-12
### Changed
- Style consolidation and neomorphic adjustments

## [0.9.243] - 2026-02-12
### Fixed
- Hello animation terminal fix

## [0.9.240] – 0.9.242 - 2026-02-12
### Changed
- Terminal header design iterations (v3, v4)
- Terminal intro singularity burst implosion ASCII animation

## [0.9.237] – 0.9.239 - 2026-02-12
### Fixed
- Terminal finesse and header styling

## [0.9.236] - 2026-02-11
### Added
- Terminal easter eggs

## [0.9.235] - 2026-02-11
### Changed
- Terminal shell continued refinement — command guide, easter eggs

## [0.9.234] - 2026-02-11
### Changed
- Terminal finesse

## [0.9.233] - 2026-02-11
### Changed
- Terminal cleanup

## [0.9.232] - 2026-02-11
### Changed
- Terminal shell — full parity, enhanced function

## [0.9.231] - 2026-02-10
### Added
- Upstream terminal parity with full pyMC mesh shell experience

## [0.9.229] – 0.9.230 - 2026-02-10
### Added
- Room Server full-TUI mode system

## [0.9.227] – 0.9.228 - 2026-02-10
### Added
- Room Server support — initial implementation and refinements

## [0.9.226] - 2026-02-09
### Changed
- Circular link quality radar for more accurate reports
- Preview: CRC error card (awaiting backend support)

## [0.9.225] - 2026-02-06
### Changed
- UI kit migration work

## [0.9.224] - 2026-02-06
### Changed
- Major UI/UX upgrade pass

## [0.9.223] - 2026-02-05
### Fixed
- Bug fix

## [0.9.222] - 2026-02-05
### Added
- `window.diagnoseBulkFetch()` debug utility

## [0.9.221] - 2026-02-05
### Fixed
- DNS rate limit safety buffer

## [0.9.220] - 2026-02-05
### Fixed
- Fallback sequential packet request for systems that choke on parallel chunks

## [0.9.219] - 2026-02-05
### Changed
- Reduced packet bulk pull parallelism and chunk size — optimizing for all devices including Luckfox and older Pis

## [0.9.218] - 2026-02-05
### Added
- Discovered contacts filter
- Enhanced chat decoding (faster, less processor-heavy)
### Fixed
- Dashboard hover state

## [0.9.215] – 0.9.217 - 2026-02-03
### Changed
- Gzip compatibility with `bulk_packets` endpoint
- Miscellaneous fixes

## [0.9.214] - 2026-02-03
### Changed
- Major improvements across the board

## [0.9.213] - 2026-02-02
### Changed
- Continued µPlot migration and refinements

## [0.9.212] - 2026-02-02
### Added
- Browser tab name shows `pyMC: <nodename>`

## [0.9.211] - 2026-02-02
### Changed
- Updated dashboard homepage charts — µPlot, stacked bar

## [0.9.210] - 2026-02-01
### Changed
- Chat activity dashboard card layout, style, and padding refinements

## [0.9.209] - 2026-02-01
### Fixed
- Avatar for chat activity card

## [0.9.208] - 2026-02-01
### Added
- Data motion — beta particle animation system

## [0.9.207] - 2026-02-01
### Fixed
- Miscellaneous fixes

## [0.9.206] - 2026-02-01
### Changed
- Gzip compression enhancement for bulk loading

## [0.9.205] - 2026-02-01
### Fixed
- Crypto/channel-keys build fix

## [0.9.204] - 2026-02-01
### Fixed
- Build static channel-keys fix

## [0.9.203] - 2026-02-01
### Added
- Public channel decryption with whitelist decode step
- Striped packet history loading indicator
- Chat activity dashboard card
- Design system work
- Sidebar noise floor property
### Fixed
- Bug fixes and performance enhancements

## [0.9.202] - 2026-01-30
### Changed
- MapLibre basemap light/dark mode cleanup
- Modular architecture refactor and performance enhancements

## [0.9.201] - 2026-01-30
### Added
- MeshGraph second view

## [0.9.200] - 2026-01-30
### Fixed
- MeshGraph performance optimization

## [0.9.199] - 2026-01-30
### Changed
- MeshGraph beta v2

## [0.9.198] - 2026-01-29
### Fixed
- Bundle Recharts with React to fix production initialization race

## [0.9.197] - 2026-01-29
### Fixed
- Auth flow fix

## [0.9.196] - 2026-01-29
### Fixed
- TypeScript chunk race condition

## [0.9.194] – 0.9.195 - 2026-01-29
### Added
- MeshGraph beta — Cosmograph v2 based mesh node graph with basic topology visualization

## [0.9.193] - 2026-01-26
### Fixed
- MeshGraph initialization attempt 2

## [0.9.192] - 2026-01-26
### Added
- Truncated hash display with copy in contacts list
- Simplified KDE layer
- Mobile-responsive partition toolbox

## [0.9.191] - 2026-01-26
### Added
- UI 2.0 — Packet breakdown modals, Trace Report, packet interaction
- Tailwind Plus integration
- Motion+ animation library

## [0.9.190] - 2026-01-25
### Changed
- Packet breakdown r2 refinements

## [0.9.189] - 2026-01-25
### Fixed
- Packet modal `toHex()` display

## [0.9.188] - 2026-01-25
### Added
- Motion Plus and Tailwind Catalyst implementation (round 1)

## [0.9.187] - 2026-01-24
### Fixed
- TypeScript errors cleanup

## [0.9.186] - 2026-01-24
### Changed
- More robust packet view modal (testing)

## [0.9.185] - 2026-01-23
### Fixed
- Chunked byte-to-string conversion for cross-device compatibility

## [0.9.184] - 2026-01-23
### Changed
- Theme transition finesse

## [0.9.183] - 2026-01-23
### Fixed
- API connection timeout errors not auto-recovering

## [0.9.182] - 2026-01-23
### Fixed
- Allow terminal output text to be selected

## [0.9.181] - 2026-01-23
### Added
- New light mode theme: Ribbon

## [0.9.180] - 2026-01-23
### Fixed
- `useStealthStore.getState()` subscribes to both stores using hooks at the component level

## [0.9.179] - 2026-01-23
### Fixed
- Upstream stealth injection for full local feature compatibility

## [0.9.178] - 2026-01-23
### Changed
- UI/chart enhancements and systemizing
- Stealth mode topology test

## [0.9.177] - 2026-01-23
### Changed
- More UI adjustments

## [0.9.176] - 2026-01-23
### Changed
- UI style adjustments

## [0.9.175] - 2026-01-23
### Changed
- Mobile refinements and color refinements

## [0.9.174] - 2026-01-22
### Added
- Expanded System Stats page — network use, memory, disk, and top processes

## [0.9.173] - 2026-01-22
### Added
- Hex/Base64 ID key converter in terminal for private key generation
- System colors for light/dark mode cross-compatibility — semantic and utility use decoupled from themes

## [0.9.172] - 2026-01-21
### Added
- Base64/hex forward and backward conversion in Terminal

## [0.9.171] - 2026-01-21
### Fixed
- Simplify upgrade to binary choice menu
- Upgrade binary UI fix

## [0.9.170] - 2026-01-21
### Changed
- New manage.sh wrapper architecture — defers all Repeater and Core tasks to upstream manage.sh
- Tested on Zero 2W with standard installation folders

## [0.9.169] - 2026-01-21
### Fixed
- Uninstall always works — shows detected components, removes self

## [0.9.168] - 2026-01-21
### Fixed
- Uninstall now removes console, clone, and self

## [0.9.167] - 2026-01-21
### Added
- Upgrade now offers component selection checklist

## [0.9.165] – 0.9.166 - 2026-01-21
### Added
- Experimental wrapper installer (manage.sh.new)

## [0.9.164] - 2026-01-21
### Changed
- manage.sh.new script testing

## [0.9.163] - 2026-01-20
### Fixed
- `get_repeater_version()` uses pip; add version summary to TUI menu

## [0.9.162] - 2026-01-20
### Added
- Full installer `print_completion()` includes version and branch for pyMC_Repeater

## [0.9.161] - 2026-01-20
### Fixed
- Map rendering fix

## [0.9.160] - 2026-01-20
### Fixed
- Basemap map initialization timing

## [0.9.159] - 2026-01-20
### Added
- Light mode map (auto-switch with theme)

## [0.9.158] - 2026-01-20
### Fixed
- Ghost packet accumulation fix

## [0.9.157] - 2026-01-20
### Added
- WebSocket authentication

## [0.9.156] - 2026-01-20
### Changed
- Updated received dashboard card — total RF vs unique
- Removed deduplicated packets for more accurate dashboarding and enhanced Topology/Viterbi/GhostBuster
- Various UI/UX refinements and enhanced packet chunk loading

## [0.9.155] - 2026-01-20
### Fixed
- 126K packet stack overflow fix
- Add unique packet tracking
- Filled pills with WCAG contrast compliance

## [0.9.154] - 2026-01-19
### Changed
- Enhanced WebSocket LiveDot functionality

## [0.9.153] - 2026-01-18
### Fixed
- Reduce WebSocket activity dot size by 60%

## [0.9.152] - 2026-01-18
### Changed
- README update with animated GIF demos
- Release summary tooling

## [0.9.151] - 2026-01-18
### Changed
- Minor enhancements

## [0.9.150] - 2026-01-18
### Changed
- UI enhancements

## [0.9.149] - 2026-01-18
### Changed
- UI enhancements, data-box class, theme refinements

## [0.9.148] - 2026-01-18
### Added
- WebSocket support for near-realtime packet ingestion

## [0.9.147] - 2026-01-18
### Changed
- Enhanced session memory handling
- Lazy-load 3d/7d/14d buckets until user requests (default 24h pull)
- Enhanced loading skeleton/shimmer effects

## [0.9.146] - 2026-01-18
### Fixed
- Theme switch bug fix — P3-aware color parsing

## [0.9.145] - 2026-01-18
### Added
- Breeze-inspired color theme
- Theme management implementation
- Theme cohesion pass
- Scientific color maps with theme-aware selection

## [0.9.144] - 2026-01-17
### Changed
- Remove unused patches

## [0.9.143] - 2026-01-17
### Added
- Noise floor P10 trend monitoring
- SX1264 settings tuned RSSI/SNR reception scoring

## [0.9.142] - 2026-01-17
### Changed
- Massive Contacts + Map performance upgrade

## [0.9.141] - 2026-01-17
### Fixed
- Bug fix

## [0.9.140] - 2026-01-17
### Fixed
- Cross-platform MapLibre support

## [0.9.139] - 2026-01-16
### Changed
- Packet Analyzer chart finessing
- Significant refactor/cleanup
- Major performance efficiencies
- Map UI refresh and performance enhancements

## [0.9.138] - 2026-01-15
### Added
- API specification documentation (human-readable markdown)
- Phase 9 topology API with link symmetry and disambiguation hints
- Authentication section in API docs

## [0.9.137] - 2026-01-15
### Fixed
- Map UI update

## [0.9.136] - 2026-01-15
### Changed
- Map enhancements, topology layer enhancements, performance improvements
- Neighbor link scoring and display

## [0.9.135] - 2026-01-15
### Fixed
- Font fix and Statistics page layout update

## [0.9.134] - 2026-01-15
### Changed
- Packet analyzer, ghost buster, better thread management, packet traces
- Various performance improvements and minor design tweaks

## [0.9.133] - 2026-01-13
### Added
- Packet Analyzer card with raw packet scatter plot
- Density-aware opacity and distribution diagnostics
- Utilization threshold bands
- Heatmap-colored scatter dots by packet type
- Bottom legend with hover data support
- Time-range-aware hover highlighting and dynamic Y-axis scaling

## [0.9.132] - 2026-01-12
### Changed
- Type Distribution chart enhancements
- Link Quality clipping fix
- Noise floor chart enhancements
- Skeleton loader
- Various small performance enhancements

## [0.9.131] - 2026-01-12
### Changed
- Link quality radar accuracy improvements

## [0.9.130] - 2026-01-11
### Changed
- Performance updates, new packet type distribution graph
- Link quality radar enhancements, MapLibre performance enhancements

## [0.9.129] - 2026-01-10
### Added
- 3D map features
- Viterbi HMM path disambiguation
- Upgraded topology logic
- Synced with pyMC_Repeater upstream dev branch
- Various performance enhancements

## [0.9.128] - 2026-01-09
### Changed
- Performance enhancements

## [0.9.127] - 2026-01-07
### Changed
- Link quality radar zoom feature and cleanup work

## [0.9.126] - 2026-01-06
### Changed
- Performance upgrades to backend-frontend API calls and data crunching

## [0.9.125] - 2026-01-05
### Changed
- Mesh Health section cleanup

## [0.9.124] - 2026-01-05
### Fixed
- Fullscreen map headroom fix for desktop

## [0.9.122] - 2026-01-04
### Reverted
- Roll back to v0.9.121 — remove crypto/auth/SSL changes

## [0.9.121] - 2026-01-04
### Changed
- Minor aesthetic change — link quality accent colors

## [0.9.120] - 2026-01-04
### Fixed
- Patch UI switching issue — update `/src/types` with `web_path`

## [0.9.119] - 2026-01-04
### Added
- Comprehensive UI polish
- UI switcher
- Region/transport keys manager
- API tokens manager
- Refreshed color palette
- Enhanced deep database retrieval

## [0.9.118] - 2026-01-02
### Changed
- MapLibre contrast adjustment — text/roads, popup instantiation on contacts click-for-focus
- PrefixConflictBadge added to node popup

## [0.9.116] – 0.9.117 - 2026-01-02
### Changed
- MapLibre CARTO Dark Matter contrast adjustments (multiple iterations)

## [0.9.115] - 2026-01-02
### Fixed
- manage.sh fix

## [0.9.114] - 2026-01-02
### Changed
- manage.sh update — installer/upgrade defaults to `feat/dmg` branch
- Revised README.md

## [0.9.113] - 2026-01-02
### Changed
- Map accessibility/sizing update, login background and fonts

## [0.9.112] - 2026-01-02
### Added
- Wave background on login screen

## [0.9.111] - 2026-01-02
### Fixed
- Move collab credit below login card
- Match WCM text style to pyMC, enlarge WCM logo

## [0.9.110] - 2026-01-02
### Added
- Redesigned login screen with new branding, powered-by card, MeshCore wordmark SVG, and mono font

## [0.9.109] - 2026-01-02
### Added
- Replace plaintext logo with SVG in sidebar and login

## [0.9.107] – 0.9.108 - 2026-01-02
### Fixed
- WCM logo fills container, larger with soft stroke on login
- Larger WCM logo with glass card border and shadow

## [0.9.106] - 2026-01-02
### Added
- Updated WCM logo and link to wcmesh.com

## [0.9.105] - 2026-01-02
### Changed
- Updated WCMesh logo

## [0.9.104] - 2026-01-02
### Added
- PrefixConflictBadge on Contacts list
- Release automation script (`release.sh`) for private repo

## [0.9.103] - 2026-01-02
### Fixed
- Airtime Utilization chart fills card height with proper legend spacing

## [0.9.102] - 2026-01-02
### Changed
- Enterprise-grade documentation and accessibility for chart components

## [0.9.101] - 2026-01-02
### Fixed
- Remove `position:relative` from glass-sidebar, add to desktop sidebar

## [0.9.100] - 2026-01-02
### Fixed
- Restore `w-64` to desktop sidebar, remove CSS width override

## [0.9.99] - 2026-01-02
### Fixed
- Desktop sidebar width CSS — Tailwind 4 JIT workaround
- Mobile layout — ensure main content takes full width

## [0.9.98] - 2026-01-02
### Added
- Heatmap as top strip with blur and legend improvements

## [0.9.97] - 2026-01-02
### Added
- Spectrogram-style heatmap with Batlow scientific color scale

## [0.9.96] - 2026-01-02
### Added
- Adaptive trails and percentile normalization for heatmap density

## [0.9.95] - 2026-01-02
### Added
- Vertical heat trails with 20% Y-axis headroom

## [0.9.94] - 2026-01-02
### Fixed
- Heatmap resolution adjustment to 160×40

## [0.9.93] - 2026-01-02
### Added
- HSL color gradients and doubled heatmap resolution on AirtimeSpectrum

## [0.9.92] - 2026-01-02
### Fixed
- Reduce heatmap blur to 1.5 on NoiseFloor and AirtimeSpectrum charts

## [0.9.91] - 2026-01-02
### Changed
- Default theme changed to Water at 60% opacity

## [0.9.90] - 2026-01-02
### Fixed
- Remove duplicate glass-card from MiniWidget, refine widget CSS

## [0.9.85] – 0.9.89 - 2026-01-02
### Fixed
- Safari WebGL map crash fix
- Safari map WebGL and brighter glass styling
- Glass surface tint instead of backdrop brightness
- Revert Safari WebGL props that broke map initialization
- Surface tint gradient fix for stacking with other bg layers

## [0.9.84] - 2026-01-02
### Changed
- Enhanced airtime chart lines and heatmap visualization

## [0.9.83] - 2026-01-02
### Fixed
- Dim glass reflections, map frame visibility, chart-container isolation

## [0.9.82] - 2026-01-02
### Changed
- Per-background brightness defaults, blur settings, restored dark mode reflex

## [0.9.81] - 2026-01-01
### Changed
- Standardized glass effect — 8px blur, 0.9 brightness, stronger map frame

## [0.9.80] - 2026-01-01
### Changed
- Standardized blur to 8px across magma/water/ribbons/folds themes

## [0.9.79] - 2026-01-01
### Fixed
- Glass-card-frame z-index for map overlay visibility

## [0.9.78] - 2026-01-01
### Changed
- Liquid glass tuning — brightness 0.75, tint 15%, per-theme blur

## [0.9.77] - 2026-01-01
### Added
- Dynamic Y-axis for airtime utilization chart

## [0.9.74] – 0.9.76 - 2026-01-01
### Added
- 4K background images, Kanagawa Wave theme
### Changed
- Simplified glass card styling
- Theme-aware blur tuning

## [0.9.67] – 0.9.73 - 2026-01-01
### Changed
- Glass card refinement pass — removed SVG displacement filter, kept blur + shadows
- Map card glass frame overlay cleanup
- Surface saturation tuning
- Darkened glass backdrop with reflection gradients (multiple iterations)

## [0.9.48] – 0.9.66 - 2026-01-01
### Added
- Liquid glass effect with multi-layered box-shadows
- Liquid glass applied to toggle-group and dark mode reflexes
- Complete liquid glass implementation across all card styles
- Centralized liquid glass design system
- SVG displacement filter experiments (ultimately reverted)
- Dynamic rounded-rectangle displacement map
### Changed
- Extensive glass card tuning (blur intensity, displacement strength, brightness)

## [0.9.43] – 0.9.47 - 2026-01-01
### Changed
- Glass card dimensionality with enhanced inner glow and highlight gradient
- Corrected glass card lighting physics
- Reduced fallback backdrop opacity to 33%
- Shrunk gradient highlight to 25% of card height
- Unified glass-card styling for data-card and chart-container

## [0.9.41] - 2026-01-01
### Added
- JWT token auto-refresh to prevent session timeouts

## [0.9.37] – 0.9.40 - 2026-01-01
### Changed
- Increased glass card backdrop blur intensity (8px → 16px)
- Cross-browser `backdrop-filter` support with `@supports` fallbacks
- Theme-derived darkest color for card fallback backgrounds
- Simplified glass card system

## [0.9.30] – 0.9.36 - 2026-01-01
### Added
- JWT authentication login page
### Fixed
- Auth flow error handling and logging
- Auth store initialization crash
- Direct localStorage check to avoid Zustand persist crash
- Replaced Zustand auth store with simple auth utilities
- Force page reload after login to reinitialize with token
- Auth token added to `packet-cache.ts` direct fetch call

## [0.9.25] – 0.9.29 - 2026-01-01
### Added
- Airtime chart with EMA trend lines and SVG heatmap
### Changed
- Subtle airtime heatmap with percentile normalization
- Max-based heatmap normalization, dimmed opacity
- EMA trend line initialization fix
- Optimized heatmap rendering with typed arrays and pre-computed strings

---

## [0.9.0] – [0.9.24] - 2025-12-31

### Wardriving Coverage Heatmap
- Wardriving coverage heatmap overlay with visibility toggles
- Iterated through HeatmapLayer → HexagonLayer → ScatterplotLayer → H3HexagonLayer
- 24-step Inferno color scale for H3 hexagon wardriving overlay
- Bell curve color mapping, dynamic weight (successRate × recencyWeight)
- High-precision `/get-samples` endpoint (~19m vs ~600m resolution)
- Multi-factor heatmap weight (observed × SNR × recency)
- WebGL context recovery handling
- Accept `/get-samples` URL directly in wardriving modal

---

## [0.8.0] – [0.8.9] - 2025-12-31

### Added
- Wardriving coverage heatmap overlay (initial implementation)
- Wardriving state migrated to Zustand store for persistence
- Consolidated deck.gl layers into shared overlay
### Fixed
- Heatmap URL handling and deck.gl migration
- Shallow comparison in Zustand selectors to prevent re-render loop
- Heatmap colors normalized by success rate

---

## [0.7.0] – [0.7.54] - 2025-12-27 – 2025-12-31

### Added
- Bento-box layout system for rhythmic, harmonious layouts
- Terminal liquid glass autocomplete effect
- Wardriving overlay button relocated above legend
- Animated pulse effect and cascading glow for neighbor edges
- Transparent map water layers (liquid glass alpha matte)
- Subtle arc curve on neighbor edges (evolved to deck.gl 3D arcs at 5000m altitude)
- Node pulse highlights synced with neighbor arc animation
- DIO2 RF switch patch for SX1262 radios (later reverted)

### Changed
- Statistics, System, Settings page layouts reorganized
- Mobile-optimized Terminal with removed merged upstream patches
- Node popup redesigned with improved clarity and data confidence
- Terminal-inspired color theme refactor
- All colors connected to CSS variable system
- Default theme changed to Gotham (black) at 66% brightness
- Recent Packets card shows most recently heard first
- Simplified hub/gateway classification using percentage-only thresholds
- Zero-hop neighbor detection improved for FLOOD-routed ADVERTs
- Link Quality chart shows all contacts, grays non-neighbors
- Modular mesh-topology architecture split
- Polar chart dots sorted: gray first, then SNR worst→best

### Fixed
- TX factor display and map legend tooltips
- TX power clamped to 22 dBm (SX1262 chip max)
- Solid tooltip backgrounds across all themes
- Terminal autocomplete layering and z-index issues
- Hidden contacts propagation
- Client-side performance and memory optimizations

---

## [0.6.57] – [0.6.83] - 2025-12-27

### Added
- Terminal page with command interface
- MeshCore CLI parity for Terminal
- Full `get`/`set` command support with MeshCore config parity
- Private key API (PATCH 1 v4, PATCH 6)
- Live config updates without restart (PATCH 1 v5)
- Increase advert interval max to 10080m (1 week)
- Color-coded help text with semantic differentiation
- Cross-platform block cursor for Terminal
- Dual-repo automated publishing infrastructure
- Standardized UI typography on Logs, Packets, Contacts pages

### Fixed
- Handle diverged git history in self-update
- Terminal loading sequence no longer loops infinitely
- `crypto.randomUUID` polyfill for HTTP contexts
- Terminal data mapping and macOS Tahoe styling
- Autocomplete for multi-word commands
- Reduce Terser obfuscation to fix black screen
- CI packages from pre-built `dist/` instead of building from source

---

## [0.6.0] – [0.6.56] - 2025-12-23 – 2025-12-27

### Added
- Neighbor visualization and gateway hub detection
- Last-hop neighbor detection from packet paths
- Neighbors filter on Contacts page
- Quick neighbor detection without deep analysis
- Calm topology visuals — gray edges, hover reveals type, neighbor ring overlay
- ADVERT-only filter for direct RF neighbor detection
- MapLibre GL JS implementation for ContactsMap (full Leaflet parity)
- PathMap ported to MapLibre
- Node sparklines with gradient health coloring
- Redesigned node popup with 12-column grid layout
- Complete path visualization with Source and Destination in Path Map
- DisambiguationCard on Statistics page
- Mesh Health widget suite
- Background sparkline computation
- Auto-advert on startup to wake up radio
- Show before→after versions on upgrade
- Console-only vs Full Stack install option

### Changed
- Signal icons updated to Lucide variants
- Neighbor edges styled as dashed green lines → yellow indicator
- MeshCore packet constants corrected
- Progressive loading for large packet sets
- Comprehensive performance optimizations
- Complete ESLint delinting for React Compiler compatibility
- Contact list icons updated by device type
- Centralized page layouts into PageLayout component

### Fixed
- Room server detection, "Chat Node" → "Companion" normalization
- Signal strength only for bidirectional neighbors
- Coordinate filtering (0,0 Africa bug)
- Infinite re-render loop in sparkline store
- Cross-platform gesture support for map zoom

---

## [0.5.0] – [0.5.167] - 2025-12-17 – 2025-12-23

### Added
- Unified ThemeContext architecture with background handling
- Map mesh topology graph with confidence-weighted edges
- Multi-factor confidence scoring for path analysis
- Centralized prefix disambiguation system
- Dominant forwarder boost for rooftop gateway detection
- Source-geographic correlation for prefix disambiguation
- Recursive disambiguation using next-hop anchor correlation
- Loop detection (H₁ homology) for mesh topology
- Hub badges in Discovered Nodes with link quality topology
- Intelligent packet caching for consistent topology
- Two-phase packet loading (1K quick start, 20K background)
- Edge z-ordering, thicker strong links
- Topology computation moved to Web Worker
- Deep Analysis button with progress modal
- TX delay recommendations in node popups (all nodes)
- Contacts page sorting, click-to-zoom, and search bar
- Weak topology edges layer
- 7-phase advanced topology analysis system
- PathHealth ↔ Map integration
- Cross-platform fullscreen map support (iOS/mobile)
- Network Composition card and room server icon
- 3D terrain map with MapLibre GL + deck.gl (later reverted to Leaflet-only)
- Hover brightness effect on map node markers
- Neighbor edge trace animation
- ESC key support to close all modals
- Enhanced PathMap with source node and hover highlighting
- Solo Hubs filter with staggered fade animation

### Changed
- ContactsMap and PathMap restyled (node colors, edge thickness, animations)
- Edge animation state synchronization
- Map node styling — deep royal blue, thicker rings
- Background images moved to `/assets/` for CherryPy static serving
- Spectrum analyzer style airtime chart with multiple visualization modes
- True spectrogram with bilinear splat, blur, and Inferno colormap

### Fixed
- Background images display with theme switching
- Prefix collision between local node and direct neighbor
- Local node edge detection and z-index
- Map transition smoothness for node selection
- Various disambiguation confidence threshold tuning

---

## [0.4.1] – [0.4.29] - 2025-12-16 – 2025-12-17

### Added
- SWR caching, skeleton loading, and prefetch for snappier UX
- Version number and animated wifi icon in sidebar
- Mixed-font branding typography for pyMC CONSOLE
- Redesigned Packets page with mobile-first UX and enhanced data display
- Time range and signal filters
- Responsive breakpoints and packet detail modal
- Unified packet row layout across dashboard and packets page

### Changed
- Sidebar branding simplified
- Component selection and version tracking for upgrades
- Prefer curl over wget for dashboard downloads

### Fixed
- Re-exec manage.sh after self-update during upgrade
- Portal-based PacketDetailModal to escape overflow:hidden
- Background transparency and z-index stacking for themes
- Body background fix so theme backgrounds display correctly

---

## [0.3.0] – [0.3.1] - 2025-12-16

### Added
- Dashboard installed to separate directory, preserving upstream Vue.js

### Fixed
- Trailing slashes removed from navigation links for SPA compatibility

---

## [0.2.0] – [0.2.2] - 2025-12-16

### Added
- GitHub Actions release workflow
- Simplified static file serving patch

---

## [0.1.0] - 2025-12-16

### Added
- Initial commit: pymc_console Next.js dashboard for pyMC_Repeater
- manage.sh installer with TUI (radio config, GPIO selection, progress bars)
- Client-side bucketed stats and utilization computation
- Upstream pyMC_Repeater installer wrapper architecture
- Vite + React Router migration (true SPA)
- Error boundaries for page and map errors
- Fullscreen map with skeuomorphic markers
- Neighbor signal strength lines
- Noise floor heatmap scatter visualization
- Temperature gauge with gradient zones
- System Resources time-series chart with Web Worker polling
- Packet types treemap chart
- TX Delay Calculator card
- Airtime utilization chart with smoothing algorithms
- Link Quality polar neighbor plot with radar pulse animation
- Brightness slider gesture control
- Dual-theme duotone chart palette

---

[0.9.294]: https://github.com/Treehouse-00/pymc_console/releases/tag/v0.9.294
[0.9.293]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.293
[0.9.292]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.292
[0.9.291]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.291
[0.9.290]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.290
[0.9.289]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.289
[0.9.288]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.288
[0.9.287]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.287
[0.9.286]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.286
[0.9.285]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.285
[0.9.278]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.278
[0.9.271]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.271
[0.9.258]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.258
[0.9.0]: https://github.com/dmduran12/pymc_console/releases/tag/v0.9.0
[0.8.0]: https://github.com/dmduran12/pymc_console/releases/tag/v0.8.0
[0.7.0]: https://github.com/dmduran12/pymc_console/releases/tag/v0.7.0
[0.6.0]: https://github.com/dmduran12/pymc_console/releases/tag/v0.6.0
[0.5.0]: https://github.com/dmduran12/pymc_console/releases/tag/v0.5.0
[0.3.0]: https://github.com/dmduran12/pymc_console/releases/tag/v0.3.0
[0.2.0]: https://github.com/dmduran12/pymc_console/releases/tag/v0.2.0
