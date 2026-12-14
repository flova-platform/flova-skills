# Using a device from a phone

First find out where the person got stuck: **the device is missing**, **it appears but is offline**, or **it’s online but a control is missing**. Each points to a different part of setup.

## “I just unboxed it”

In Flova App, **Devices → Add device** accepts the activation QR code on the product or its packaging. **Enter manually** is the alternative when the camera cannot scan it. The user names the device and confirms activation. The code belongs in the app, not in chat.

Activation associates the unit with the user's account. It doesn't establish the device's internet connection. A newly listed device can still need network setup.

## “My phone says this network has no internet”

For the Wi-Fi setup flow, **Device setup** uses a temporary network named `Flova-Setup-…`. The phone talks locally to the device on that network. The app's local setup page is where the user supplies their regular Wi-Fi details. Once the device accepts them and restarts, the phone needs its usual internet connection again.

- If the local page never loads, check whether the phone switched away from the temporary network or the browser lacks local network access.
- If the page worked but the device stays offline, distinguish the phone's connectivity from the device's connection to the regular network.
- Ethernet devices don't need the Wi-Fi form. Bluetooth setup depends on product and firmware support. Follow the setup method shown for this product.

## “Where do I turn it on?”

Start with the entry for that device in **Devices**. This entry, called a **device card**, can show status and quick controls. For example, a fan might have an on/off switch right there. A custom dashboard is optional.

If the switch is absent, ask whether the user owns a finished product or designs it. For an owner, check that this is the right account and unit and what controls the product offers. For a builder, compare the [template's card settings](console.md) with the published version. A missing switch alone is not a reason to build a dashboard or reset a device.

Official guides: [Adding devices](https://docs.flova-cloud.xyz/en/docs/app/devices) · [Network setup](https://docs.flova-cloud.xyz/en/docs/app/setup) · [App troubleshooting](https://docs.flova-cloud.xyz/en/docs/app/troubleshooting)
