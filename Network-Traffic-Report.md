# Wireshark Network Traffic Analysis Report

**Capture file:** `traffic.pcapng`
**Tool used:** Wireshark / TShark (display filters shown per question)
**Total packets in capture:** 26,456

---

## Objective

Analyze the provided `traffic.pcapng` network capture and answer the assigned
packet-analysis questions (E1–E20). Each answer below lists the value found and
the Wireshark **display filter** (or the exact procedure) used to obtain it, so
every result is reproducible.

---

## Analysis Results

### E1. Number of DHCP messages
- **Answer:** `5`
- **Display filter:** `dhcp`
- DHCP (BOOTP) runs over UDP ports 67/68. Applying the filter isolates the 5 DHCP messages.

### E2. Number of ARP messages
- **Answer:** `680`
- **Display filter:** `arp`

### E3. IP address that accessed `baidu.com`
- **Answer:** `10.103.51.159`
- **Display filter:** `dns.qry.name contains "baidu"`
- The first host to resolve `www.baidu.com` (and all subsequent `*.baidu.com`
  domains) is `10.103.51.159`. `10.103.0.20` also appears in the results, but it
  is the **local DNS server** forwarding the queries — the client that actually
  accessed baidu.com is `10.103.51.159`.

### E4. Number of packets sent by 10.103.0.20
- **Answer:** `469`
- **Display filter:** `ip.src == 10.103.0.20`

### E5. Number of UDP packets
- **Answer:** `8610`
- **Display filter:** `udp`
- (Counts every packet carrying a UDP header directly over IP.)

### E6. Number of SMB packets
- **Answer:** `518`
- **Display filter:** `smb || smb2`
- Note: in this capture the SMB traffic is **SMB1 carried inside the NetBIOS
  Datagram Service (UDP port 138)** — i.e. browser/mailslot `\MAILSLOT\NET\NETLOGON`
  announcements, not TCP 445/139 session traffic. All 518 packets use the SMB1
  header signature (`\xffSMB`).

### E7. Number of packets sent to 10.103.0.20
- **Answer:** `547`
- **Display filter:** `ip.dst == 10.103.0.20`

### E8. Number of IPv4 packets
- **Answer:** `24906`
- **Display filter:** `ip`

### E9. Source IP of the last SMB packet
- **Answer:** `10.103.50.202`
- **Procedure:** Apply `smb || smb2`, scroll to the last matching packet
  (packet #26452, a `\MAILSLOT\NET\NETLOGON` datagram). Its source IP is `10.103.50.202`.

### E10. MAC address associated with 151.139.128.14
- **Answer:** `00:1c:7f:6c:96:3f`
- **Display filter:** `ip.addr == 151.139.128.14`
- Because `151.139.128.14` is a remote (Internet) host, the Layer‑2 MAC observed
  for it is the **local gateway/firewall's** MAC.

### E11. Protocol used in packet 416
- **Answer:** `UDP`
- Packet 416 is a DNS query (`checkappexec.microsoft.com`) transported over **UDP**.

### E12. Destination IP address of packet 416
- **Answer:** `10.103.0.20`
- (DNS query sent to the local DNS server `10.103.0.20`.)

### E13. Source IP of the first HTTP packet
- **Answer:** `10.103.51.159`
- **Display filter:** `http`
- The first HTTP packet is an OCSP `GET` request (packet #19007).

### E14. Source port of the first HTTP packet
- **Answer:** `64079`
- **Display filter:** `http`

### E15. Duration of the capture
- **Answer:** `348.109916` seconds (≈ **348.11 s**)
- **Procedure:** Statistics → Capture File Properties, or
  `last packet time − first packet time`
  (`1627304378.414432 − 1627304030.304516`).

### E16. Number of NBNS packets
- **Answer:** `963`
- **Display filter:** `nbns`

### E17. Number of TCP packets with source port 443
- **Answer:** `7275`
- **Display filter:** `tcp.srcport == 443`

### E18. Number of TCP packets with destination port 443
- **Answer:** `5966`
- **Display filter:** `tcp.dstport == 443`

### E19. Number of packets sent to destination IP 204.79.197.200
- **Answer:** `116`
- **Display filter:** `ip.dst == 204.79.197.200`

### E20. MAC address & vendor for 204.79.197.200
- **Answer:** `00:1c:7f:6c:96:3f` — **Check Point Software Technologies**
- **Display filter:** `ip.addr == 204.79.197.200`
- The OUI `00:1c:7f` is registered to **Check Point Software Technologies Ltd.**
  As with E10, `204.79.197.200` is a remote host, so the MAC shown is the local
  Check Point gateway/firewall.

---

## Summary Table

| #   | Question                                   | Answer                                              |
|-----|--------------------------------------------|-----------------------------------------------------|
| E1  | DHCP messages                              | 5                                                   |
| E2  | ARP messages                               | 680                                                 |
| E3  | IP that accessed baidu.com                 | 10.103.51.159                                       |
| E4  | Packets sent by 10.103.0.20                | 469                                                 |
| E5  | UDP packets                                | 8610                                                |
| E6  | SMB packets                                | 518                                                 |
| E7  | Packets sent to 10.103.0.20                | 547                                                 |
| E8  | IPv4 packets                               | 24906                                               |
| E9  | Source IP of last SMB packet               | 10.103.50.202                                       |
| E10 | MAC of 151.139.128.14                      | 00:1c:7f:6c:96:3f                                   |
| E11 | Protocol of packet 416                     | UDP                                                 |
| E12 | Destination IP of packet 416               | 10.103.0.20                                         |
| E13 | Source IP of first HTTP packet             | 10.103.51.159                                       |
| E14 | Source port of first HTTP packet           | 64079                                               |
| E15 | Capture duration                           | 348.109916 s (~348.11 s)                            |
| E16 | NBNS packets                               | 963                                                 |
| E17 | TCP packets, source port 443               | 7275                                                |
| E18 | TCP packets, destination port 443          | 5966                                                |
| E19 | Packets sent to 204.79.197.200             | 116                                                 |
| E20 | MAC / vendor of 204.79.197.200             | 00:1c:7f:6c:96:3f — Check Point Software Technologies|

---

## Conclusion

The capture was examined for protocol counts (DHCP, ARP, UDP, SMB, NBNS),
IP/port filters, packet-specific details (packet 416, first HTTP packet, last
SMB packet), capture duration, and MAC/vendor information. The network is a
NetBIOS/Windows LAN behind a Check Point gateway; the SMB activity is
browser-service (mailslot) traffic over NetBIOS Datagram (UDP 138) rather than
TCP session SMB. All E1–E20 results above are reproducible using the listed
Wireshark display filters.
