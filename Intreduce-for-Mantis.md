# What is Mantis?

Mantis is a network intrusion detection system that sits in the wire between your router and your internal
switch. The project is divided into three main parts, and builds on two external components. If you have interesting for project that  ready-to-install builds are published on the
[release page](https://github.com/ParrotXray/Mantis/releases).

| Part | Language | Role |
|------|----------|------|
| Main program | Rust | Packet capture and forwarding (eBPF XDP / AF_XDP), ML inference, Suricata control, HTTP API |
| Dashboard | Next.js / TypeScript | Web UI for monitoring, alerts, access control, settings and model management |
| ML trainer | Python / PyTorch | Trains the LSTM autoencoder on benign traffic recorded by Mantis and exports it to ONNX |

External components:
- **[ONNX Runtime](https://onnxruntime.ai/)** runs the trained model. Mantis embeds the library in its binary and
  loads it at startup.
- **[Suricata](https://suricata.io/)** matches signature rules such as ET Open. It is embedded in the binary as well
  and receives packets through our capture plugin,
  **Mantis-Capture**, which reads them from Mantis's memory without
  copying them.

# Technology in the main program

## Overview

The main program is written in Rust. It combines eBPF XDP packet processing with a deep learning model and Suricata
rule matching.

<img width="512" height="512" alt="image" src="https://github.com/user-attachments/assets/a3465f7b-e3a0-4753-871a-f32b20b39a00" />

1. **XDP (kernel)**: an eBPF program on each NIC applies the blacklist, TCP flag anomaly checks and network isolation
   first. TCP and UDP then go to an AF_XDP socket; everything else (ARP, ICMP, VLAN, ...) is forwarded straight to the
   other NIC.
2. **AF_XDP (user space)**: one thread per NIC queue receives the packets, sends them out of the other NIC and hands
   them to both detection engines.
3. **ML detection**: packets are aggregated into flows and statistical features are extracted per flow. An LSTM
   autoencoder scores each source's sliding window of flows, and a high reconstruction error means an anomaly.
   Alerts are grouped per flow, host pair, source and destination (FLOOD / SCAN / TARGETED), and an adaptive
   threshold keeps the alert volume in check.
4. **Rule detection**: Suricata inspects the same packets in place in the shared AF_XDP memory (zero copy) and returns
   its alerts through a shared-memory ring.
5. **Fusion**: ML and rule alerts on the same flow are correlated, stored in an encrypted database and pushed to the
   dashboard over WebSocket.

## Fail-open by design

Both NICs are also members of a plain Linux bridge. While Mantis runs, XDP handles every frame before the bridge sees
it. When Mantis stops, crashes or restarts, XDP is detached and the bridge forwards the traffic at once (uninspected),
so a software failure never takes the network down. A heartbeat also lets XDP bypass a stuck capture thread instead
of dropping its traffic.

## Deploy environment and device

Mantis runs on any Ubuntu-based system (Ubuntu 24.04 LTS or newer recommended): standard servers, virtual machines or
dedicated appliances.

<img width="489" height="339" alt="image" src="https://github.com/user-attachments/assets/7fd5a76b-72e7-4883-b96c-a1beab6d51bb" />

- **Network interfaces**: two ports for the monitored link (router side and switch side), plus a separate management
  interface for the web UI. The monitored ports carry no IP address.
  - XDP **native** mode is recommended (Intel i350-T2 with the `igb` driver, and most modern server NICs).
  - XDP **generic** mode works on any NIC, virtual ones included, at a higher CPU cost.
  - The NIC needs multiple RX queues: Mantis runs one capture thread per queue.
- **CPU**: x86-64 with AVX or newer (a build is provided for each AVX level). Multi-core: the capture threads,
  Suricata workers and ML inference are pinned to separate cores, so 8 or more cores are recommended.
- **Memory**: 8 GB minimum, 16 GB or more for high-traffic environments or large rule sets. With the default settings
  the packet buffers alone take 512 MB (huge pages recommended).
- **Privileges**: root, to load the eBPF programs.
