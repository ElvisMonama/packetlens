# PacketLens

A browser-based network capture analyser. Reads `.pcap` and `.pcapng` files locally; nothing is uploaded.

A personal project built in 2026, inspired by the packet capture and analysis topic in my Praxis N2 module (2025).

## Features
- Decodes Ethernet, ARP, IPv4, IPv6, TCP, UDP, ICMP, DNS and HTTP
- Rules that flag port scans, SYN floods, ARP spoofing, unencrypted logins and services, long DNS names and large outbound transfers
- Filtering, protocol summary, IP masking and CSV export
- Built-in synthetic demo data

## Use
Open `index.html` in a browser, then load a capture or the demo.

## Limitations
It does not capture live traffic. The detection rules are simple thresholds, so expect false positives and missed attacks.

## Ethics and law
Only analyse traffic you own or have written permission to monitor. Captures can hold personal information (see POPIA and RICA).
