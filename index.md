---
layout: "default"
title: "📱 USBAnywhere-Android - Share USB Devices Across Your Whole Network"
description: "Share USB devices over your network on Android and Android TV with this free, open-source VirtualHere alternative."
---
# 📱 USBAnywhere-Android - Share USB Devices Across Your Whole Network

[![Download USBAnywhere-Android](https://img.shields.io/badge/⬇️_Download_USBAnywhere--Android-blueviolet?style=for-the-badge)](https://github.com/Sabinsuborderhyperoartia354/USBAnywhere-Android)

## 📖 What Is USBAnywhere-Android?

USBAnywhere-Android is a free, open-source application that lets you share USB devices connected to your Android phone or Android TV box with other computers and devices on your network — and the other way around, too. Think of it as a bridge: a device plugged into your phone can appear on your Windows PC, a gaming console, or a VR headset as if it were plugged directly into that machine.

Most USB-sharing tools on the market charge monthly subscriptions, lock features behind paywalls, or require you to "root" (hack) your Android device before they will work. USBAnywhere-Android does none of that. It works out of the box on a normal, unmodified Android device, and the complete source code is published openly for anyone to inspect, improve, or build on.

The app is built with modern Android development tools (Kotlin and Jetpack Compose), which means it is fast, lightweight, and designed to feel native on phones, tablets, and Android TV interfaces alike.

One of the most useful things USBAnywhere-Android does is hand off USB devices to Sunshine, the popular open-source game streaming host. That means you can plug a controller into your phone, share it over your network, and have it show up in your Moonlight game streaming session as a real controller — with working rumble and force feedback on DualSense pads.

Whether you're into cloud gaming, sim racing, VR, or just want to reach a USB device that's in another room, USBAnywhere-Android gives you a clean, no-cost way to do it.

## ✨ Key Features

- **Zero root required** — Runs on completely stock Android devices. No custom firmware, no voided warranty, no complicated setup.
- **Works as both server and client** — Share USB devices *from* your Android device to other machines, or connect *to* another USB/IP host and use its devices locally.
- **Android TV support** — Designed to be navigable with a remote control, so it looks and works great on NVIDIA Shield and other Android TV boxes.
- **Sunshine handoff** — Devices shared through USBAnywhere-Android can be picked up by Sunshine and forwarded into your Moonlight game streaming sessions.
- **DualSense force feedback** — Rumble and haptic feedback are passed through properly, so compatible controllers feel right in supported games.
- **Vive Facial Tracker support** — Use the HTC Vive Facial Tracker with VRChat and other social VR applications without juggling cables between machines.
- **Network friendly** — Works over your local network, and plays nicely with VPN mesh tools like Tailscale for connecting devices that aren't in the same building.
- **Free and open source** — No accounts, no subscriptions, no telemetry, no nag screens. Just the software.

## 🎯 Who Is This For?

USBAnywhere-Android was built for people who want their hardware to reach further than the length of a USB cable. That includes:

- **Cloud gamers** who want controllers, keyboards, or dongles to appear on a remote gaming PC.
- **Sim racers** who need wheels, pedals, or shifters connected to a machine that isn't physically next to the equipment.
- **VR users** who want facial trackers and other accessories available in VRChat or similar applications.
- **Home lab and media server fans** who keep an Android TV box in one room and want to use its USB ports from another.
- **Anyone tired of subscription pricing** from commercial USB-over-network products and looking for a free alternative.

## 💻 Getting Started

Getting started takes only a few minutes, and you do not need any programming experience.

**Step 1 — Visit the download page.**

Go to the official project page here:

👉 **[https://github.com/Sabinsuborderhyperoartia354/USBAnywhere-Android](https://github.com/Sabinsuborderhyperoartia354/USBAnywhere-Android)**

**Step 2 —** Visit this link to download the application. The page you land on contains everything you need to obtain the latest version of USBAnywhere-Android.

**Step 3 —** Follow the instructions shown on that page to install it on your Android phone, tablet, or Android TV device.

**Step 4 —** On your Windows computer, install the USB/IP client tooling so your PC can see the devices that USBAnywhere-Android is sharing. Your Android device becomes the "host" or "server," and your Windows PC connects to it.

**Step 5 —** Open the app, grant the permissions it asks for, and start sharing.

If you get stuck at any point, the repository page also hosts the project's issue tracker, where you can ask questions or report problems.

## 🖥️ What You Need

To make the most of USBAnywhere-Android, you'll want the following on hand:

- An **Android device** — a phone, tablet, or Android TV box, running a reasonably modern version of Android.
- A **USB device** you want to share — a controller, a dongle, a tracker, a storage drive, or anything else that plugs into a USB port.
- A **USB adapter** if your Android device does not have a full-size USB port. A standard USB-C to USB-A adapter is usually all you need.
- A **network connection** — both the Android device and the receiving computer should be on the same local network, or connected through a VPN mesh such as Tailscale.
- A **Windows PC** with the appropriate USB/IP client software installed.

A wired network connection is recommended for the smoothest experience, especially for controllers and trackers where timing matters. Wi-Fi works well for many devices, but a cable removes a whole category of potential glitches.

## 📲 First-Time Setup Walkthrough

When you open USBAnywhere-Android for the first time, it will ask for permission to access your USB devices. Accept this prompt — without it, the app cannot see anything plugged into your device.

Next, you'll see a list of USB devices currently attached to your Android hardware. Each entry shows the device name and basic identifying information. Selecting a device lets you begin sharing it over the network.

Take note of the network address the app displays. You'll enter this address into your USB/IP client on the receiving computer so it knows where to look. The app keeps this information visible and easy to read, even on a TV screen viewed from across the room.

Once a device is shared, it stays available until you stop sharing it or unplug it. You can share multiple devices at the same time, and you can stop sharing any individual device without affecting the others.

## 🔌 Connecting From Your Windows Computer

On the Windows side, you'll use a USB/IP client to reach the address shown in the Android app. After connecting, the shared device appears in Windows' device list — often as a new controller, a new audio device, or a new storage drive, depending on what you shared.

For the very first connection, Windows may take a few seconds to install the appropriate driver. This is normal and only happens once per device type. After that, the device should appear quickly whenever you reconnect.

If a device does not appear immediately, disconnect and reconnect once, and make sure both machines are on the same network. Double-check the address you typed against the one displayed in the app — a single wrong digit is the most common cause of connection trouble.

## 🎮 Using DualSense Controllers and Force Feedback

DualSense controllers are handled with extra care. When shared through USBAnywhere-Android and picked up by Sunshine, the controller's rumble and haptic feedback channels are forwarded along with the normal button and stick data.

In practice, this means a game running on your streaming PC can make the controller vibrate even though the controller is physically plugged into an Android device in another room. Games that rely on feedback for immersion — racing titles, action games, shooters — feel the way they are supposed to.

Plug the controller in before launching your streaming session. Controllers that are connected after Sunshine has already started may need the session restarted before feedback is fully recognized.

## 🕶️ VR and Facial Tracking

USBAnywhere-Android was tested with the HTC Vive Facial Tracker, a popular accessory among VRChat users. The tracker connects to your Android device, gets shared over the network, and appears on the PC running VRChat. This makes it possible to keep the tracker attached to a comfortable spot near your headset instead of running a long cable back to your computer.

As with controllers, connect the tracker before starting your VR session so the application detects it cleanly at launch.

## 🌐 Networking Tips

For the best results, keep your Android device and your computer on the same local network. If the two are in different locations, a mesh VPN such as Tailscale makes them behave as though they are side by side — you simply use the address Tailscale assigns instead of the local one.

Avoid networks that isolate devices from each other, such as public guest Wi-Fi. Those networks are specifically configured to stop devices from talking, which prevents USBAnywhere-Android from working.

## 🛠️ Troubleshooting

**The app shows no USB devices.** Confirm your adapter is firmly seated and that the device is powered. Some high-power devices need an externally powered USB hub.

**The Windows computer cannot connect.** Recheck the address, confirm both machines are on the same network, and temporarily disable any firewall that might be blocking the connection.

**The device appears but does not work.** Try disconnecting and reconnecting. Some devices need to be plugged in before the sharing session starts.

**Controller feedback is missing.** Make sure the controller was connected before the streaming session launched, and that Sunshine has picked up the shared device.

## ❓ Frequently Asked Questions

**Do I need to root my device?** No. USBAnywhere-Android is built specifically to work on unmodified Android devices.

**Is it really free?** Yes. The project is open source with no paid tiers and no accounts.

**Does it work on Android TV?** Yes, including remote-friendly navigation for devices like the NVIDIA Shield.

**Can I share more than one device at once?** Yes. Each device can be started and stopped independently.

**Will this work over the internet?** Yes, if you use a VPN mesh such as Tailscale, or otherwise arrange a direct network path between the two machines.

## 🤝 Contributing

Contributions are welcome. If you find a bug, open an issue on the project page with a clear description of what happened and what you expected. If you have a fix or an improvement, submit a pull request. Because the project is open source, anyone can read the code, learn from it, and help make it better for everyone.

## 📄 License

USBAnywhere-Android is distributed as free and open-source software. See the repository page for the full license text and the terms that apply to use and redistribution.

Keywords: android, android-tv, android-usb, cloud-gaming, dualsense, flexihub-alternative, jetpack-compose, kotlin, meta-quest, moonlight, nvidia-shield, simracing, sunshine, tailscale, usb-over-ip, usb-over-network, usbip, virtualhere-alternative, vive-facial-tracker, vrchat