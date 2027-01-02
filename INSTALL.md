# Installing and migrating to waev:outpost

New waev:outpost versions are delivered as the **waev.outpost application UI plugin** for [openHop Repeater](https://github.com/openhop-dev/openhop_repeater). **v0.9.394 is the final legacy standalone release** from `pymc_console-dist`. Existing standalone users can move to the plugin without uninstalling their old files or resetting Repeater.

- [Install from the catalogue](#install-from-the-catalogue-recommended)
- [Open a plugin that asks for the openHop login](#open-a-plugin-that-asks-for-the-openhop-login)
- [Check chat before upgrading](#check-chat-before-upgrading)
- [Check Route history access](#check-route-history-access)
- [Migrate an existing standalone installation](#migrate-from-the-standalone-install)
- [Install a downloaded wheel](#install-a-plugin-wheel)
- [Recover the built-in Repeater interface](#recovery)

## Prerequisite

You need administrator access to an openHop Repeater with a running [plugin manager](https://docs.openhop.dev/projects/openhop-repeater/plugins/). Use your repeater's existing address. The examples assume the default port, 8000.

If **System → Plugins** is missing, update Repeater through its [supported installation or upgrade process](https://github.com/openhop-dev/openhop_repeater). On an existing native installation, the updated Repeater `manage.sh upgrade` must be run once as an administrator to replace the privileged upgrade helper; installing only a new Python wheel cannot replace that helper. See [Repeater's native upgrade prerequisite](https://github.com/openhop-dev/openhop_repeater/blob/dev/docs/plugins.md#native-upgrade-prerequisite).

If the Plugins page says **Plugin manager is unavailable**, resolve that before installing the UI plugin. On a native host, check `systemctl status openhop-plugin-manager`. Current Repeater Docker images run the manager alongside Repeater unless it is explicitly disabled. Use the same Plugins page in Docker and LXC; do not run the legacy standalone installer inside the container.

Repeater continues to own its radio settings, identities, credentials, database and service. UI plugin installation does not reset them. Keep using your existing Repeater login. A backend upgrade, if needed, is a separate operation from this UI migration.

## Install from the catalogue (recommended)

1. Open the **built-in Repeater interface** at your repeater's home address. If waev:outpost currently occupies that address, follow the [migration steps](#migrate-from-the-standalone-install) to switch interfaces first.
2. Open **System → Plugins → Catalogue**.
3. Find **waev:outpost** and press **Install**. Repeater downloads the approved wheel and verifies its checksum, plugin ID and version against the catalogue.

   <img src="docs/images/waev-outpost-card.jpg" width="400" alt="waev:outpost catalogue card with a floating rabbit beside the stacked Traffic chart">

4. Wait for **Complete**, close the dialog and open **Installed**. Catalogue installation enables waev:outpost automatically. Look for **RUNNING** next to the expected version. If you see **DISABLED**, press **Enable**. If you see **STOPPED** or **FAILED**, select the scroll icon (**Logs**) to see why, then the play icon (**Start**).
5. Select the external-link icon (**Open UI**) or open `/plugins/waev.outpost/` at your usual Repeater address. For example, on a local HTTP installation, use `http://<repeater-ip>:8000/plugins/waev.outpost/`. Sign in if prompted and check that **HOME** shows your station.

You can use the direct plugin address without changing the default interface. **RUNNING** means the background service has started. To record history, [enable Black Box](README.md#black-box) inside waev:outpost.

## Open a plugin that asks for the openHop login

You can keep waev:outpost as your default interface. Some plugins can’t use a login that stays in one tab. Go to **Settings → Services → Plugins** and press **Open**.

- **Sign in once** lets you enter your openHop username and password for this visit. Choose **End session** to close the plugin and clear its temporary login. Reloading waev:outpost also ends the visit. Your original sign-in stays in this tab.
- **Stay signed in** and **Save and open** share your existing login across tabs and plugins at this Repeater address for up to 90 days from sign-in. Use this only on a private device. You can also change it under **Settings → This browser → Security**.
- **Open without saving** opens the plugin directly. A plugin that requires a saved login may still ask you to sign in.

One-time sign-in requires a browser that supports [temporary storage for embedded pages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/IFrame_credentialless) and a plugin that allows embedding. Use only trusted plugins. The Repeater issues a normal session with your account’s permissions. Ending the visit clears the login in the browser. The Repeater controls when the session expires.

## Choose whether maps use external data

Before opening a map, turn off **Settings → This browser → Appearance → External map data** if you want to keep map requests local. This setting applies to the current browser. Nodes and paths still work without the basemap and terrain. Maps inside waev:companion have their own controls.

By default, the browser requests styles, fonts and tiles from CARTO (`basemaps.cartocdn.com` and its tile hosts) and may fetch elevation tiles from `s3.amazonaws.com/elevation-tiles-prod`. The providers can see the requesting IP address and the area covered by the tiles.

## Make waev:outpost the default interface

In the **built-in Repeater interface**, open **System → Configuration → Access → Web Options → Web Frontend** and select the **waev:outpost plugin** entry. Selection applies immediately and refreshes the page. The repeater's home address, `/`, now serves waev:outpost.

If the old standalone files are still installed, the built-in interface also lists **openHop Console** at `/opt/pymc_console/web/html`. That is the legacy copy, not the plugin. Select the plugin entry to use new releases.

In waev:outpost, apply or discard other configuration drafts first. Open **Settings → Services → Web frontend**, select an interface and press **Set**. Choose **Open default interface in a new tab** to verify the change. The direct `/plugins/waev.outpost/` address continues to open the enabled plugin even when another interface is the default.

## Migrate from the standalone install

This applies to copies installed from `pymc_console-dist`, its `manage.sh`, or the `pymc-ui-*` archives under `/opt/pymc_console/web/html`.

1. **Keep the existing files and Repeater configuration.** You do not need to uninstall waev:outpost, recreate your account, re-enter radio settings or remove `/opt/pymc_console`.
2. In v0.9.394, open **Configuration → Access & Security → Web Frontend**. Select **Default Frontend**. The page reloads immediately with the built-in Repeater interface. If you cannot open the current UI, use [Recovery](#recovery).
3. [Install from the catalogue](#install-from-the-catalogue-recommended) and confirm the plugin opens and shows your station.
4. Return to the built-in interface's **System → Configuration → Access → Web Options → Web Frontend** and select the **waev:outpost plugin** entry as the default.
5. For subsequent releases, use the [plugin update controls](#keeping-it-up-to-date). The old standalone `manage.sh upgrade` does not migrate to the plugin and will not deliver new plugin versions.

The migration changes where Repeater serves its UI. Its configuration, identities and login credentials stay in place. Both interfaces use the same Repeater API. Keep the same protocol, host and port to retain access to your browser origin's saved preferences; there is no need to clear browser storage.

Leave the old standalone folder in place until you are satisfied with the plugin. To switch back to the built-in interface, select **Default Frontend**. To temporarily return to the old standalone copy, choose **openHop Console** in the built-in interface while that folder still exists. waev:outpost labels this choice **waev:outpost · Standalone · Deprecated**. Your old copy keeps its installed version; the standalone channel ends at v0.9.394.

<a id="manual-update"></a>

## Keeping it up to date

### Check chat before upgrading

**Copy unsent text somewhere private first.** Built-in chat in waev:outpost 1.0.0 keeps drafts in the open tab’s memory. Reloading, closing the tab or signing out loses them. The update reloads the console. **Review saved items** can only show items the browser actually saved.

**If you send messages, update waev:companion to 1.0.13635 or later first.** Version 1.0.13634 can show a connected radio and receive messages while blocking channel messages and DMs. If the catalogue still offers 1.0.13634, wait for the Companion update before upgrading waev:outpost. You can keep your radio, channel and region settings.

**Embedded waev:companion** uses its own connection and works on stock openHop Repeater **1.1.5**.

1. Leave built-in chat and free the radio in any other app. In waev:outpost 1.0.0, select the gear icon, then **Access & services → Plugins**, and press **Refresh**. Find **Waev** (`waev.companion`), install or update it and check that it’s enabled and running.
2. Open **CHAT → Companion** in that same version of waev:outpost. Sign in if prompted and confirm the intended radio under **Settings → Connection**.
3. Open a familiar channel and check that the radio shows connected. Saved messages can appear offline. You can check this without sending anything.

**Built-in chat** in the new version lets you read messages and copy drafts. To send, use waev:companion. Connecting the built-in client requires a Repeater build that supports [secure frame sign-in](https://github.com/openhop-dev/openhop_repeater/pull/663) (`openhop.auth`). Stock **1.1.5** lacks it. HTTPS alone does not add support. If you rely on this client, wait for a compatible Repeater before updating. A working chat in 1.0.0 doesn’t prove support. Check your Repeater build’s release notes. With a compatible build and the plugin absent or disabled, use **CHAT → Companion → Open built-in chat** after updating.

**If you need to send messages, wait to update until Companion connects.** Check the [Companion bridge and HTTPS setup](README.md#connecting-to-companion) if the plugin cannot connect. Keep credentials out of WebSocket URLs.

The built-in **Connect** controls in **Settings → Radio & hardware → Companion devices** and **Settings → Mesh → Regions → Companion scopes** need the same secure sign-in. The plugin’s own settings use its separate connection. Built-in channel region overrides stay in this browser. As the repeater administrator, open **CHAT → Companion → Review saved items** when offered and choose the radio you used. Check each channel’s region in Companion before sending. Overrides don’t transfer automatically.

### Check your radio workflow

**Path Trace is preview only.** If you rely on active traces, verify a separate tool can run them before upgrading. **Statistics → Route history → Paths → Trace** follows recorded packets without transmitting. For manual adverts, pings, publishing or local Room Server posts, check which actions your [built-in openHop interface](#recovery) supports.

**Settings → Mesh → Regions → Discovery** can query selected direct repeaters. openHop may retry a submitted query even after **Stop** or **No TX**. You can still filter and refresh saved reports without transmitting. See [Sharing radio airtime](README.md#sharing-radio-airtime).

### Check Route history access

Starting with v1.0.4, **Black Box** can check packet headers in the repeater’s local database while recording. These read-only checks are on by default, even if you started recording before the upgrade. Only the owner receives the verification data. If the recorder can’t read the database, recording continues without these checks.

- To stop the checks and keep recording, open **Black Box → Recorder settings → Service → Journal** and choose **Revoke**. The choice survives a restart.
- To resume checks while recording, open **Journal** again and choose **Allow**.

**Statistics → Route history** also works without Black Box. Fewer packet groups may qualify if headers are missing. Open **Methods** to review coverage. If you see **Include journal matches**, leave it off to exclude matches with unverified headers.

### Back up and update

Back up Black Box history before updating. Repeater's configuration backup excludes plugin data. In **Black Box → Recorder settings** (**Statistics → Black Box → Status** in 1.0.0), find **Store** and press **Backup**. Select the new backup and press **Save** (**Download** in 1.0.0) to keep a second copy on your device. Keep the original on the repeater for **Restore**.

For catalogue installs, use either interface.

- **Built-in Repeater interface.** Open **System → Plugins → Catalogue** and press **Refresh** inside that tab. If the waev:outpost card offers **Update**, press it and wait for **Complete**. Verify the new version under **Installed** and reopen the plugin.
- **waev:outpost.** Open **Settings → Software update**. Under **waev:outpost plugin**, press **Check**, then **Review** when an update is available. Pressing **Update and reload** starts installation immediately. The console reloads on success. In 1.0.0, this page covers only the repeater. Open the menu and select the version beside the waev logo at the top, not the **openHop Repeater** version at the bottom. In **What's new**, press **Check** if no update is shown, then **Update**.

If an operation times out, check the installed version, status and logs before trying again. The manager may still be working.

A GitHub release is published before catalogue approval. Repeater offers the version approved in its catalogue, so a newer release may not appear immediately. Existing installations keep working if the catalogue is temporarily unavailable.

For manual updates, follow [Install a plugin wheel](#install-a-plugin-wheel). Upgrade Repeater itself separately through its own installer or container process.

### Before downgrading

1. Copy unsent text and close older Outpost tabs on every device. In the current version, open **Black Box → Recorder settings → Guests**.
2. If sharing is on, press **OFF** and confirm. Wait for **SHARING OFF** before installing an older version. **OFF** normally keeps links for **ON** to resume.
3. If **SHARING BLOCKED** says **CHECK GUEST LIST**, use **OFF → Clear**. This removes all links and leaves sharing off. Wait for confirmation and issue fresh links only when you want to share again. If you see **CHECKING STORAGE**, wait for verification or resolve the storage problem first. Do not downgrade while sharing is blocked or unconfirmed.

Older versions ignore the new guest access format but can still read older lists. Never restore old plugin settings that contain revoked links. Doing so can give those guests access again.

<a id="2b-install-by-hand"></a>
<a id="manual-install-no-managesh"></a>

## Install a plugin wheel

This is an alternative to catalogue installation, for example when you need a published version that is not yet approved in the catalogue.

1. Download the single `.whl` asset from the desired [waev-outpost-plugin release](https://github.com/Treehouse-00/waev-outpost-plugin/releases). Its name is `waev_outpost_plugin-<version>-py3-none-any.whl`.
2. If installing an older version, [turn off guest sharing first](#before-downgrading). When replacing an existing copy, [check chat](#check-chat-before-upgrading), [back up your history](#back-up-and-update), [switch to the built-in interface](#recovery) and disable waev:outpost under **System → Plugins → Installed**.
3. In the built-in interface, open **System → Plugins → Install wheel**. Choose the downloaded `.whl` file and press **Install**.
4. A fresh wheel install starts disabled. Under **Installed**, press **Enable**, confirm **RUNNING** and select the external-link icon (**Open UI**). Optionally [make it the default](#make-waevoutpost-the-default-interface).

A fresh wheel upload does not establish catalogue repository metadata. The automatic **Update** operation can therefore be unavailable; upload a newer wheel with **Install wheel** to update that installation. An upload over an existing catalogue-managed installation may retain that installation's provenance.

To move a fresh local-wheel installation onto catalogue-managed updates, reinstall the approved version through the [catalogue-install API](#automation). Check the catalogue version first and [prepare for a downgrade](#before-downgrading) if it is older than the wheel you uploaded. Installing a local wheel does not make that version catalogue-approved.

## Recovery

In waev:outpost, open **Settings → Services → Web frontend**. In 1.0.0, select the gear icon, then **Access & services → Web Frontend**. Choose **Default Frontend** and press **Set**. Open the repeater's home address `/` and verify the built-in interface appears before disabling or uninstalling the plugin.

If the UI cannot be opened but the Repeater API is reachable, restore the built-in default with an existing authenticated API token:

```bash
REPEATER_URL='http://<repeater-ip>:8000'
TOKEN='<repeater-api-token>'
curl --fail-with-body -sS -X POST "$REPEATER_URL/api/update_web_config" \
  -H "X-API-Key: $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"web":{"web_path":null}}'
```

Replace the placeholders with your repeater address and token. Read the response: confirm success and persistence, and follow `restart_required` if reported. Reopen `/`; a hard refresh may be needed. This changes only the default UI selection, not credentials or radio settings. There is no separate `/builtin` recovery URL.

If you cannot authenticate to the API, use administrator access to the host and Repeater's configuration/credential recovery process. For a native installation, restoring `web.web_path` to YAML `null` in the existing `/etc/openhop_repeater/config.yaml` and restarting `openhop-repeater` selects the built-in interface. Keep the rest of that configuration intact. For Docker or older pyMC-era paths, use the actual mounted configuration and service for that installation instead of assuming the native path.

If plugin operations fail with an unavailable manager, see [Prerequisite](#prerequisite). A missing plugin manager does not itself stop Repeater's normal radio operation.

## Automation

Use an existing Repeater API token. Replace the placeholders before running these commands:

```bash
REPEATER_URL='http://<repeater-ip>:8000'
TOKEN='<repeater-api-token>'

# Inspect the catalogue and its currently approved versions.
curl --fail-with-body -sS "$REPEATER_URL/api/plugins/catalogue" \
  -H "X-API-Key: $TOKEN"

# Install the approved waev:outpost version; this also enables it.
curl --fail-with-body -sS -X POST "$REPEATER_URL/api/plugins/catalogue_install" \
  -H "X-API-Key: $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"id":"waev.outpost"}'

# Check for an approved update for the installed plugin.
curl --fail-with-body -sS "$REPEATER_URL/api/plugins/updates?id=waev.outpost" \
  -H "X-API-Key: $TOKEN"

# Apply the update when one is available.
curl --fail-with-body -sS -X POST "$REPEATER_URL/api/plugins/update" \
  -H "X-API-Key: $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"id":"waev.outpost"}'
```

Inspect each response for success before continuing. The update endpoint needs repository metadata; use the catalogue-install operation to establish it for a fresh local-wheel installation.

For a manual wheel upload, set `REPEATER_URL` and `TOKEN` as above, then run the commands below individually. If replacing an existing copy, follow the [manual update precautions](#install-a-plugin-wheel) first.

```bash
curl --fail-with-body -sS -X POST "$REPEATER_URL/api/plugins/install" \
  -H "X-API-Key: $TOKEN" \
  -F 'wheel=@/path/to/waev_outpost_plugin-<version>-py3-none-any.whl'

curl --fail-with-body -sS -X POST "$REPEATER_URL/api/plugins/enable" \
  -H "X-API-Key: $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"id":"waev.outpost"}'
```

After confirming the plugin works at `/plugins/waev.outpost/`, select it as the default:

```bash
curl --fail-with-body -sS -X POST "$REPEATER_URL/api/update_web_config" \
  -H "X-API-Key: $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"web":{"web_path":"plugin:waev.outpost"}}'
```

The stable `plugin:waev.outpost` reference follows the installed plugin version. Confirm success, persistence and any restart requirement in the response. To restore the built-in default, use the same endpoint with `{"web":{"web_path":null}}`.

## Uninstall

First restore **Default Frontend** and confirm the repeater's home address opens the built-in UI. Then open **System → Plugins → Installed** and select the trash icon in the waev:outpost row. Leave **Also delete persistent data directory** unchecked to keep plugin data for a later reinstall, then press **Uninstall**. Repeater's own configuration and radio service are separate.

Do not remove `/opt/pymc_console` as part of plugin installation or migration. It is the independent legacy copy and can remain available for switching back.

<a id="using-managesh-recommended"></a>
<a id="only-the-latest-release-is-published"></a>

## Legacy standalone reference

The final standalone assets are retained at [v0.9.394](https://github.com/Treehouse-00/pymc_console-dist/releases/tag/v0.9.394). They belong to the retired standalone channel. New installs and upgrades should use the plugin instructions above.

A legacy installation normally consists of `/opt/pymc_console/web/html`, a separate source or installer checkout such as `~/pymc_console`, and `web.web_path` pointing to that UI directory. Its old `manage.sh install`, `upgrade` and `uninstall` commands manage those files, not Repeater plugins.

No legacy cleanup is required to use the plugin. If you later choose to remove the old files, first confirm the default UI uses the plugin or built-in interface and retain any backup you need. The old `manage.sh uninstall` also offers to remove its checkout, so read its prompts. Keep Repeater's own installation, configuration and data intact.
