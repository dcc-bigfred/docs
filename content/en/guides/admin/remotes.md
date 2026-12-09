# Handset sessions

A user can have any number of handsets on a command station. Each has **two**
independent states. Mixing them up is the usual reason a club operator cannot tell
why a throttle is offline but still paired.

| State | Where it lives | What it means |
|-------|----------------|---------------|
| **Presence** | The `dcc-bus` daemon for that command station | The handset is shown as **Online** |
| **Pairing** | Redis (`bigfred:remote:active:…`) | The user may come back **without a new pairing code / PIN** |

A WiThrottle handset can go offline and come back without pairing again.
A Z21 handset (default settings) cannot: after a minute of silence its pairing
is gone, and so is its row.

This page is about **session lifetime**. Drive leases (who may move which
address) are a separate layer — see [Slots](slots.md).

---

## Three clocks

Every paired handset is subject to three timeouts. They do not share a
single setting.

| Clock | Default | What happens |
|-------|---------|--------------|
| **Idle brake** (`handsetBrakeSecs`, 6–60 s, default **6 s**) | Set at pairing | Locos driven by that handset are braked. The session stays. The row shows **Braked (idle)**. |
| **Presence** | Protocol-specific (below) | The handset goes **Offline** |
| **Pairing** | Protocol-specific (below) | Redis session is deleted; the user must pair again |

Any UDP or TCP traffic counts as activity, including Z21 keepalives the app
sends in the background. “Silent” means **no packets at all**, not “the
operator is not touching the throttle”.

---

## Per protocol

### Z21 app / WlanMaus — IP stickiness **off** (default)

Follows [Z21 LAN §1.1](../../specs/bigfred/protos/z21.md#11-communication):
a client that sends no UDP for **60 seconds** is removed from the participant
list. BigFred also **unpairs** at that moment.

The session key is `IP:port`. A reconnect that changes the UDP source port
looks like a **new** handset.

| Event | Presence | Pairing | What the user sees |
|-------|----------|---------|--------------------|
| Silent **under 6 s** | Stays | Stays | Normal driving |
| Silent **6 s – 60 s** | Stays | Stays | Locos braked; row tagged **Braked (idle)** |
| Silent **over 60 s** | Gone | **Gone** | Must pair again |
| App closed / Wi-Fi drop, back **within 60 s on the same IP:port** | Refreshed | Stays | Continues |
| Reconnect with a **new UDP port** | New row | Old pairing stays until it times out (~60 s) | Must pair again; the old row does not prevent it |
| `dcc-bus` restart | List empty, then rebuilt from Redis | Stays if the handset speaks within a minute after the start | Continues, or pairs again |

### Z21 app / WlanMaus — IP stickiness **on**

**Admin → Command stations** → *Session bound to IP (IP stickiness)*.

The same flag does **two** things at once (they are not separately
configurable):

1. Session key is the **IP only**, so a new UDP port on the same address is
   still the same handset.
2. Presence **and** pairing last **72 hours** of silence instead of 60 s.

| Event | Presence | Pairing |
|-------|----------|---------|
| Silent **over 60 s** | Stays (until 72 h) | Stays |
| Reconnect, **same IP, new port** | Same row | Stays |
| Reconnect, **different IP** | New row | Old pairing stays until unpair or 72 h; the new one works beside it |
| Two handsets behind the **same NAT IP** | **One** session | The second device inherits the first user’s pairing |

Turn this on only when the club router keeps a stable IP per handset
(DHCP reservation or NAT source-IP stickiness). Otherwise a later visitor
can receive an IP that still owns someone else’s pairing.

### WiThrottle / LongFred / Engine Driver / WiFred

Presence and pairing are **split**. Closing the TCP socket (or the idle
sweep after **120 s** of silence on a stuck socket) turns the row **Offline**.
Redis pairing survives until **72 hours** without activity, the handset
sends `Q`, or someone unpairs it.

| Event | Presence | Pairing | What the user sees |
|-------|----------|---------|--------------------|
| Silent **under 6 s** | Stays | Stays | Normal driving |
| Silent **6 s+** with the socket still open | Stays | Stays | Locos braked; row tagged **Braked (idle)** |
| App closed / TCP disconnect | Gone | **Stays** (72 h) | Re-open the app on the same Wi-Fi — **no new pairing code** |
| Silent **over ~15 s** with heartbeat (`*+`) enabled | Gone (e-stop, then drop) | Stays | Same as disconnect |
| Idle **72 h** with no reconnect | Gone | **Gone** | Must pair again |
| `dcc-bus` restart | List empty | Stays | Reconnect without pairing |

**Session expires** in the details is the pairing deadline (last seen + 72 h),
not the TCP socket lifetime.

A **LongFred** with a saved login and PIN never needs a code: without a session it
registers again by itself.

---

## What you see

Users have their own handsets under **Menu → My → Handsets**. Admins have all
handsets of the layout under **Menu → Administration → Handsets**, also connected ones
that nobody paired. Both pages update by themselves.

| Column | Meaning |
|--------|---------|
| **Owner**, **Handset**, **Command station** | Who paired what, and where |
| **State** | **Online**, **Offline** (paired, not connected), **Braked (idle)**, **Not paired** |
| **Signal**, **Battery** | Reported once a minute by a LongFred. Other handsets do not report; the cell shows “—” |
| **Ping** | Measured by the hub (BigFred OS). Many phones do not answer; the cell shows “—” |
| **Disconnect** | Unpairs the handset; locomotives it drives make an emergency stop. Recorded in the audit log |

**Disconnect is not a block.** A LongFred with a saved login pairs again when its
operator drives or reconnects. Deactivate the account to keep its owner out.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Z21 user must pair again after a minute in a tunnel / flaky Wi-Fi | Default Z21 follows LAN §1.1 (60 s, no UDP) | Expected. If the club has stable per-handset IPs, consider IP stickiness — and read the cost above |
| Z21 user must pair again after every screen lock, even after a few seconds | Source UDP port changed, so it counts as a new handset | Enable IP stickiness if IPs are reserved |
| WiThrottle is offline but still drives after reopening the app | Presence dropped; pairing survived | Expected |
| A LongFred says “Update BigFred” | BigFred is older than the handset firmware | Update BigFred |
| Ghost Z21 on the list that nobody is holding | Sticky Z21 with no recent UDP | **Disconnect**, or wait out the 72 h pairing TTL |
| Two WlanMaus units fight over the same locos after enabling stickiness | Both share one public/NAT IP, so they share one session | Turn stickiness off, or give each handset a reserved DHCP address |

---

## Related

- User walkthrough: [Remotes](../user/remotes.md)
- Pairing, handset API and stop rules: [`docs/handsets.md`](https://github.com/dcc-bigfred/bigfred/blob/master/docs/handsets.md) in the BigFred repository
- Z21 LAN idle rule: [Protocol §1.1](../../specs/bigfred/protos/z21.md#11-communication)
- Drive leases (who may move which address): [Slots](slots.md)
