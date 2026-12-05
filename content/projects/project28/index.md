---
title: "Reading the Wire: DHCP, a Hijacked DNS Path and a Troubleshooting Baseline"
date: 2026-12-05
draft: false
description: "Three small labs on a segmented home network: watching a Windows 11 lease happen packet by packet, proving that the router answers DNS questions meant for other servers and saving a known-good baseline on Windows and Linux. The interesting parts were the things that didn't behave the way the textbook says."
tags: ["DHCP", "DNS", "Wireshark", "nslookup", "dig", "netstat", "tracert", "pathping", "Linux", "Windows 11", "UniFi", "Home Lab", "Blue Team"]
categories: ["Networking", "Security"]
---
The last two labs ([SSH management](/projects/project26/) and [NTP and syslog](/projects/project27/)) were about making a switch trustworthy. This one stepped back to the protocols every device on the network depends on before it can do anything else: getting an address, turning names into addresses and having a known-good picture to compare against when something breaks. All three are simple on paper. Each one turned up something on my own network that I didn't expect.

## Watching a lease happen

With Wireshark filtering on `dhcp`, nothing appears until a client asks for an address, so the capture needs a trigger. Releasing and renewing in one line keeps the outage to a couple of seconds:

```
ipconfig /release "Ethernet 2"; ipconfig /renew "Ethernet 2"
```

Seven packets came back. The first was the Release, sent straight to the router. The next four were the classic DORA exchange, all sharing one transaction ID:

```
<workstation-ip> -> <router-ip>       DHCP Release
0.0.0.0          -> 255.255.255.255   DHCP Discover
<router-ip>      -> 255.255.255.255   DHCP Offer
0.0.0.0          -> 255.255.255.255   DHCP Request
<router-ip>      -> 255.255.255.255   DHCP ACK
<workstation-ip> -> <router-ip>       DHCP Request   (new transaction ID)
<router-ip>      -> <workstation-ip>  DHCP ACK
```

The Discover and Request come from 0.0.0.0 because the client has no address yet and they're broadcast because it doesn't know where the server is. The Request is broadcast too, even though the client already knows which server made the offer, so that any other DHCP server on the segment hears which offer was taken. The whole exchange took about 0.3 seconds.

The last pair looked like a second lease, but expanding the Request settled it. Its Client IP address field was already filled in, it was unicast and it carried no requested-address or server-identifier options. That's a renewal: the client confirming a lease it already holds. The Offer itself held the settings the router hands out and they matched `ipconfig /all` exactly: subnet mask, router, DNS servers and a one-day lease with T1 renewal at 12 hours (50%) and T2 rebinding at 21 hours (87.5%).

Two smaller findings came out of this. The Request carried a Parameter Request List (option 55) of 15 items and that list is different enough between Windows, phones, printers and Linux that inventory tools use it to fingerprint devices. My router's inventory had fingerprinted this Windows 11 PC as a VMware ESXi host, even though the MAC's vendor prefix belongs to the motherboard maker, which is a useful reminder that device identification is a guess. And the workstation had been getting the same address every time only because the router remembered its last lease. Several firewall rules and notes depend on that address, so it's now a DHCP reservation instead of a coincidence.

## The DNS path wasn't what it looked like

The DNS lab started normally. `nslookup` returned A, MX, NS and SOA records for a large retailer, every answer marked "Non-authoritative" because it came from a resolver's cache rather than the domain's own servers. The MX records named a hosted email-security service and the NS records named two different DNS providers, so a single provider's outage can't take the domain offline.

The trouble started with `dig +trace` from an Ubuntu server, which should walk the DNS tree from the root servers down. It printed the list of 13 root servers and stopped. The "root server" reply was 54 bytes with no referral to `.com`. Asking a root server directly showed why:

```
$ dig @198.41.0.4 www.wiley.com +norecurse
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL
;; flags: qr ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0
```

The `ra` flag means recursion available and real root servers never set it, because they don't do recursion. Something local was answering in the root server's place. To prove it, I sent a query to 192.0.2.1, an address reserved for documentation where no DNS server exists:

```
$ dig @192.0.2.1 example.com +time=3 +tries=1
;; ->>HEADER<<- opcode: QUERY, status: NOERROR
;; ANSWER SECTION:
example.com.   82   IN   A   104.20.23.154
```

