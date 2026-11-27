# eBPF XDP in Mantis

Mantis is a bump in the wire: one NIC faces the router (**ingress**), the other faces the internal switch
(**egress**), and every frame that crosses the link is forwarded by Mantis itself. That forwarding path is built on
two Linux kernel technologies: **XDP** decides what happens to each frame as early as possible, and **AF_XDP** hands
the frames that need inspection to user space without going through the network stack. This page covers the XDP
side, in the kernel; [[AF_XDP and XSK|AF_XDP-and-XSK]] covers the user-space side.

## What are eBPF and XDP?

**eBPF** lets a program written in a restricted instruction set run inside the Linux kernel. The kernel's verifier
checks every program before loading it (bounded loops, no out-of-range memory access), so a bug in the program
cannot crash the kernel. eBPF programs keep state in **BPF maps** (hash tables, arrays, ring buffers), which user
space can read and write at runtime.

**XDP** (eXpress Data Path) is an eBPF hook at the very start of the receive path. The program sees each frame
before the kernel allocates a socket buffer for it and returns a verdict:

| Verdict | Meaning |
|---------|---------|
| `XDP_DROP` | Discard the frame |
| `XDP_PASS` | Hand it to the normal network stack |
| `XDP_TX` | Send it back out of the same NIC |
| `XDP_REDIRECT` | Send it to another NIC, a CPU or an AF_XDP socket, chosen through a map |

## Where XDP runs: native and generic mode

<img width="612" height="512" alt="image" src="https://github.com/user-attachments/assets/be185025-d96a-4e4f-8080-99d092fbc967" />

XDP can attach at two points, both supported by Mantis:

- **Native XDP** runs inside the NIC driver, before the kernel builds an `sk_buff`. This is the fastest mode, but
  the driver must support it (for example `igb` for the Intel i350, `ixgbe`, `i40e`, `ice`, `mlx5`, `virtio_net`).
- **Generic XDP** runs at the entry of the protocol stack, after the `sk_buff` exists. It works with any NIC,
  virtual ones included, but costs more CPU per packet.

`nic.xdp_mode` picks the mode: `native`, `generic`, or `auto` (try native, and fall back to generic when either NIC
refuses). Both NICs always run the same mode, because a frame redirected from one NIC is transmitted by the other,
and the two modes transmit differently. Offload mode (XDP running on the NIC itself) is not used: an offloaded
program cannot redirect to an AF_XDP socket or to another NIC.

The diagram shows the general case, including `XDP_PASS` into the protocol stack. Mantis almost never passes a frame
to the stack: every frame ends as a drop, a redirect to an AF_XDP socket, or a redirect to the other NIC.

## What the XDP program does

Each NIC has its own XDP program. The two programs are the same code with their own maps. The work is split into
small programs linked by **tail calls**, which keeps each one simple enough for the verifier:

<img width="2654" height="3170" alt="image" src="https://github.com/user-attachments/assets/e3261d03-e461-4dc5-9305-84df492f8c35" />

1. **Network isolation**: a single flag that drops every frame in both directions. It is the emergency kill switch
   of the web UI, and it is checked before anything else.
2. **Parsing**: Ethernet, IPv4 / IPv6 (with extension headers) and the TCP / UDP header. TCP fragments built to
   evade filtering (RFC 1858) are dropped, for IPv4 and IPv6 alike: a tiny first fragment too short to hold the TCP
   header, and a fragment at offset 1 that would overwrite the TCP header of the first one.
3. **Access control**: per-NIC whitelists and blacklists, matched by source or destination IP and port. A
   blacklisted frame is dropped. A whitelisted one skips the checks below.
4. **TCP flag anomalies**: flag combinations no legitimate TCP stack sends (NULL scan with no flags, SYN+FIN,
   SYN+RST, and the Xmas scan FIN+PSH+URG) are dropped, and each one is reported to user space through a ring buffer
   as a `tcp_anomaly` alert.
5. **Statistics**: per-connection byte and packet counters over 1-minute, 10-minute and 1-hour windows, which feed
   the Statistics and Traffic Map pages.
6. **Transmission**: TCP and UDP are redirected to the AF_XDP socket bound to the frame's RX queue, where Mantis
   inspects and forwards them. Everything else is redirected straight to the other NIC through a device map
   (`DEVMAP`), uninspected, so ARP, ICMP, IPv6 neighbour discovery and VLAN-tagged frames still cross the link.
   TCP and UDP take the same DEVMAP path when the capture threads of their queue have stopped sending heartbeats,
   so a stuck thread never black-holes its traffic.

## The control plane: BPF maps

User space controls the XDP programs only through BPF maps, so a change takes effect on the next frame, without
reloading anything:

| Map | Type | Used for |
|-----|------|----------|
| Program array | `PROG_ARRAY` | Tail calls between the stages |
| Whitelist / blacklist | Hash maps | Access control rules from the web UI and API |
| Isolation flag | Array | Network isolation on / off |
| Peer statistics | LRU per-CPU hash | Traffic counters per connection |
| TCP anomaly events | Ring buffer | Anomaly alerts sent to user space |
| XSK map | `XSKMAP` | The AF_XDP socket of each RX queue |
| Forward map | `DEVMAP` | The other NIC, for frames that are not inspected |
| Heartbeat | Array | Liveness of each capture thread (see [AF_XDP and XSK](AF_XDP-and-XSK)) |

## From XDP to user space

TCP and UDP frames redirected to an AF_XDP socket are inspected and forwarded by Mantis's capture threads, and each
frame's decision above depends on those threads being alive (the heartbeat check). How the sockets, their rings and
their packet memory work is described in [[AF_XDP and XSK|AF_XDP-and-XSK]].

When XDP is not attached at all (Mantis stopped, crashed or restarting), the two NICs fall back to a plain Linux
bridge, which forwards everything. See [[Introduction to Mantis|Introduction-to-Mantis]].

## NIC settings Mantis relies on

The installer applies these settings, and a boot-time service reapplies them, since `ethtool` settings do not
survive a reboot:

- **Queue count** (`ethtool -L <NIC> combined <N>`) equal to `nic.combined_queue_count`.
- **Promiscuous mode**, set by Mantis itself while it runs. Without it the NIC would drop, in hardware, the frames
  addressed to the router and to the internal hosts.
- **GRO off** under generic XDP (`ethtool -K <NIC> gro off`): generic XDP sees packets after GRO has merged them,
  and a merged packet may not fit into one UMEM frame.
- **VLAN offload off** on VLAN trunks (`ethtool -K <NIC> rxvlan off`), so the XDP program sees the VLAN tag.
