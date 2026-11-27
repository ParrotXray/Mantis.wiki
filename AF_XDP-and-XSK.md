# AF_XDP and XSK

The XDP program in the kernel ([[eBPF XDP in Mantis|eBPF-XDP-in-Mantis]]) redirects every TCP and UDP frame to an
**AF_XDP socket**, also called an **XSK**. From there, Mantis's capture threads inspect each packet, hand it to the
ML engine and Suricata, and send it out of the other NIC. This page explains how those sockets work and how Mantis
uses them.

## AF_XDP sockets

<img width="512" height="400" alt="image" src="https://github.com/user-attachments/assets/e8fe085e-3526-4b00-9396-4b4467ebebed" />

An AF_XDP socket is bound to one RX queue of one NIC. Its packet memory, the **UMEM**, is a region of user memory
divided into equal frames that the kernel and Mantis share through `mmap()`. Packet data is never passed through a
system call: four single-producer / single-consumer rings only pass frame addresses between the two sides.

| Ring | Direction | Purpose |
|------|-----------|---------|
| **FILL** | user space -> kernel | Empty frames the kernel may receive into |
| **RX** | kernel -> user space | Frames that now hold a received packet |
| **TX** | user space -> kernel | Frames holding a packet to transmit |
| **COMP** (completion) | kernel -> user space | Frames whose transmission finished and can be reused |

FILL and RX form the receive half, TX and COMP the transmit half. One socket has both, so the same socket receives
on its NIC and transmits on it.

## One socket per queue and NIC

A modern NIC spreads incoming traffic over several RX queues (RSS), each served by its own interrupt and CPU. Mantis
creates one socket for every queue of both NICs, so with `nic.combined_queue_count = 8` there are 16 sockets:

- the **ingress** socket of queue *n* receives from the router side and transmits towards the router;
- the **egress** socket of queue *n* receives from the switch side and transmits towards the switch.

Each socket has a thread of its own. The two threads of one queue are pinned to the same core, chosen from
`cpu_affinity.xsk_cpu_set` round-robin by queue number, and they exchange forwarded packets through two bounded
channels (`nic.channel_size` packets each). A socket is entered into the XDP program's `XSKMAP` only after it is
bound and its thread runs, so the kernel never redirects into a socket that nobody reads.

The NIC's queue count must equal `nic.combined_queue_count`: TCP and UDP arriving on a queue without a socket would
be forwarded uninspected. Mantis checks the count at startup and refuses to start when it differs.

Mantis also enables **busy polling** (`SO_PREFER_BUSY_POLL`, with a budget of 64 packets) on each socket when the
kernel supports it, so a busy thread processes its queue directly instead of waiting for interrupts.

## Copy and zero-copy

How packets get into UMEM depends on the bind mode, set by `nic.xsk_bind_mode`:

| Mode | How a packet reaches UMEM | Requirement |
|------|---------------------------|-------------|
| `copy` | The kernel copies it from the driver's buffer | Any NIC, native or generic XDP |
| `zero` | The NIC writes it into UMEM by DMA, with no copy | Driver support for AF_XDP zero-copy, native XDP |
| `auto` | Zero-copy, falling back to copy when the driver refuses | None |

With `auto`, a refused zero-copy bind is retried in copy mode on a fresh UMEM (a failed bind may leave the first one
half attached), and the rest of that NIC's queues go straight to copy mode, so each NIC ends up in the best mode its
driver supports. Generic XDP has no zero-copy at all: `auto` binds in copy mode there, `xdp_mode = "generic"` with
`zero` is refused when the configuration is checked, and when `xdp_mode = "auto"` falls back to generic, `zero` is
used as copy with a warning. Each socket logs the mode it was bound in.

## UMEM and frames

Each socket has its own UMEM of `nic.frame_count` frames of `nic.frame_size` bytes (2048 or 4096). Mantis allocates
it on huge pages when they are reserved (the installer sets `vm.nr_hugepages`), which saves TLB misses, and on
normal pages otherwise, with a log line saying so. The total memory is

```
frame_size x frame_count x combined_queue_count x 2 NICs
```

which is 4096 x 8192 x 8 x 2 = 512 MiB with the default settings (at most 16 GiB is allowed).

At startup, half of the frames (at most `nic.fill_queue_size`) are put on the FILL ring so the NIC can receive at
once, and the rest form the socket's **frame pool**, used to transmit and to refill FILL. At any moment a frame is in
exactly one place:

<img width="1024" height="360" alt="image" src="https://github.com/user-attachments/assets/32061901-e16d-47ce-8563-a3e4179ba23e" />

1. **FILL**: handed to the kernel, waiting for a packet.
2. **RX**: holding a received packet, waiting for the capture thread.
3. **Suricata**: lent to Suricata, which reads the packet in place (see below), until it is returned.
4. **Pool**: free, owned by the thread.
5. **TX**: holding a packet to send out of this NIC.
6. **COMP**: sent, waiting to be collected back into the pool.

When the thread has inspected a received packet, it copies the packet for forwarding, so the receiving frame can go
back to FILL at once (or to Suricata). The other NIC's thread takes a frame from its own pool, writes the copy into
it and puts it on its TX ring; the kernel reports it on COMP when it has been sent, and it returns to the pool. The
copy is needed because the two NICs have separate UMEMs. The pool always keeps 128 frames back from FILL, so
forwarding can still transmit while the receive side is busy.