An answer from an address with nothing behind it settles the question: every DNS query on port 53 was being intercepted and answered locally, whatever server it was addressed to. The cause was the router's content filter, which needs to see every DNS question to block anything, so it catches port 53 and answers itself. That's a reasonable control, since it stops devices from routing around the filter with hard-coded DNS servers, but it means `dig +trace` can't work from inside this network and that nslookup's "Server: one.one.one.one" header describes where the question was sent, not who answered it. A packet's source address isn't proof of who sent it.

The rest of the lab filled in the Windows side. The DNS cache refilled within seconds of `ipconfig /flushdns` and it showed negative caching ("No records of type AAAA") alongside the record type numbers that logs often show instead of names (1 for A, 12 for PTR, 28 for AAAA). The hosts file, which Windows checks before DNS, had one active line pinning an API hostname to an IP address, left over from an old workaround. It pointed at the right address, so it wasn't a hijack, but a pinned address breaks quietly when the real one changes. Redirecting names through the hosts file is a classic malware technique precisely because nothing is logged. I commented it out.

The last surprise was in Wireshark. Browsing to a new site produced no DNS packets at all, because the browser uses DNS over HTTPS and its lookups travel inside port 443 like any other web traffic. That also means the browser's lookups can slip past a filter that works by catching port 53, which is why organizations often control DoH through browser policy. Running `nslookup` instead produced the expected query and response, plus a detail I liked: the AAAA answer for a CDN-hosted site ended in `6812:ce8`, which is 104.18.12.232 written in hex, the same address the A record returned.

## A baseline for later

The toolkit lab saved the output of `hostname`, `ipconfig /all`, `arp -a`, `route print`, `netstat -ano` and `netstat -e` to dated files, so there's a known-good picture to compare against the next time something seems wrong. Two of those outputs are worth reading carefully.

`netstat -e` showed zero errors in both directions and 580 receive discards out of about 5.4 million packets, or 0.01%. Errors mean damaged frames, which points at a cable, a port or a duplex mismatch. Discards are intact frames the host chose to drop, usually broadcast or multicast traffic it has no use for and a small number is normal. Zero errors rules out the physical layer before anyone starts replacing cables.

`pathping` is the better teaching tool:

```
  Source to Here   This Node/Link
Hop  RTT    Lost/Sent = Pct  Lost/Sent = Pct  Address
  4    1ms     0/ 100 =  0%     0/ 100 =  0%  <isp-router>
                                0/ 100 =  0%   |
  5  ---     100/ 100 =100%   100/ 100 =100%  <isp-backbone>
                                0/ 100 =  0%   |
  8    5ms     0/ 100 =  0%     0/ 100 =  0%  <google-edge>
                                0/ 100 =  0%   |
 10    4ms     0/ 100 =  0%     0/ 100 =  0%  dns.google [8.8.8.8]
```

Four routers in the middle showed 100% loss and none of it was real. If hop 5 were dropping traffic, hops 8 and 10 couldn't have answered every ping, yet the link lines between hops all showed 0%. Those routers forward traffic through them while ignoring pings sent to them, the same control-plane protection that makes a middle hop in `tracert` look slower than the hops after it. The rule is that loss only counts if it continues all the way to the destination. The trace also showed the ISP's gateway as a private address at hop 2, which suggests double NAT, something to check in the gateway's passthrough settings.

The same checks on Ubuntu (`ip addr`, `ip neigh`, `ip route`, `ss -tunp`) gave the same picture in different words, plus two details. The Ubuntu server's gateway and the Windows workstation's gateway are on different VLANs with different addresses, but `ip neigh` showed the same MAC address for both: one router with an interface address on each VLAN. And the server's IPv6 link-local address was built from its MAC with EUI-64, with `ff:fe` inserted in the middle and one bit flipped in the first byte:

```
MAC:  00:00:5e:00:53:2a
IPv6: fe80::0200:5eff:fe00:532a
```

## What I'm taking from it

All three labs ended up being about evidence. DHCP's renewal looked like a second lease until one field said otherwise. DNS answers carried a server's address that wasn't the server that answered. The only way to prove it was a test that couldn't be explained any other way. Pathping showed 100% loss on a link with no loss at all. In each case the tool was right and my first reading was wrong, which is the part of SOC work these labs are meant to practice. Next is a Hyper-V lab environment, which the Windows Server and Active Directory labs depend on.
