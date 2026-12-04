## Install and configure

1. Use Home Assistant 2026.11.0 or later. Place Home Assistant and the AquaNot controller on a trusted local network where Home Assistant can reach the controller over local HTTP.
2. In **Settings → Marketplace**, choose **Add from link** and paste the [project repository URL](https://github.com/loaderup/zoeller-aquanot-fit-local). You can also [open the repository in Marketplace](https://my.home-assistant.io/redirect/marketplace_repository/?owner=loaderup&repository=zoeller-aquanot-fit-local&category=integration).
3. Install the integration and restart Home Assistant if Marketplace prompts you to do so.
4. Go to **Settings → Devices & services → Add integration**, select **Zoeller AquaNot Fit Local**, and enter the controller’s private IPv4 address. Your router’s device list can help you find it.
5. Open the Home Assistant device page and check **Connection status**, **Connectivity**, and **Battery voltage**.

## When readings stop updating

- Confirm the controller is online and reachable from Home Assistant. If its IPv4 address changed, use **Reconfigure** on the existing integration entry to preserve the device and entity IDs.
- Check **Last poll failure** and **Poll success rate (24h)** for intermittent failures. Cached measurements can remain on the device page with a last-known label. Check live alarm entities separately.
- For a high-water automation, alert when the entity turns `on`, clear it on a fresh `off` reading, and treat `unavailable` as a separate monitoring fault. Keep the controller’s built-in alarm enabled.

## Share diagnostics

In AquaNot Fit Local 1.0.2 and later, go to **Settings → Devices & services → Zoeller AquaNot Fit Local** as a Home Assistant administrator. Open **Zoeller AquaNot Fit Local settings** or select the integration’s **Configure** gear, then choose **Download diagnostics**. The report includes firmware versions, connection states, and poll counts. It excludes network addresses, device identifiers, credentials, and raw telemetry.

When [opening an issue](https://github.com/loaderup/zoeller-aquanot-fit-local/issues), include the controller model and firmware, the Home Assistant and integration versions, and the export if available. Leave private network details out of public reports.

[Wiki home](https://github.com/loaderup/zoeller-aquanot-fit-local/wiki) · [Entity reference](https://github.com/loaderup/zoeller-aquanot-fit-local#entities)
