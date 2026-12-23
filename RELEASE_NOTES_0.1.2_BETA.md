# CiArpeBCD536 0.1.2 BETA

Third beta for testers with a **Uniden BCD536HP + Uniden WiFi module**, built on the reports from a real scanner.

What changes from 0.1.1:
- **Number tags** from the drawn BCD536HP panel: Channel, number, Channel now goes to that channel. Before, the second Channel resumed scanning. Tested with automatic tests only: please tell us if it works on your scanner.
- **English texts:** "waiting for the scanner display" at startup, "scanner not answering" and the notes above the Flightradar24 map (they were still in Italian).
- **Airband transcription:** "two thousand five hundred" now gives 2500 (was "2000 5 hundred"); "five hundred" gives 500.
- **Log for testers** now includes screen resolution, Windows scale and compact view.

Known limits:
- With the program's interface size below 100% (compact view) the Flightradar24 and DMR maps fill only part of their area. Keep 100% if you use the maps.
- The favorites and settings files can be read and written only over the USB cable. Over WiFi the program reads the channels in the scanner memory, not the files.
- Number tags work only from the drawn panel; the CHANNEL button on the left stays "hold / resume".
- The first letter of the big texts may refresh with a short delay.
- So far tried on only one real BCD536HP (firmware 1.28.16).

Free, no purchase, no activation; this beta expires on 01/19/2027. If you have 0.1.0 or 0.1.1, the program offers the update by itself.

How to test: see BETA_TESTER_GUIDE.md. Feedback: ciarpeservizio@gmail.com
