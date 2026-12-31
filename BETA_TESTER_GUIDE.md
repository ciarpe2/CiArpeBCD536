CiArpeBCD536 – notes for beta testers (Uniden BCD536HP)
=======================================================

Thank you for trying CiArpeBCD536!

IMPORTANT – PLEASE READ
- This is a BETA TEST version. It has only been partly tried on a real BCD536HP: we do not own one.
- It comes from CiArpeSDS, our program for the SDS200. The BCD536HP with the Uniden WiFi module uses the
  same mechanisms over the network (commands on UDP port 50536 and RTSP audio), so most things should work,
  but every command still has to be confirmed on a real scanner. That is what we need your help for.
- The BCD536HP has no RF waterfall (the SDS200 has one), so the waterfall is not in this program.
- This beta expires on 01/19/2027. After that please download the new version.
- It does not change your scanner settings by itself. It only sends a command when you press a button
  (except normal scanning control: hold, resume, avoid). Before writing a channel list to the scanner it
  always saves a copy on the PC.

What you need
- A Uniden BCD536HP with the Uniden WiFi module, connected to your home WiFi.
- The scanner's IP address (shown in the scanner's WiFi / network menu).
- A Windows 10 or 11 PC on the same home network.
- Close ProScan or other programs that use the scanner's audio while you test.

Getting started
1. Extract the whole folder somewhere you can write, e.g. Documents\CiArpeBCD536.
2. Start CiArpeBCD536.exe. Windows may show "Unknown publisher": More info -> Run anyway.
3. On first start type the scanner's IP address. You can change it later in Settings.
4. Click the UK flag (top left) for the English interface.
5. Not connected yet? Start "CiArpeBCD536.exe --simulatore" to see the program with a simulated scanner.

What to test (in this order, 15-30 minutes)
For each step, note OK / NOT OK and anything strange. The code in [brackets] is the one we use in the log.

 1. [NET, MDL, VER] Connection. After a few seconds the top bar turns green and shows BCD536HP and the
    firmware version. If it says "not BCD536HP", please tell us exactly what it shows.
 2. [GSI] "Now listening" panel. While the scanner scans, do frequency, mode, system, department and
    channel name match the scanner display? Is the signal bar moving?
 3. [GLT] Channel list. The status line should say "Scanner ready: N/N channels found". Double-click a
    channel in the table: does the scanner go to that channel? [JPM]
 4. [HLD] Hold: press "Hold channel" (or CHANNEL). Does HOLD appear on the scanner? "Resume scan":
    does it scan again?
 5. [AVD] Press AVOID in "Now listening". Is the channel skipped? It comes back by itself after 15 minutes
    (you can change the time). "Clear all timed AVOIDs" brings them all back, one at a time.
    New in 0.1.6: AVOID on the drawn panel is the scanner's real key. Try it first on a channel you don't
    need: one click = temporary Avoid? Two quick clicks = permanent? Right-click (long press) with a
    channel on hold = which Avoids does the scanner clear?
    New in 0.1.7: in Settings set a maximum time on a channel. Do the seconds left count down, and does
    the scan move on when they end? If you can, try it on a trunked system too (talkgroup).
    New in 0.1.8: double AVOID on a conventional channel: does it turn red in the list after 2-3 seconds?
    Does it stay so when you move away and come back with a hold? Does "Last" change for a DMR site and
    for a 446 MHz channel?
 6. [RTSP] Press "🔊 Audio scanner" (scanner audio on the PC). Does the audio play within 2-3 seconds? Any drop-outs
    or delay over WiFi? How long is the delay compared with the scanner speaker?
    Since 0.1.5, with an unsteady WiFi the audio should skip less. Does it still skip, and how far is
    the scanner from the WiFi router?
 7. [KEY, VOLSQL, STS] Drawn front panel. Is the drawn display a copy of the real one? Press each key
    (left click = press, right click = long press) and turn the VOLUME and SQUELCH knobs with the mouse
    wheel. Note every key that does nothing or does something different from the real key.
    The layout of the drawn panel is approximate: tell us if something is in the wrong place.
    New in 0.1.4: press Channel, type a number tag, press Channel again: does the scanner go to that
    channel? When you hold, do SYS, DEPT or CHAN turn red in the HOLD row?
 8. [QSH] Direct frequency: type a frequency (e.g. 162.550) and press LISTEN. The scanner should go to
    Quick Search Hold on that frequency.
 9. [MENU] Search, Close Call, Discovery: try each button once. Does the scanner start the right mode?
    Does it ever stay stuck in a menu? (If it does, press the scanner's own keys to get out and tell us.)
10. [DTM] Settings > "Set scanner clock from PC": does the scanner clock match the PC?
11. [USB, MSM] Optional: "List editor" > read the list from the scanner over USB (Mass Storage).
    A copy is always saved on the PC before writing. Only write a list if you have your own backup.

How to send us the log
1. Press the button "📋 Log for testers" at the top of the window.
2. A ZIP file named CiArpeBCD536_log_<date>.zip is created on your Desktop.
3. Email it to ciarpeservizio@gmail.com with:
   - your scanner firmware version,
   - the list above with OK / NOT OK,
   - a photo or screenshot when something looks wrong (optional, very useful).

What the log contains: the commands sent to the scanner and its answers, program start and audio
diagnostics, and your program settings WITHOUT the scanner IP address, PIN, FTP data, list path or home
position. It contains no audio recordings and no channel list.

Known limits of this beta
- Only partly tried on a real BCD536HP (firmware 1.28.16): audio, list, status, display and Avoid work; other commands may still answer ERR or do nothing.
- The front panel drawing is our own approximate drawing, not a photo.
- The menu-driven functions (range search, Close Call, Discovery) use the SDS200 menu names: they are the
  most likely to need fixes on the BCD536HP.
- WiFi audio: the BCD536HP accepts one audio client at a time, like the SDS200.
- Number tag field: confirmed by a tester with all three numbers (1-1-1). If a menu is open on the scanner the tag
  may be refused: close the menu and try again.
- Airband transcription is a separate package, experimental, English only, and can be wrong. It has not been
  checked on real North American traffic.
- Uniden and BCD536HP are trademarks of their owners; CiArpeBCD536 is not affiliated with Uniden.
