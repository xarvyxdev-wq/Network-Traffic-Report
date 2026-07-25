# Network Traffic Report — Wireshark Assignment

**Name:** Pratyush Rai
**Batch:** Ethical Hacking JOVAC

## About

This repository contains my solution to the Wireshark Network Analysis
assignment. The provided capture file `traffic.pcapng` (26,456 packets) was
analyzed to answer questions **E1–E20**, covering protocol counts (DHCP, ARP,
UDP, SMB, NBNS), IP/port filters, packet-specific inspection, capture duration,
and MAC/vendor lookups.

## Contents

| File | Description |
|------|-------------|
| [`Network-Traffic-Report.pdf`](Network-Traffic-Report.pdf) | Full report (PDF) with every answer + the Wireshark display filter used |

## Quick Answer Summary

| #   | Question                            | Answer                                               |
|-----|-------------------------------------|------------------------------------------------------|
| E1  | DHCP messages                       | 5                                                    |
| E2  | ARP messages                        | 680                                                  |
| E3  | IP that accessed baidu.com          | 10.103.51.159                                        |
| E4  | Packets sent by 10.103.0.20         | 469                                                  |
| E5  | UDP packets                         | 8610                                                 |
| E6  | SMB packets                         | 518                                                  |
| E7  | Packets sent to 10.103.0.20         | 547                                                  |
| E8  | IPv4 packets                        | 24906                                                |
| E9  | Source IP of last SMB packet        | 10.103.50.202                                        |
| E10 | MAC of 151.139.128.14               | 00:1c:7f:6c:96:3f                                    |
| E11 | Protocol of packet 416              | UDP                                                  |
| E12 | Destination IP of packet 416        | 10.103.0.20                                          |
| E13 | Source IP of first HTTP packet      | 10.103.51.159                                        |
| E14 | Source port of first HTTP packet    | 64079                                                |
| E15 | Capture duration                    | 348.109916 s (~348.11 s)                             |
| E16 | NBNS packets                        | 963                                                  |
| E17 | TCP packets, source port 443        | 7275                                                 |
| E18 | TCP packets, destination port 443   | 5966                                                 |
| E19 | Packets sent to 204.79.197.200      | 116                                                  |
| E20 | MAC / vendor of 204.79.197.200      | 00:1c:7f:6c:96:3f — Check Point Software Technologies |

See [`Network-Traffic-Report.md`](Network-Traffic-Report.md) for the detailed methodology and display filters.
