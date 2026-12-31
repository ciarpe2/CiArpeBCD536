# CiArpeBCD536 – Windows companion for the Uniden BCD536HP (BETA)

<img src="img/icon.png" width="96" align="right">

**Beta testers wanted: owners of a Uniden BCD536HP with the Uniden WiFi module.**

![CiArpeBCD536 main window (simulated scanner)](img/window_en.png)

CiArpeBCD536 is a free beta test version of a Windows program that controls and listens to the
Uniden BCD536HP scanner over your home WiFi network. It comes from
[CiArpeSDS](https://github.com/ciarpe2/CiArpeSDS), our program for the Uniden SDS200.

> **First real-scanner test (0.1.1):** on a BCD536HP with firmware 1.28.16 a tester confirmed model and
> firmware detection, reading the favorites list, status, display, Avoid and WiFi audio.
> The other functions (search, Close Call, Discovery, recordings, list editor) still have to be confirmed
> on a real scanner – we don't own one. That is why we need you.

## What it does (to be verified on a real scanner)
- Scanner audio on the PC over WiFi
- "Now listening" panel: frequency, mode, system, department, channel, signal
- Scan control: hold, resume, avoid, jump to a channel
- Channel list from the scanner, direct frequency (Quick Search Hold)
- Search, Close Call and Discovery buttons
- Drawn front panel with keys and VOLUME/SQUELCH knobs
- Recordings, set scanner clock from the PC, list editor (USB)
- Example list with 30 public US channels (NOAA weather, marine, aviation, FRS/GMRS, ham calling)

There is **no RF waterfall**: the BCD536HP doesn't have one.

## New in 0.1.8
- **Permanent Avoid:** two or three seconds after the AVOID key, and when the scanner is held on a channel, the program reads the Avoid state back from the scanner and updates the channel list and the button (conventional channels). A timed AVOID that ends should no longer remove a permanent one.
- **"Last" in the channel list:** it now also follows the sites of trunked systems (system, site and voice frequency) and channels such as 446.00625, whose last digits the scanner cuts off.
- **Waveform size:** one size for the aircraft page and one for the other pages, kept after a restart. The first start of a new version still uses the standard layout.
- **Radiosondes:** in Auto the page opens by itself only if SondeHub shows a sonde on that frequency, seen in the last 30 minutes within 250 km of the home position you set. The Sondes button always works.
- **DMR map:** new option in Settings, off by default, to open it in Auto on the frequencies you gave a position to.
- **List editor:** character encoding, line endings and quotes in names are kept; one Undo for an action on several rows; unsaved changes are no longer lost when you switch to USB mode or close the program.
- **Scanner commands:** RESUME goes back to scanning after a Quick Search Hold; timed AVOIDs are forgotten only when the scanner confirms; faster closing when the scanner does not answer; profiles work with systems that have the same name.
- **Remote page:** requests coming from other sites are refused, and five wrong PINs lock it for a while.

After the update the remote page on a phone asks for the PIN once more. These changes have been tried with our simulator only, not yet on a real BCD536HP.

Confirmed on a real BCD536HP by a tester, from 0.1.7: the maximum time on a channel and the double AVOID.

### New in 0.1.7
- **Maximum time on a channel:** it now counts the whole stay, pauses included. It works even if the other two times are off, and it shows the seconds left. When it ends, the channel is avoided for the time set in Settings and scanning moves on.
- It also covers **talkgroups on trunked systems** (only talkgroups in your favorites list: for the others the scanner refuses the command).
- **DMR map:** the label of the station on the air is always in front of the others.
- **Positions:** you can give one from the list of radios too (right-click). On a trunked site in your list it applies to all its frequencies. A position given in the channel list is now used by the DMR map.
- A few labels that stayed in Italian are now in English.

### New in 0.1.6
- AVOID on the drawn panel is the scanner's real key, with no time limit; the one in "Now listening" is still the timed one.
- New button "Clear all timed AVOIDs".
- Choose a channel's position with a click on the map, and copy coordinates from the map.
- "Go to tag" shows its result right under the field; the number boxes in Settings accept digits directly.
- Airband transcription (separate package, experimental, English only, it can be wrong): the beginning of a long sentence is no longer lost.

The new functions have been tried with our simulator only, not yet on a real BCD536HP.

Confirmed on a real BCD536HP by a tester: the Channel key of the drawn panel (Channel, number, Channel) and the HOLD row, both from 0.1.4.

## Known limits
- With the interface size below 100% the Flightradar24 and DMR maps fill only part of their area: keep 100% if you use the maps.
- WiFi audio can still skip on some networks or PCs; the cause is not known yet.
- Favorites and settings files are read and written only over the USB cable, not over WiFi.
- Frequency positions are shown on the map of the DMR tab, not on the aircraft map.

## Download
Latest beta: **[Releases](https://github.com/ciarpe2/CiArpeBCD536/releases/latest)** – `CiArpeBCD536_beta.zip`
(check it against `SHA256SUMS.txt`).

- Free beta, no purchase, no activation. It expires after one month; then download the newer version.
- Windows 10 or 11, on the same home network as the scanner.
- Windows may say "Unknown publisher": *More info → Run anyway*.
- Without a scanner you can look around with `CiArpeBCD536.exe --simulatore` (simulated scanner).

## How to help
Read **[BETA_TESTER_GUIDE.md](BETA_TESTER_GUIDE.md)** (11 short checks, 15–30 minutes).
Then press **"📋 Log for testers"** in the program and email the ZIP from your Desktop to
**ciarpeservizio@gmail.com**, with your firmware version and what worked or didn't.

## Notes
- The program only sends a command when you press a button. Before writing a channel list it always saves a copy on the PC.
- Uniden and BCD536HP are trademarks of their owners. CiArpeBCD536 is not affiliated with Uniden.

CiArpe – also makes [CiArpeSDS](https://www.criservizi.it/ciarpesds/en/) (Uniden SDS200) and
[CiArpeConnect](https://ciarpe2.github.io/CiArpeConnect-SDRconnect/) (SDR receiver and decoders).
