# Remotes

You can steer trains from a phone, tablet or physical remote with a **Z21 app**, **ROCO Z21 WlanMaus**,
**LongFred**, **Engine Driver** or **WiFred**. BigFred uses the same roster and permissions as
the BigFred throttle view — you only drive locomotives you are allowed to use on the layout.

<div class="screenshot-gallery" markdown="0">
<div class="screenshot-item">
<input type="checkbox" id="remote-device-z21" class="screenshot-lb-toggle">
<label for="remote-device-z21" class="screenshot-thumb">
<img src="/docs/assets/devices/tcs.png" alt="Z21 app">
<span>Z21 app</span>
</label>
<div class="screenshot-lightbox">
<label for="remote-device-z21" class="screenshot-lightbox-backdrop" aria-label="Close"></label>
<img src="/docs/assets/devices/tcs.png" alt="Z21 app">
</div>
</div>
<div class="screenshot-item">
<input type="checkbox" id="remote-device-wlanmaus" class="screenshot-lb-toggle">
<label for="remote-device-wlanmaus" class="screenshot-thumb">
<img src="/docs/assets/devices/wlanmaus.jpg" alt="ROCO Z21 WlanMaus">
<span>ROCO Z21 WlanMaus</span>
</label>
<div class="screenshot-lightbox">
<label for="remote-device-wlanmaus" class="screenshot-lightbox-backdrop" aria-label="Close"></label>
<img src="/docs/assets/devices/wlanmaus.jpg" alt="ROCO Z21 WlanMaus">
</div>
</div>
<div class="screenshot-item">
<input type="checkbox" id="remote-device-wifred" class="screenshot-lb-toggle">
<label for="remote-device-wifred" class="screenshot-thumb">
<img src="/docs/assets/devices/wifred.jpg" alt="WiFred">
<span>WiFred</span>
</label>
<div class="screenshot-lightbox">
<label for="remote-device-wifred" class="screenshot-lightbox-backdrop" aria-label="Close"></label>
<img src="/docs/assets/devices/wifred.jpg" alt="WiFred">
</div>
</div>
</div>

## Your handsets

1. Open **Menu** → **My** → **Handsets**.
2. Choose the **command station** for your layout.

The page lists your paired handsets and updates by itself. You can have several at
once.

To pair another one:

1. Click **Add a handset** and choose its type.
2. Either tick **All vehicles I am allowed to drive on this layout**, or pick specific
   locomotives.
3. Click **Generate pairing code**.

The page shows a code and short instructions. Codes expire after a few minutes —
generate a new one if needed.

If no command station appears, ask whoever runs BigFred at your club to enable
handset support for your layout.

## LongFred

- **With your login and PIN saved** in the handset there is nothing to do: it pairs
  when it connects to BigFred.
- **Without an account:** generate a code for **LongFred, WiFred, Engine Driver**. The
  handset opens the code screen by itself, or choose **Server** → **Pair**.

A LongFred also shows its battery and signal on the handsets page.

## Z21 app

1. Generate a code for **ROCO Z21** and note **CV3** and **CV4**.
2. In the Z21 app, connect to BigFred using the address your club uses (the same
   one shown with the code).
3. On any locomotive — it does not matter which you choose; no CV values are sent to a real locomotive — open programming and enter **CV3** and **CV4** with the values from BigFred.

When pairing works, the handset appears on the list.

## ROCO Z21 WlanMaus

### Pairing with the keyboard

1. Open any locomotive
2. Enter your pairing code with the keyboard (e.g. 168421 -> F1 F6 F8 F4 F2 F1)

## Engine Driver / WiThrottle

1. Generate a code for **LongFred, WiFred, Engine Driver** and note it.
2. In the app, connect to BigFred using the address your club uses.
3. Complete pairing in one of these ways:
   - set **Device name** to the six-digit code (no spaces), or
   - from the loco list, select **Pair with BigFred** and press function keys
     **F0–F9** once per digit (for example code `122145`: F1, F2, F2, F1, F4, F5).

When pairing works, the handset appears on the list. You can then choose a real
locomotive from the roster.

## While you drive

- After a short pause with the app still connected, BigFred **brakes** the
  locos that handset was driving (a few seconds). Open the throttle again and
  they move.
- **Z21 app / WlanMaus:** if there is no connection for about a **minute**,
  you must pair again.
- **Engine Driver / WiThrottle / WiFred:** closing the app does **not** drop
  the pairing. Re-open it on the same Wi-Fi within a few days and continue
  without a new code.
- **Change vehicles** on the handsets page changes which locomotives a handset may
  drive, without a new code.
- Your handsets do not disturb each other: when one loses contact, trains you drive
  from another keep going.
- When you finish, use **Unpair** on the handsets page or close the app
  normally. Locomotives this handset was driving stop.

## Something wrong?

| Problem | What to try |
|---------|-------------|
| No command station in the list | Ask your club’s BigFred operator to enable handsets for this layout. |
| Pairing code expired | Generate a new code on the handsets page. |
| The loco does not move | Check that it is on the layout roster and included in your allowed vehicles. |
| Connection dropped | Open the app again on the same Wi‑Fi. Z21 / WlanMaus may need a new pairing code after about a minute offline; Engine Driver / WiThrottle usually do not. |
