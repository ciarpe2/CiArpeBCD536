# CiArpeBCD536 0.1.7 BETA

Eighth beta for testers with a **Uniden BCD536HP + Uniden WiFi module**. It comes from the report of our tester on 0.1.6.

What changes from 0.1.6:
- **Maximum time on a channel:** it now counts the whole stay, pauses included. It works even if the other two times are off, and it shows the seconds left. When it ends, the channel is avoided for the time set in Settings and scanning moves on.
- It also covers **talkgroups on trunked systems** (not yet tried on a real scanner: please tell us if it moves on).
- **DMR map:** the label of the station on the air is always in front of the others.
- **Positions:** you can give one from the list of radios too (right-click). On a trunked site in your list it applies to all its frequencies. A position given in the channel list is now used by the DMR map.
- A few labels that stayed in Italian are now in English.

**These changes have been tested with our simulator only, not yet on a real BCD536HP: please tell us how they behave.**

Two problems are still open, and we need your help to find the cause:
- **Double click on AVOID** does not always give a permanent Avoid: try it a few times, then press "Log for testers" and send us the ZIP.
- **Digital channels missing from the history:** please send a screenshot of the Activity list while the scanner is receiving a digital channel.

Known limits:
- WiFi audio can still skip on some networks or PCs. The cause is not known yet: please send us the "Log for testers".
- With the program's interface size below 100% the Flightradar24 and DMR maps fill only part of their area. Keep 100% if you use the maps.
- Frequency positions are shown on the map of the DMR tab, not on the aircraft map.
- The favorites and settings files can be read and written only over the USB cable. Over WiFi the program reads the channels in the scanner memory, not the files.
- The program has been tried on only one real BCD536HP so far (firmware 1.28.16).

Free, no purchase, no activation; this beta expires on 01/19/2027, the same date as 0.1.6. If you have an earlier beta, the program offers the update by itself.

How to test: see BETA_TESTER_GUIDE.md. Feedback: ciarpeservizio@gmail.com
