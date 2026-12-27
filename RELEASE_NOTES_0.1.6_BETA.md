# CiArpeBCD536 0.1.6 BETA

Seventh beta for testers with a **Uniden BCD536HP + Uniden WiFi module**. Most of it comes from the reports of our tester on a real scanner.

What changes from 0.1.5:
- **AVOID on the drawn panel** (and on the web page) is now the scanner's real key, with no time limit. Right-click is the long press: the program asks first, because with a channel on hold the scanner then clears all its Avoids. The AVOID in "Now listening" is still the timed one.
- **New button "Clear all timed AVOIDs":** puts the channels skipped for a time back in the scan, one at a time. Avoids set with the scanner's key are not touched.
- **Position on the map:** right-click a channel > "Choose the position with a click on the map…". Right-click the map > "Copy the coordinates".
- **"Go to tag":** the result is now shown right under the field. An incomplete tag is refused with an explanation.
- **Settings:** you can type digits directly in the number boxes ("no limit", "off").
- **Airband transcription** (separate package, **experimental, English only, it can be wrong**): the beginning of a long sentence is no longer lost, and its end is no longer written a second time on its own. If you already have the package, you don't need to download it again.
- **Flightradar24 map locked:** a recognised aircraft already in view is circled in red for one minute, without moving the map.

**The new functions have been tested with our simulator only, not yet on a real BCD536HP: please tell us how they behave.**

To confirm on a real BCD536HP, first on a channel you don't need:
- one click on AVOID in the drawn panel: temporary Avoid, as on the scanner?
- two quick clicks: permanent Avoid?
- right-click with a channel on hold: which Avoids does the scanner clear?

Known limits:
- WiFi audio can still skip on some networks or PCs. The cause is not known yet: please send us the "Log for testers".
- With the program's interface size below 100% the Flightradar24 and DMR maps fill only part of their area. Keep 100% if you use the maps.
- Frequency positions are shown on the map of the DMR tab, not on the aircraft map.
- The favorites and settings files can be read and written only over the USB cable. Over WiFi the program reads the channels in the scanner memory, not the files.
- The program has been tried on only one real BCD536HP so far (firmware 1.28.16).

Free, no purchase, no activation; this beta expires on 01/19/2027, the same date as 0.1.5. If you have an earlier beta, the program offers the update by itself.

How to test: see BETA_TESTER_GUIDE.md. Feedback: ciarpeservizio@gmail.com
