# CiArpeBCD536 0.1.8 BETA

Ninth beta for testers with a **Uniden BCD536HP + Uniden WiFi module**. It comes from our tester's report and log on 0.1.7, and from a complete review of the program.

**After the update:** if you use the remote page on a phone, it will ask for the PIN once more.

What changes from 0.1.7:
- **Permanent Avoid:** two or three seconds after the AVOID key, and when the scanner is held on a channel, the program reads the Avoid state back from the scanner and updates the channel list and the button (conventional channels). A timed AVOID that ends should no longer remove a permanent one.
- **"Last" in the channel list:** it now also follows the sites of trunked systems (system, site and voice frequency) and channels such as 446.00625, whose last digits the scanner cuts off.
- **Waveform size:** one size for the aircraft page and one for the other pages, kept after a restart. The first start of a new version still uses the standard layout.
- **Radiosondes:** in Auto the page opens by itself only if SondeHub shows a sonde on that frequency, seen in the last 30 minutes within 250 km of the home position you set. The Sondes button always works.
- **DMR map:** new option in Settings, off by default, to open it in Auto on the frequencies you gave a position to.
- **List editor:** character encoding, line endings and quotes in names are kept; one Undo for an action on several rows; unsaved changes are no longer lost when you switch to USB mode or close the program.
- **Scanner commands:** RESUME goes back to scanning after a Quick Search Hold; timed AVOIDs are forgotten only when the scanner confirms; faster closing when the scanner does not answer; profiles work with systems that have the same name.
- **Remote page:** requests coming from other sites are refused, and five wrong PINs lock it for a while.

**Tested with our simulator only, not yet on a real BCD536HP: please tell us how it behaves.** Most useful tests:
- double AVOID on a conventional channel: does it turn red in the list? Does it stay so when you move away and come back with a hold?
- "Last" on a DMR site and on a 446 MHz channel.

Known limits:
- The maximum time on a channel does not work on talkgroups that are not in the favorites list: the scanner refuses the command, so no countdown is shown there.
- Avoided talkgroups are not marked in the channel list.
- WiFi audio can still skip on some networks or PCs: please send us the "Log for testers".
- With the interface size below 100% the Flightradar24 and DMR maps fill only part of their area.
- Favorites and settings files can be read and written only over the USB cable.
- The program has been tried on only one real BCD536HP so far (firmware 1.28.16).

Free, no purchase, no activation; this beta expires on 01/19/2027, the same date as 0.1.7. If you have an earlier beta, the program offers the update by itself.

Feedback: ciarpeservizio@gmail.com