## Sharing frames with Suricata

Suricata does not get its own copy of the packets. When a socket's UMEM is created, Mantis opens the same memory
through `/proc/self/map_files` and passes that file descriptor to Suricata, which maps it **read-only**. To inspect a
packet, the capture thread only pushes the frame's offset and length onto a handoff ring; the Mantis-Capture plugin
points a Suricata packet at that frame and, once Suricata is done with it, pushes the offset onto a return ring. At
the start of each loop, the thread collects the returned frames back into its pool.

- A lent frame is never reused until it has come back, and Suricata cannot change a frame Mantis forwards.
- Each socket lends at most `frame_count / 4` frames, so Suricata can never starve the FILL ring. When the limit is
  reached, or Suricata is not ready yet, the packet is simply not inspected by Suricata (it is still forwarded and
  still scored by ML), and the count is logged every 5 seconds.
- Whitelisted traffic is never lent to Suricata.
- If Suricata exits, every lent frame is taken back into the pool, so a crashed Suricata never leaks UMEM.
  Forwarding is unaffected.

The details of the plugin and its rings are in the Rule Detection chapter.

## Feeding the ML engine

Every parsed packet also goes to the ML flow tracker. The tracker is split into one shard per queue, and a packet's
shard is chosen by a hash of its 5-tuple that is the same in both directions, so the request and the reply of a
connection always meet in the same flow, even when RSS puts them on different queues. The ingress thread of queue
*n* owns shard *n* and updates it directly; every other packet is sent to the owning thread over a channel, with the
first 32 bytes of its payload. The owner drains that channel in its loop.

The egress threads also learn the devices of the internal network: the source MAC address and IP of each packet,
reported at most every 10 seconds per pair, feed the Devices page.

## The capture loop

Each thread runs this loop until Mantis shuts down:

1. **Heartbeat**: write the current time into the XDP heartbeat map, at most every 10 ms.
2. **Collect from Suricata**: take back the frames Suricata returned.
3. **Refill**: move free frames from the pool onto the FILL ring.
4. **Wake up or wait**: if the kernel asked for a wakeup (`need_wakeup`), poll the socket, with a 1 ms timeout once
   idle; otherwise sleep 100 µs while idle.
5. **COMP**: collect transmitted frames back into the pool.
6. **RX**: for each received packet: parse it, feed the ML engine, lend it to Suricata, copy it to the other NIC's
   thread, and return the frame to FILL unless Suricata holds it.
7. **ML channel**: process packets other threads sent to this thread's flow shard.
8. **Refill** again.
9. **TX**: take forwarded packets from the other NIC's thread, write them into pool frames and submit them to the TX
   ring.

On shutdown and before a restart, Mantis stops every thread and waits for it to exit before releasing the UMEM, so
no thread can touch freed memory.

## Heartbeat

A thread that hangs (a deadlock, a loop that never returns) leaves XDP attached, so the fail-open bridge never takes
over, while its queue's traffic is redirected into a socket that nobody reads. The heartbeat prevents that:

- Every thread writes `CLOCK_MONOTONIC` into its slot of the heartbeat map at least every 10 ms. An idle loop waits
  at most about 1 ms, so a healthy thread always beats.
- A packet received on one NIC is transmitted by the other NIC's thread, so the XDP program checks the **older** of
  the two threads of its queue. When either has never beaten, or is older than 500 ms, the frame goes straight to the
  other NIC through the DEVMAP, uninspected. Blacklist, TCP flag checks and isolation still apply before that.
- Bypassed frames are counted. Mantis checks the count every 5 seconds and raises an **Inspection bypassed**
  notification (critical, at most every 10 minutes).
- As soon as the thread beats again, its queue returns to inspection. Frames already waiting in the stuck socket's
  RX ring are lost.

## Counters and tuning

Mantis counts the places where the capture path runs short. They appear in the logs:

| Symptom | Meaning | What to change |
|---------|---------|----------------|
| Fill starvation | No free frame to give to FILL, so the NIC may drop packets | Raise `nic.frame_count` |
| Forward channel full | The other NIC's thread could not keep up, and the packet was dropped | Raise `nic.channel_size`, give the threads more cores |
| No TX frames | The pool was empty when forwarding | Raise `nic.frame_count` |
| Flow channel full | The ML flow shard's owner could not keep up | Raise `nic.channel_size`, give the threads more cores |
| Packets uninspected (Suricata) | The Suricata frame limit was reached | Give Suricata more cores (`suricata.worker_cpu_set`), raise `nic.frame_count` |

General guidelines:

- **Queues**: use as many queues as the cores you can give the capture threads, and set the same number with
  `ethtool -L` and `nic.combined_queue_count`.
- **Cores**: keep `xsk_cpu_set`, `ml_cpu_set` and `suricata.worker_cpu_set` apart, so the capture threads never wait
  for inference or rule matching.
- **Rings**: the FILL ring (`fill_queue_size`) is the burst headroom of each queue, and must not exceed
  `frame_count`. The RX, TX and COMP rings rarely need changing.
- **Memory**: every doubling of `frame_count` or the queue count doubles the UMEM; reserve enough huge pages for it.
