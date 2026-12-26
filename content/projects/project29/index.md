---
title: "One Stray Packet: Finding a VLAN Hopping Risk on My Own Desk"
date: 2026-12-25
draft: false
description: "A routine Wireshark capture showed Spanning Tree traffic from my lab VLAN arriving at my everyday workstation. Tracing it led to a switch port that quietly carried every VLAN on the network, a fix that took one setting and a second capture to prove it worked."
tags: ["VLAN", "VLAN Hopping", "Trunk", "Access Port", "Spanning Tree", "Wireshark", "tshark", "UniFi", "Cisco", "Home Lab", "Blue Team"]
categories: ["Networking", "Security"]
---
The [last lab](/projects/project28/) was about reading the wire carefully. This one started the same way and turned up a real problem: my main workstation's switch port had been carrying every VLAN on my network since the day I plugged it in. Nothing was broken and nothing had been attacked. It was a default setting and I only found it because one packet in a capture didn't belong there.

## The packet that didn't fit

I was capturing traffic between my workstation and a camera's web page to confirm a firewall rule. The rule checked out: TLS 1.2 application data in both directions, 1460-byte segments and delayed ACKs every second packet, the normal shape of a page load on a healthy wired LAN.

Frame 138 was different. It was a Spanning Tree configuration BPDU from my Cisco lab switch, and the bridge ID said it belonged to the lab VLAN. My workstation lives on the main VLAN. Spanning Tree frames stay inside their own VLAN, so a lab BPDU had no business reaching it.

## Listening on purpose

One frame is a clue, not proof, so I ran a short targeted capture with tshark on the workstation's network card. The filter caught standard STP, Cisco's per-VLAN STP (PVST+) and anything carrying an 802.1Q tag:

```
ether dst 01:80:c2:00:00:00 or ether dst 01:00:0c:cc:cc:cd or vlan
```

Twelve seconds was enough:

| VLAN         | Frames | What it was                                  |
| ------------ | ------ | -------------------------------------------- |
| untagged     | 7      | The UniFi switch's Rapid Spanning Tree BPDUs |
| Default      | 10     | ARP requests between other devices           |
| Lab          | 14     | PVST+ BPDUs from the Cisco lab switch        |
| Management   | 14     | PVST+ BPDUs from the Cisco lab switch        |
| three others | 28     | Traffic from the rest of my UniFi networks   |

Seven VLANs, all arriving tagged on a port that should have carried one. A UniFi device-discovery multicast showed up on every one of them too. The workstation could see them because its Intel network card has packet priority and VLAN support turned on, so it passes tagged frames up to the capture instead of discarding them.

## The cause

The switch port settings explained it. The port's native VLAN was Default and its tagged VLAN setting was "Allow All," which is UniFi's default for a new port. In Cisco terms, the port was a trunk carrying everything.

So why was the workstation on the main VLAN at all? Because of a per-device override in the controller that matched its MAC address and placed it on Main. The device setting was doing the work and hiding the port setting underneath it. Everything looked correct in the client list, and the port itself was wide open.

## Why it matters

My VLANs exist so that traffic between them has to pass through the router's firewall, where I control who talks to what. That only works if a device can't simply join another VLAN.

On this port, it could. Anything on that cable, whether malware on the workstation or a laptop plugged into the same run, could tag its frames with the management VLAN's ID and the switch would accept them. It would be on the management network directly, next to the switch's management interface, without ever crossing the firewall. That's VLAN hopping. Classic VLAN hopping usually means tricking a switch into forming a trunk or double-tagging frames. Here no trick was needed, because the port already accepted every tag.

## The fix

On the switch's port settings: native VLAN set to Main, tagged VLANs set to Block All. That turns the port into what Cisco calls an access port, which is one device on one network with tagged frames refused.

Then I checked everything again:

- The workstation kept its address and gateway on Main.
- The internet and the camera's web page still worked.
- A second 12-second capture with the same filter showed **6 untagged frames and nothing else**. The UniFi switch's own Spanning Tree BPDUs are still there, and the lab BPDUs and every tagged VLAN are gone.

The before and after captures are saved side by side. The second one is the proof the fix worked, not just that the setting changed.

## Checking the rest of the switch

If one port had the default, the others probably did too. I went through every port on the switch and sorted them into two groups:

- **Access ports** (one device each: a security device, the camera, an Ubuntu server) → native VLAN set to that device's network, tagged VLANs blocked.
- **Trunks** (the Wi-Fi access point, the uplink to the router, the link to the Cisco lab switch) → left alone, because they really do need to carry several VLANs.

Before changing each access port, I tested the service that mattered on that device, and I tested it again afterward: the camera's web ports, and SSH on the Ubuntu server. Both were still reachable after the change.

One port pushed back. The security device had its own per-device override, and the controller warned that blocking tagged VLANs would cut it off. The fix was to remove the override and set the port's native VLAN to that device's network instead. I moved the setting from the device to the port, which is where it belongs. An empty port in the living room is next: until something is plugged in there, it will be disabled.

## What I'm taking from it

- **Defaults aren't neutral.** "Allow All" is convenient on day one and turns every port into a trunk.
- **Settings in two places hide each other.** The device override made the client list look right while the port was wide open. The port configuration is what the switch actually enforces.
- **Access ports get one VLAN and no tags. Trunks get only the VLANs they need.** Least privilege applies at Layer 2 as much as it does in a firewall rule.
- **A capture is evidence and a setting isn't.** The finding started with one out-of-place frame, and it ended with a second capture showing those frames were gone.

This is the kind of thing a SOC analyst sees as one odd log line, and it's the reason to follow up on the odd line. Next, I'm moving the camera onto its own VLAN with no internet access.
