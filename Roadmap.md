## In use today

Release [1.0.2](https://github.com/loaderup/zoeller-aquanot-fit-local/releases/tag/1.0.2) provides read-only monitoring of the Fit 508 backup controller. It exposes live alarms, measurements, pump activity, poll health, and a diagnostics export for support. The verified configuration is the standalone **508-0014 on firmware 1.44**.

## Next priorities

1. **Complete catalog review.** Follow [catalog PR #15572](https://github.com/hacs/default/pull/15572) and address any maintainer feedback. Update installation instructions after the listing is published.
2. **Verify the remaining Fit 508 packages.** Test the ProPak models below before marking them as supported. Record the firmware and which readings and alarm states were checked.
3. **Improve setup and recovery guidance.** Use reports of network dropouts and controller address changes to sharpen troubleshooting and add regression coverage where needed.

| Package | Model | Verification |
| --- | --- | --- |
| Standalone backup system | 508-0014 | Firmware 1.44 verified |
| ProPak with M53 primary pump | 508-0015 | Awaiting verification |
| ProPak with M63 primary pump | 508-0020 | Awaiting verification |
| ProPak with M98 primary pump | 508-0016 | Awaiting verification |

## How to help

If you have one of the models awaiting testing, share the model, firmware, Home Assistant version, and results in a [GitHub issue](https://github.com/loaderup/zoeller-aquanot-fit-local/issues). Follow the [diagnostics guide](https://github.com/loaderup/zoeller-aquanot-fit-local/wiki/Setup-and-Troubleshooting#share-diagnostics) for a report suitable for sharing.

The roadmap stays focused on the Fit 508 backup controller. Its pump runtime and current readings describe the **DC backup pump**. Measuring the separately powered AC primary pump requires a separate measurement.

[Wiki home](https://github.com/loaderup/zoeller-aquanot-fit-local/wiki)
