# Depth Examples — calibrate the "how deep" bar

Use these side-by-side examples when writing `03-internals.md`. If your draft reads like the "shallow" column, rewrite it to match the "deep" column.

The pattern: **specific struct fields, specific function names, specific file paths, specific hardware/protocol mechanisms, specific numbers.** Not generalities.

---

## Example 1: Ring buffer in a GPU driver (systems / C)

### Shallow (reject this)

> A ring buffer is a circular queue with a head and tail pointer. The producer adds to the head, the consumer reads from the tail. When head catches up to tail, the buffer is full. GPU drivers use ring buffers to send commands to the GPU. The driver writes commands and the GPU reads them.

### Deep (this is the bar)

> In Mesa's amdgpu backend (`drivers/gpu/drm/amd/amdgpu/amdgpu_ring.c`), a ring is an `amdgpu_ring` struct. The key fields:
>
> - `volatile uint32_t *ring` — pointer to the GPU-visible ring memory (GTT or VRAM, mapped into the kernel's GPU address space).
> - `uint64_t gpu_addr` — the GPU virtual address of the ring. Programmed into the hardware's ring base register.
> - `unsigned wptr` — the *write pointer*, maintained by the driver. Incremented with every command submission.
> - `unsigned rptr` — the *read pointer*. For most engines, the GPU writes this back to a shared memory location (the "wb" / write-back page); the CPU reads it from there to know how much the GPU has consumed.
> - `struct amdgpu_wb *wb` — the write-back buffer. The GPU DMA's `rptr` updates here instead of forcing the CPU to read an MMIO register (slow and serializing).
> - `uint32_t doorbell_index` — index into the doorbell aperture. When the CPU notifies the GPU of new work, it writes `wptr` to this doorbell MMIO address. The hardware latches the value and starts fetching commands.
>
> The submission path is roughly: `amdgpu_ring_alloc()` reserves space, `amdgpu_ring_write()` fills it, `amdgpu_ring_commit()` writes the new `wptr` to the doorbell. The GPU's CP (Command Processor) reads commands, and its firmware updates `rptr` in the write-back page via DMA. The CPU observes progress by polling `*ring->wb_cpu_addr` — no MMIO round-trip on the hot path.
>
> Wraparound is handled by sizing the ring to a power of two and masking (`wptr & ring->buf_mask`). The driver guarantees it never writes when `(wptr - rptr) >= ring->max_dw`.
>
> Synchronization with command completion uses **fences**: each submission writes a monotonically-increasing sequence number to a fence address; the CPU waits by polling that address or sleeping on an IRQ.

**Why it's deep**: Names real fields, real files, real hardware mechanisms (doorbell, write-back, MMIO, DMA), real synchronization primitives (fences). A staff GPU engineer reads this and says *"yes that's how it works"*.

---

## Example 2: MCP (Model Context Protocol) — protocol / Python

### Shallow (reject this)

> MCP is a protocol for connecting AI models to external tools. The client sends requests to servers, which expose tools and resources. The protocol is JSON-based.

### Deep (this is the bar)

> MCP is a JSON-RPC 2.0 protocol layered over a transport (stdio or HTTP+SSE / streamable HTTP are the common ones in the official SDKs). The client and server go through a lifecycle:
>
> 1. **Initialize** — client sends `initialize` with its capabilities and protocol version. Server responds with its capabilities (`tools`, `resources`, `prompts`, `logging`) and its version. Both sides must agree on the version or the connection terminates.
> 2. **Initialized notification** — client sends `notifications/initialized` (a JSON-RPC notification, no response expected). Only after this are tool/resource calls valid.
> 3. **Discovery** — client calls `tools/list`, `resources/list`, `prompts/list`. Responses include a `cursor` field for pagination. Tool entries contain `name`, `description`, and `inputSchema` (a JSON Schema object).
> 4. **Invocation** — `tools/call` with `{name, arguments}`. The server returns a result with a `content` array (items can be text, image, or resource references) and an `isError` boolean.
> 5. **Teardown** — transport closes. On stdio that's the subprocess exiting; on HTTP+SSE that's the SSE stream closing.
>
> Key implementation details that trip people up:
> - **Request IDs**: JSON-RPC requires unique IDs per request. The reference SDKs use a monotonic counter per session. Reusing an ID before the response arrives is a protocol violation.
> - **Notifications vs requests**: notifications have no `id` field and get no response. Sending a notification when a request was expected (or vice versa) causes silent bugs.
> - **Progress tokens**: long-running tool calls can emit `notifications/progress` with a `progressToken` from the original request's `_meta` field. Clients that don't handle this get no feedback during long operations.
> - **Transport-specific concerns**: stdio transports must frame messages with newlines (one JSON object per line, no embedded newlines in the JSON). HTTP+SSE has a separate POST endpoint for client→server and an SSE stream for server→client, with a session ID in the `Mcp-Session-Id` header.
> - **Cancellation**: `notifications/cancelled` with the original request's `id`. The server is expected to stop work and not send a response. If the server sends a response anyway, the client should drop it.
>
> The reference implementation of the server state machine lives in `modelcontextprotocol/python-sdk` under `src/mcp/server/session.py` (`ServerSession` class); the request-handling dispatch is in `BaseSession._receive_loop`.

**Why it's deep**: Lifecycle states, exact field names, framing rules, specific failure modes, real file paths.

---

## Example 3: B+ tree (databases / C)

### Shallow (reject this)

> A B+ tree is a balanced tree where all data lives in leaf nodes and internal nodes only store keys. Leaf nodes are linked so range scans are efficient. Databases use B+ trees for indexes.

### Deep (this is the bar)

> PostgreSQL implements B+ trees in `src/backend/access/nbtree/` (the "nbtree" access method). Each node is a fixed-size page — typically 8 KB, matching the buffer-manager page size. The page layout:
>
> - **Page header** (`PageHeaderData`) — 24 bytes. Contains LSN, flags, free-space pointers.
> - **Line pointer array** — grows forward from after the header. Each `ItemIdData` is 4 bytes and points to a tuple offset within the page.
> - **Tuples** — grow backward from the end of the page. Free space sits between the line pointers and the tuples.
> - **Special area** (`BTPageOpaqueData`) — at the end. Holds left/right sibling page numbers, tree level, and flags (leaf, root, deleted, half-dead).
>
> Concurrency: PostgreSQL uses the **Lehman-Yao** (L&Y) protocol with modifications. Key properties:
>
> - **Right-links**: every internal and leaf page points to its right sibling. When a page splits, the split becomes visible atomically via the right-link *before* the parent is updated. A reader that lands on a page and finds its search key is greater than the page's `high key` follows the right-link ("move right") rather than re-descending.
> - **Latches, not locks**: pages are protected by short-duration latches (buffer-manager pins + `LWLock`s on the buffer), not long-held transaction locks. A descender takes a latch on a child, then releases the parent's latch — "latch coupling" / "crabbing".
> - **No lock coupling up**: inserts never hold parent latches while splitting a child. The split is two phases: split the child (taking a new sibling, updating the right-link), then lazily insert the new key into the parent. If the parent pointer is stale, readers recover via right-links.
>
> Tricky bits:
>
> - **High key** vs **data tuples**: every non-rightmost page has a "high key" as its first item — the upper bound for keys on this page. Data tuples start at offset 2.
> - **Page deletion** is a multi-step, crash-safe dance (`_bt_pagedel` in `nbtpage.c`). Marking a page "half-dead" first, then "deleted" after the WAL flushes, ensures a crash doesn't leave an orphan.
> - **Vacuum** is what actually reclaims deleted pages. They remain in the tree marked `BTP_DELETED` until vacuum recycles them, preventing readers from following stale pointers.
>
> WAL: every modification writes a WAL record (`xl_btree_insert`, `xl_btree_split`, `xl_btree_delete`, etc.) *before* the buffer is dirtied. On crash recovery, the WAL is replayed; page splits are idempotent because the right-link is the source of truth.

**Why it's deep**: Exact page layout, specific protocol name (Lehman-Yao), real function names, crash-safety mechanism (WAL + right-links), specific failure modes.

---

## Example 4: TCP congestion control (networking / C)

### Shallow (reject this)

> TCP uses congestion control to avoid overwhelming the network. It maintains a congestion window (cwnd) that grows on success and shrinks on packet loss. Common algorithms include Reno, CUBIC, and BBR.

### Deep (this is the bar)

> The Linux TCP stack implements congestion control as a pluggable module. The interface is `struct tcp_congestion_ops` in `include/net/tcp.h`, with the active algorithm selected per-connection (or system-wide via `net.ipv4.tcp_congestion_control`). Each `tcp_sock` carries:
>
> - `u32 snd_cwnd` — congestion window in **MSS units** (not bytes).
> - `u32 snd_ssthresh` — slow-start threshold; when `snd_cwnd < snd_ssthresh`, in slow start (exponential growth); otherwise in congestion avoidance (linear growth).
> - `u32 snd_cwnd_cnt` — counter used to time `snd_cwnd` increments in congestion avoidance.
> - `enum tcp_ca_state` — one of `Open` / `Disorder` / `CWR` / `Recovery` / `Loss`. Drives which callback the algorithm sees.
>
> **CUBIC** (Linux default since 2.6.19; `net/ipv4/tcp_cubic.c`) is the canonical example. Its window grows as a *cubic function* of time since the last loss event:
>
> - `W_cubic(t) = C * (t - K)^3 + W_max`
> - `W_max` is the window at the last loss; `K = (W_max * β / C)^(1/3)` brings the curve back to `W_max` after a fixed real-time interval, *not* after a fixed RTT count. The fixed-real-time-interval property is what makes CUBIC fair to high-RTT flows.
> - Constants `C = 0.4`, `β = 0.7` are baked into the algorithm.
> - On loss: `ssthresh = max(W * β, 2)`, `cwnd = ssthresh`.
>
> The state machine is driven by ACK arrivals through `tcp_ack()` in `net/ipv4/tcp_input.c`. **Fast retransmit** is triggered after 3 duplicate ACKs (`tp->reordering`, default 3); the connection enters `Recovery`, the algorithm's `.set_state` callback fires, `ssthresh` is set, and `cwnd` is multiplicatively decreased. **RTO timeout** triggers `Loss` state — much harsher: `cwnd` resets to 1, the algorithm restarts in slow start.
>
> **BBR** (`net/ipv4/tcp_bbr.c`, since Linux 4.9) is a fundamentally different approach. Instead of treating loss as the congestion signal, BBR estimates two quantities and paces packets to stay in equilibrium:
>
> - `bw` — estimated bottleneck bandwidth (max windowed delivery rate).
> - `min_rtt` — estimated propagation delay (windowed minimum RTT).
>
> The Bandwidth-Delay Product `BDP = bw * min_rtt` is the optimal in-flight count; BBR cycles its pacing rate through `[bw * 1.25, bw, bw * 0.75]` to probe for more bandwidth and drain the queue.
>
> Pitfalls:
> - **Bufferbloat with CUBIC**: large bottleneck buffers let CUBIC fill them before triggering loss, inflating RTT badly.
> - **BBRv1 unfairness with CUBIC**: BBR's pacing model and CUBIC's loss-driven model don't compose well in mixed deployments — BBRv2/BBRv3 try to fix this with a loss signal back in the loop.
> - **TCP friendliness**: CUBIC's window-growth curve was designed to back off to Reno-like behavior in short-RTT regimes for fairness with legacy Reno; this is in `bictcp_acked()` via `tcp_friendliness`.

**Why it's deep**: Real struct fields, real function names, real file paths, named algorithms with their actual constants and equations, specific deployment failure modes. A network engineer reads this and says *"yes, that's how Linux TCP actually works"*.

---

## Example 5: TLS 1.3 handshake (security / cross-language)

### Shallow (reject this)

> TLS handshake establishes a secure connection. The client sends a hello, the server responds with its certificate and key share, and they derive a shared key. TLS 1.3 is faster than 1.2.

### Deep (this is the bar)

> TLS 1.3 (RFC 8446) is a 1-RTT handshake (or 0-RTT for resumption). The wire-level message sequence:
>
> ```
> Client                                               Server
> ClientHello                  -------->
>   + key_share (ECDHE pub keys for groups it supports)
>   + signature_algorithms
>   + supported_versions
>   + pre_shared_key (if resuming)
>                              <--------    ServerHello
>                                            + key_share (selected group, server's ECDHE pub key)
>                                            + EncryptedExtensions
>                                            + Certificate (if not PSK)
>                                            + CertificateVerify
>                                            + Finished
> Finished                     -------->
> [Application data]                       [Application data]
> ```
>
> Crucially, **everything after `ServerHello` is encrypted under the handshake traffic secret**, including the certificate. This is a major change from TLS 1.2, where the certificate was in the clear and let middleboxes inspect SNI/cert.
>
> The key schedule is HKDF-based (RFC 5869). Starting from a Pre-Shared Key (or zero) and the ECDHE shared secret:
>
> - `Early Secret = HKDF-Extract(0, PSK)`
> - `Handshake Secret = HKDF-Extract(Early Secret, ECDHE_shared)`
> - `Master Secret = HKDF-Extract(Handshake Secret, 0)`
>
> Each level derives multiple traffic secrets via `HKDF-Expand-Label` with labels like `"c hs traffic"`, `"s hs traffic"`, `"c ap traffic"`, `"s ap traffic"`. From each traffic secret, the actual AEAD key + IV are derived for record encryption.
>
> Key implementation details:
>
> - **Cipher suites are simplified**: only AEAD-with-PRF combinations remain. RSA key transport is gone; only `(EC)DHE` for forward secrecy. RC4, CBC, MD5, SHA-1 are gone.
> - **Post-handshake messages**: `NewSessionTicket` (after handshake completes — used for resumption), `KeyUpdate` (rotates traffic keys mid-connection without renegotiation).
> - **0-RTT** uses an *early-data* key derived from the resumption PSK. The early data is replayable — applications must opt in only for idempotent operations. The server can reject early data if its replay-detection cache says it might be replayed.
> - **Downgrade protection**: ServerHello's random has 8 sentinel bytes baked in for TLS 1.2 / TLS 1.1 fallback; a TLS 1.3 client that sees them rejects the connection. Prevents a MITM from forcing a downgrade.
>
> Reference implementations to read: OpenSSL's `ssl/statem/statem_*.c` (state machine driving the handshake), Go's `crypto/tls/handshake_client_tls13.go` and `handshake_server_tls13.go` (clean, readable, single-file per role), BoringSSL's `ssl/tls13_*.cc`. The single most useful comparison for understanding state-machine clarity: read the Go implementation and the OpenSSL implementation side-by-side.

**Why it's deep**: Real RFC, real wire format with precise field semantics, real HKDF labels, real file paths in three reference implementations, named security properties (downgrade protection, forward secrecy, replay properties).

---

## Example 6: PID controller tuning (control engineering — non-software topic)

This example exists to show that the depth bar generalizes to topics that don't have "source code" in the software-engineering sense. The "named implementation" becomes a named industrial controller; "struct fields" become named tunable parameters; "file paths" become datasheet sections and standard references; the substance — specifics, not generalities — is the same.

### Shallow (reject this)

> A PID controller has three terms — proportional, integral, derivative. You tune the gains (`Kp`, `Ki`, `Kd`) until the system responds well: not too slow, not too oscillatory. Common tuning methods include Ziegler-Nichols and trial-and-error.

### Deep (this is the bar)

> A PID controller in standard ISA form computes `u(t) = Kp · ( e(t) + (1/Ti) ∫e dτ + Td · de/dt )`, where `e = SP − PV` (setpoint minus process variable). Tuning means picking `Kp`, `Ti` (integral time, in seconds or minutes), and `Td` (derivative time). The classic **Ziegler-Nichols closed-loop method** (the *ultimate-gain* method) procedure:
>
> 1. With I and D off (`Ti → ∞`, `Td = 0`), increase `Kp` until the closed loop sustains a stable oscillation. Record this `Kp` as `Kp_ult` (ultimate gain) and the period of oscillation as `Pu`.
> 2. For "classic PID":
>    - `Kp = 0.6 · Kp_ult`
>    - `Ti = 0.5 · Pu`
>    - `Td = 0.125 · Pu`
>
> These are starting values, not finals — they're known to be aggressive (Z-N targets ~25% overshoot and decay-quarter-amplitude). For loops where overshoot is unacceptable (boiler temperature, batch reactor) you back off `Kp` ~30-50% and increase `Ti`. Modern variants (Tyreus-Luyben for chemical processes; Åström-Hägglund AMIGO for FOPDT models) target less overshoot.
>
> **Integral windup** is the failure mode that bites every real deployment. When the actuator saturates (valve at 100%, motor at max torque), `PV` can't catch `SP`, so the integral term keeps accumulating. When the demand finally drops, the integrator is so wound up the controller stays saturated long after it shouldn't, causing major overshoot. The standard fix is **back-calculation anti-windup**: the integrator update becomes
>
> $$ \dot{I} = (K_p / T_i) \cdot e + (1/T_t) \cdot (u_{sat} - u) $$
>
> where `u_sat` is the actually-applied (post-saturation) output and `u` is the unclamped controller output. The correction term unwinds the integrator at a rate set by the *tracking time constant* `Tt`. Per Åström and Hägglund (*Advanced PID Control*, 2006, ch. 3), a robust default is `Tt ≈ √(Ti · Td)`. Smaller `Tt` unwinds faster but couples noise into the integrator; larger `Tt` unwinds slowly and risks residual overshoot.
>
> **Derivative kick** is a second-order failure that comes from naïve implementation. If you compute `de/dt` directly on `e = SP − PV` and the operator steps the setpoint, `e` jumps instantly, and `de/dt` becomes a huge spike — driving the actuator into a violent transient. The fix is universal in industrial controllers: compute the derivative on `−PV` only (the *derivative-on-measurement* form):
>
> $$ u(t) = K_p \cdot e(t) + (K_p / T_i) \int e \, d\tau \;-\; K_p \cdot T_d \cdot \frac{d(PV)}{dt} $$
>
> Setpoint changes no longer trigger the derivative term; only actual process changes do.
>
> In **Rockwell Studio 5000 / Logix**, the standard process PID is the `PIDE` function block (Process PID Enhanced — `Logix5000 Controllers Process Control and Drives Instructions`, publication 1756-RM006, the `PIDE` instruction reference). Its tunable parameters map directly onto the textbook controller:
>
> - `PGain` — proportional gain (dimensionless if `EGain` is left at 1.0).
> - `IGain` — integral gain in **1/minute** when `TimeMode = 0` (default), or 1/sec when `TimeMode = 1`. Note the inversion: in Logix, `IGain = 1/Ti` directly; doubling `IGain` doubles integral action.
> - `DGain` — derivative gain in **minutes** (or seconds) — equivalent to `Td`.
> - `DependIndept` — selects ISA *dependent* form (gains share `PGain`) vs *independent* form (each term has its own gain). Tunings published in textbook Z-N form assume *dependent*; mixing it up is a classic deployment bug.
> - `PVEProportional` / `PVEDerivative` — boolean flags that route the proportional and derivative terms off `PV` instead of off `e`. The defaults (P-on-error, D-on-PV) prevent derivative kick but leave proportional kick — for setpoint-tracking loops, set `PVEProportional = 1` to suppress proportional kick too (the form sometimes called *I-on-error, PD-on-measurement*).
> - `CVHLimit` / `CVLLimit` and `WindupHIn` / `WindupLIn` — anti-windup output limits, plus a pair of boolean *external windup status* inputs. The latter is what makes cascade loops safe: the outer loop wires the inner loop's `WindupHOut` / `WindupLOut` (the corresponding *outputs*) into its own `WindupHIn` / `WindupLIn` and freezes its integrator when the inner loop is saturated.
>
> The **cascade-loop failure mode** is where all of this comes together. In a typical cascade — temperature outer loop's CV becomes the setpoint of a flow inner loop — if the flow valve saturates wide open, the *inner* PID's anti-windup correctly freezes its integrator, but the *outer* PID has no idea anything is wrong. Its `PV` (temperature) keeps lagging `SP`, so its integrator winds up positive. When the temperature finally catches up and crosses `SP`, the wound-up integrator keeps the outer controller demanding maximum flow long after it should have backed off — temperature overshoots significantly, then has to be pulled back through a long, oscillatory recovery. The fix in `PIDE` is wiring the inner block's `WindupHOut` into the outer block's `WindupHIn`; the outer integrator then freezes whenever the inner is saturated, so it never winds up beyond what the inner loop can actually deliver. Equivalent in Siemens SIMATIC PCS 7 is the `CONT_C` block's `QSP_HLM` (setpoint high-limit reached) status feeding the upstream block's `INT_HOLD`; the principle is the same. A control engineer reading a tuning that doesn't address this for a cascade says *"this won't survive the first batch"*.

**Why it's deep**: Names a real standard form (ISA), a real tuning method (Ziegler-Nichols closed-loop) with the actual formulas, names a real industrial controller (Rockwell `PIDE`) with actual parameter names and unit conventions, names a real reference (Åström & Hägglund for the `Tt` heuristic and Rockwell publication 1756-RM006), names a real failure mode (cascade windup) with the specific mitigation (`WindupHIn` wiring). The "code" of control engineering is the named formula + the named industrial-controller parameter; the depth bar transfers cleanly from CS.

---

## The pattern

What makes all six "deep" versions work — and how each property generalizes from CS to non-software domains (Example 6):

1. **Named implementation** — amdgpu / MCP Python SDK / PostgreSQL nbtree / Linux `tcp_cubic.c` / OpenSSL `statem` / Rockwell `PIDE`. Not "a typical GPU driver" / "an MCP server" / "a B+ tree" / "TCP congestion" / "the TLS handshake" / "a PID controller". Pick one and go deep. (For non-software topics: a named industrial controller, a named instrument, a named lab procedure, a named standard.)
2. **Struct field names and sizes** — `amdgpu_ring`, `ItemIdData`, `BTPageOpaqueData`, `tcp_sock` fields. The reader can `grep` for them. (For non-software topics: named tunable parameters with units, named equation terms, named IC pin numbers, named reagents and concentrations.)
3. **File paths** — `drivers/gpu/drm/amd/amdgpu/amdgpu_ring.c`, `src/mcp/server/session.py`, `src/backend/access/nbtree/`, `net/ipv4/tcp_cubic.c`, `ssl/statem/statem_*.c`. (For non-software topics: datasheet section / publication number / RFC number / ASTM standard ID / chapter in a canonical reference like Åström & Hägglund.)
4. **Hardware / OS / runtime / network / protocol / physical interactions explicit** — doorbells, MMIO, DMA, WAL, right-links, AEAD, HKDF labels, actuator saturation, sensor sampling, integrator anti-windup. Not *"the system does X"*.
5. **Named protocols / algorithms / methods** — Lehman-Yao, JSON-RPC 2.0, MESI, CUBIC, BBR, HKDF, 0-RTT, Ziegler-Nichols, Åström-Hägglund AMIGO. Protocols, algorithms, and named methods have names; use them.
6. **Concrete failure modes in the same breath as the mechanism** — *"here's how split works, and here's what happens on crash"*; *"here's how CUBIC grows, and here's how it interacts badly with bufferbloat"*; *"here's how the integrator works, and here's how cascade windup destroys the loop without `WindupHIn` wiring"*.

If your draft of `03-internals.md` doesn't have these six properties (in the form appropriate for your topic — code citations for software, equation/parameter/standard citations for non-software), rewrite it.
