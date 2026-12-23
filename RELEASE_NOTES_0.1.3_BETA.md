# CiArpeBCD536 0.1.3 BETA

Fourth beta for testers with a **Uniden BCD536HP + Uniden WiFi module**, built on the reports from a real scanner.

What changes from 0.1.2:
- **"Number tag" field** under CHANNEL: type the channel number tag and press "Go to tag" (or Enter). The favorites list and system are the ones being scanned; you can also write system-channel (2-12) or list-system-channel (1-2-12). It uses the Uniden JNT command. **Not yet confirmed on a real BCD536HP:** if you try it, please send us the "Log for testers", it contains the result.
- **Position on the map for any frequency**, analog too: right-click a channel in the list, then "Position on the map…" (latitude, longitude). It appears on the map of the DMR tab. Never automatic; "Remove the position on the map" takes it away.
- **Channel key of the drawn panel** now works like the CHANNEL button on the left. The Number tag field is the recommended way to jump to a tag.
- **Interface size:** after changing it, the automatic restart no longer keeps the old size.

Known limits:
- With the program's interface size below 100% the Flightradar24 and DMR maps fill only part of their area. Keep 100% if you use the maps.
- Frequency positions are shown on the map of the DMR tab, not on the aircraft map.
- The favorites and settings files can be read and written only over the USB cable. Over WiFi the program reads the channels in the scanner memory, not the files.
- The first letter of the big texts may refresh with a short delay.
- So far tried on only one real BCD536HP (firmware 1.28.16).

Free, no purchase, no activation; this beta expires on 01/19/2027. If you have an earlier beta, the program offers the update by itself.

How to test: see BETA_TESTER_GUIDE.md. Feedback: ciarpeservizio@gmail.com
