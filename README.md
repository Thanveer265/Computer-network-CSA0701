# CSA07 Computer Networks: Assignment 1 (CO1)

**Physical Layer and Communication Basics**
Design and evaluation of a multi-block university campus network in Chennai.

> Identify → Calculate → Compare → Design → Configure → Measure → Evaluate

## Student Details

| Item | Details |
|---|---|
| Name | `<Your Name>` |
| Register Number | `<Register Number>` |
| Operating System | `<OS and version>` |
| Python Version | `<run: python --version>` |
| Cisco Packet Tracer Version | `<version>` |
| Wireshark Version | `<version>` |

## Project Overview

The campus has 600 wired computers and 250 peak-hour wireless devices. Users report slow evening file transfers, unstable Wi-Fi and occasional loss of communication between buildings. This repository contains the design, calculations, programs, simulations and measurements used to address these problems.

## Repository Structure

| Folder | Task | Contents |
|---|---|---|
| `Task01` | A1: Network requirements | Component classification, link-capacity calculation |
| `Task02` | A2: Models and topologies | Topology comparison, OSI and TCP/IP mapping |
| `Task03` | A3: Media, Ethernet and 5G | Media matrix, timing calculation |
| `Task04` | A4: Campus design | Network layout, `subnet.py` |
| `Task05` | A5: Design evaluation | Backbone comparison, recommendation |
| `Task06` | B1: Real network measurement | `ping_summary.py`, command outputs |
| `Task07` | B2: Simulation | Packet Tracer `.pkt` files, screenshots |
| `Task08` | B3: Performance investigation | ping and iperf3 results, captures |
| `Task09` | B4: Final decision | Expansion calculation, validation |

## How to Run or Open

- **Python programs:** `python Task04/subnet.py` and `python Task06/ping_summary.py`
- **Simulations:** open the `.pkt` files in `Task07` with Cisco Packet Tracer
- **Captures:** open the `.pcapng` files with Wireshark
- **Documents and outputs:** open the files inside each task folder

## Result Notes

**Task01 (A1):** 28 active systems offer 84 Mbps. A 100 Mbps uplink exceeds the 70% utilisation target. The minimum capacity is 120 Mbps, so 1 Gbps is recommended.

**Task02 (A2):** A star topology is recommended for laboratories and a redundant hierarchical tree over fibre between buildings.

**Task03 (A3):** `<add result after completing>`

**Task04 (A4):** `<add subnet program output and addressing decision>`

**Task05 (A5):** `<add final design recommendation>`

**Task06 (B1):** `<add measured RTT, packet loss and throughput>`

**Task07 (B2):** `<add connectivity and failure-test observations>`

**Task08 (B3):** `<add wired, Wi-Fi, delay and loss results>`

**Task09 (B4):** `<add validation results and priority order>`

## Note on Evidence

Measured, simulated and researched values are labelled separately in each task folder.
