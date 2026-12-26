# CiArpeBCD536 0.1.4 BETA

Fifth beta for testers with a **Uniden BCD536HP + Uniden WiFi module**, again built on the reports from a real scanner.

What changes from 0.1.3:
- **Channel key of the drawn panel** now always sends the scanner's real key, so a number tag can be typed as on the scanner: Channel, number, Channel. *Tried only with our simulator so far.*
- **New HOLD row** in "Now listening": SYS, DEPT and CHAN turn red while the scanner reports a hold. *Tried only with our simulator so far.*
- Audio, scanner, channel list and update **error messages are now in English** too.
- Updating keeps the airband transcription package you already installed.
- The DMR Diagram now says that it is a drawing without a map and that the circle is not coverage.
- The "Log for testers" also records the display after each key pressed on the drawn panel.
- Audio and decoders no longer restart if you close the program in the first few seconds.
- Program code is protected; an expired beta does not restart when the PC date is changed. Please make sure the date of your PC is correct: if it was set past the expiry date, the beta stays expired. In that case write to us.

To confirm on a real BCD536HP: Channel-number-Channel, the HOLD row and the "Number tag" field (JNT command). If you try them, please send us the "Log for testers".

Known limits:
- With the program's interface size below 100% the Flightradar24 and DMR maps fill only part of their area. Keep 100% if you use the maps.
- Frequency positions are shown on the map of the DMR tab, not on the aircraft map.
- The favorites and settings files can be read and written only over the USB cable. Over WiFi the program reads the channels in the scanner memory, not the files.
- The first letter of the big texts may refresh with a short delay.
- Earlier betas were tried on only one real BCD536HP (firmware 1.28.16); 0.1.4 has not been tried on a real scanner yet.

Free, no purchase, no activation; this beta expires on 01/19/2027. If you have an earlier beta, the program offers the update by itself.

How to test: see BETA_TESTER_GUIDE.md. Feedback: ciarpeservizio@gmail.com
