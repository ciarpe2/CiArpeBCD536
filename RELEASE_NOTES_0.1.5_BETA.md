# CiArpeBCD536 0.1.5 BETA

Sixth beta for testers with a **Uniden BCD536HP + Uniden WiFi module**, again built on the reports from a real scanner.

What changes from 0.1.4:
- **WiFi audio in bursts:** when the sound arrives with repeated pauses, the program keeps a longer reserve (up to 0.6 s), so less sound is lost. You then hear it up to about half a second later. With a steady network nothing changes. *Tried only with a simulated scanner so far.*
- **Number tag:** if a menu is open on the scanner the tag may be refused. The program now says so: close the menu and try again.
- **Airband transcription** (separate package, **experimental, English only, it can be wrong**): more airline callsigns, US and Canada included, flight numbers said in groups ("american twelve thirty four" = AAL1234) and most US registrations such as N345AB. *Checked on our own test phrases, not on real North American traffic.* If you already have the package, you don't need to download it again.

Confirmed by a tester on a real BCD536HP (0.1.3): the "Number tag" field with all three numbers, list-system-channel, for example 1-1-1. Also confirmed, from 0.1.4: Channel-number-Channel on the drawn panel and the HOLD row.

To confirm on a real BCD536HP: does the audio still skip? Please send us the "Log for testers" and tell us how far the scanner is from the WiFi router.

Known limits:
- With the program's interface size below 100% the Flightradar24 and DMR maps fill only part of their area. Keep 100% if you use the maps.
- In the airband transcription the end of a sentence may sometimes appear twice.
- Frequency positions are shown on the map of the DMR tab, not on the aircraft map.
- The favorites and settings files can be read and written only over the USB cable. Over WiFi the program reads the channels in the scanner memory, not the files.
- Earlier betas were tried on only one real BCD536HP (firmware 1.28.16); 0.1.5 has not been tried on a real scanner yet.

Free, no purchase, no activation; this beta expires on 01/19/2027, the same date as 0.1.4. If you have an earlier beta, the program offers the update by itself.

How to test: see BETA_TESTER_GUIDE.md. Feedback: ciarpeservizio@gmail.com
